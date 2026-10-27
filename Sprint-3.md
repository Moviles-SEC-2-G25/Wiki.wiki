# **Flutter Team**
## **Business Questions**
## **Eventual Connectivity Strategies**
## **Multi-threading/Concurrency Strategy**
## **Local Storage Strategy**
## **Cache Strategy**
### **Caching Strategy: Network-First with Cache Fallback and Write-Through**

#### **Overview**

Sidequests keeps a persistent local cache so the app stays usable when the connection drops. The strategy is **network-first with cache fallback**, combined with **write-through**:

- **Reads** always try the backend (Supabase) first. When the request succeeds, the result is written to the local cache. When it fails, the app serves the last cached copy instead.
- **Writes** go to the backend first. Only after the backend confirms the write is the cached copy updated, so the cache never holds data the server rejected.

The server is always the source of truth. The cache acts as the app's memory of the last state the server confirmed, and the app uses it only when the server cannot be reached.

#### **Where it lives in the architecture**

```
View → ViewModel → Repository → SupabaseRemoteDataSource (remote)
                              → LocalDataSource          (local cache)
```

- **Repositories** (`lib/repository/`) are the only layer that implements the strategy. ViewModels call a repository method and never know whether the data came from the network or from the cache. The one exception is the Stats screen, which asks for this on purpose (see below).
- **`LocalDataSource`** (`lib/data/local/local_data_source.dart`) is a thin storage layer with two backends:
  - A **Hive box** (`sidequests_cache`) for structured records: profile, preferences, quest catalog, quest steps, user quest attempts and photo proofs.
  - **SharedPreferences** for small standalone flags: onboarding completed, dark mode, notification toggles and biometric unlock.

#### **How it works**

**Read path**

```mermaid
flowchart TD
    A[Repository read] --> B{Remote request succeeds?}
    B -- yes --> C[Write result to cache]
    C --> D[Return fresh data]
    B -- no --> E{Cached copy exists?}
    E -- yes --> F[Return cached data]
    E -- no --> G[Throw AppException]
```

Example from `QuestRepository.getSteps`:

```dart
Future<List<QuestStep>> getSteps(String questId) async {
  try {
    final rows = await _remoteDataSource.getQuestSteps(questId);   // 1. network first
    await _localDataSource.cacheQuestSteps(questId, rows);         // 2. write-through on fetch
    return rows.map(QuestStep.fromJson).toList();
  } catch (error) {
    final cached = _localDataSource.getQuestSteps(questId);        // 3. fallback to cache
    if (cached != null) return cached.map(QuestStep.fromJson).toList();
    throw error is PostgrestException                              // 4. nothing cached
        ? AppException(error.message)
        : const AppException(_noCacheMessage, isRetryable: true);
  }
}
```

When there is no network and nothing cached, the repository throws an `AppException`:

- If the server rejected the request (`PostgrestException`), the exception carries the server's message and is **not retryable**.
- Otherwise (no connection, timeout), it is **retryable** and says: *"Sin conexión y sin datos guardados en el teléfono. Reintenta cuando tengas internet."*

The cache tells "nothing cached" (`null`) apart from "cached, and empty" (`[]`). A quest with no steps is still a cache hit.

**Write path**

```mermaid
flowchart TD
    A[Repository write] --> B{Backend accepts the write?}
    B -- yes --> C[Update cached copy with the row the backend returned]
    C --> D[Return updated entity]
    B -- no --> E[Throw AppException, cache untouched]
```

All writes to a user's quest attempts go through one helper. It replaces the cached attempt, or adds it, at the front of the list, which is ordered newest first like the backend query:

```dart
Future<UserQuest> _cacheUserQuest(Map<String, dynamic> json) async {
  await _localDataSource.cacheUserQuests([
    json,
    ..._localDataSource.getUserQuests().where((row) => row['id'] != json['id']),
  ]);
  return UserQuest.fromJson(json);
}
```

The cache stores **the row the backend returned**, not the row the app sent. Any column set by the server, such as lifecycle timestamps written by database triggers, is therefore cached too.

#### **Invalidation**

- There is **no TTL**. Every successful online read overwrites the cached copy, so the cache is only as old as the last time the user was online.
- The cache is **account-bound**: `LocalDataSource.clear()` runs on sign-out and wipes the Hive box, pending photo files, the onboarding flag and the biometric flag. The next account never sees the previous account's data.
- **Device-level settings** (dark mode, notification toggles) are kept on purpose, because they belong to the phone, not to the account.

#### **Where the strategy is applied, and why**

**Reads (network-first with cache fallback)**

| Data | Repository method | Cache key | Offline with nothing cached | Why it needs the cache |
|---|---|---|---|---|
| Quest catalog | `QuestRepository.getCatalog` | `quest_catalog` | empty list | Explore must still show missions offline. |
| User's quest attempts | `QuestRepository.getUserQuests` / `getUserQuestsWithSource` | `user_quests` | empty list (`fromCache: true`) | The Mission tab, the "continue" banner and Stats are all built from the attempts. |
| User preferences | `ProfileRepository.getPreferences` | `preferences` | default `UserPreferences()` | Filters and recommendations need them before anything else loads. |
| Profile | `ProfileRepository.getProfile` | `profile` | retryable `AppException` | The Profile screen should open offline. |
| Quest steps | `QuestRepository.getSteps` | `quest_steps[questId]` | retryable `AppException` | A mission opened once online can be followed offline, for example a walking quest with no signal. |
| Photo proofs of an attempt | `QuestRepository.getPhotoProofs` | `photo_proofs[attemptId]` | retryable `AppException` | Photo proofs are the evidence for photo-verified steps. Without the cache, restarting the app offline would lose them and lock steps that were already proven. |

`getUserQuestsWithSource` also returns a `fromCache` flag. `StatsViewModel` uses it to show an "offline, last known data" banner, and to tell "offline with nothing cached" apart from "you have no missions yet".

**Writes (write-through)**

| Operation | Repository method | Cache updated |
|---|---|---|
| Accept a quest | `QuestRepository.acceptQuest` | `user_quests` |
| Advance a step | `QuestRepository.updateProgress` | `user_quests` |
| Complete a quest | `QuestRepository.completeQuest` | `user_quests` |
| Abandon a quest | `QuestRepository.abandonQuest` | `user_quests` |
| Rate a quest | `QuestRepository.rateQuest` | `user_quests` |
| Upload a photo proof | `QuestRepository.uploadPendingPhotoProof` | `photo_proofs[attemptId]` (new proof added first) |
| Update preferences | `ProfileRepository.updatePreferences` | `preferences` |
| Update profile | `ProfileRepository.updateProfile` | `profile` (merged, keeping `created_at`) |

**Why write-through matters here:** without it, the cache only reflects the last *read*. A concrete failure it prevents: the user accepts a quest, loses the connection, and the app restarts. With a read-only cache, the newly accepted mission would be missing offline and its status would be stale. With write-through, the cache already holds the confirmed row.

When the photo proof is uploaded, the cache write happens *outside* the error handler for the backend insert. A local storage failure can therefore never trigger the cleanup that deletes an upload the backend has already registered.

#### **Why network-first (and not cache-first)**

- **The backend is shared and authoritative.** Mission progress, ratings and profile data live in Supabase, and the same backend serves the Kotlin version of the app. A user can make progress elsewhere, and database triggers stamp lifecycle fields such as `started_at`. Showing the cache first could display progress that is out of date.
- **Freshness matters more than milliseconds.** Showing a mission at an old step, or a quest the user already completed, is worse than a short loading indicator.
- **Offline is the exception, not the norm.** The cache is a safety net for lost connections, not a performance layer.

**The trade-off:** on a slow or flaky connection, the user waits until the request fails before the cached data appears. The team accepted this in exchange for always showing confirmed data when the network works.

#### **Where it was NOT applied, and why**

| Data / feature | Decision | Reason |
|---|---|---|
| Recommendations (`recommend_quests` RPC) | Not cached | The result depends on the moment: time of day, weather, location, available minutes and quests skipped this session. A stale list would recommend for the wrong context. Analytics also assume each list comes from a real RPC call (one `batch_id` per call). Offline, Explore still shows the cached catalog. |
| Weather (Open-Meteo) | Different strategy | Weather changes fast, so it uses an **in-memory cache-aside with a 15-minute TTL**. The key is the coordinates rounded to about 1 km, and the last value is still returned if the request fails (stale-if-error). Persisting it would be pointless. |
| Reverse geocoding (Nominatim) | Not cached yet | A quest's address never changes, so network-first would still call Nominatim on every render, and Nominatim's policy is 1 request/second. This data fits **cache-first**, which is listed as future work. |
| Auth session | Not duplicated | `supabase_flutter` already persists and refreshes the session. |
| Analytics events | Not applicable | Write-only telemetry; there is nothing to read back. |
| Social feed | Not applicable | The repository is a stub; the backend has no social tables yet. |
| Step totals, active step session, pending photos, device settings | Not applicable | These are **local-only** data. The device is the source of truth, so there is no network to go to first. Pending photos use a separate **store-and-forward** mechanism with retry, not a cache. |



# **Kotlin Team**
## **Business Questions**
## **Eventual Connectivity Strategies**
## **Multi-threading/Concurrency Strategy**
## **Local Storage Strategy**
## **Cache Strategy**