#

 **Sprint 3 Feature List**

All the features delivered in Sprint 3, including the Sprint 2 features that remain in the app. The detailed design of each Sprint 3 item (BQs, eventual connectivity, local storage, multi-threading and caching) is in each member's section below.

## **Flutter Team**

| Owner | Feature | Type | Sprint |
|---|---|---|---|
| Lucas Mejía | Compass pointing toward the mission | Sensor | 2 |
| Lucas Mejía | BQ6 abandonment analytics | Type 2 BQ | 2 |
| Lucas Mejía | Phone-context banner (offline / low battery) | Context-aware | 2 |
| Lucas Mejía | Smart geolocation for mission check-ins | Smart feature | 2 |
| Lucas Mejía | Change password from Profile | Authentication | 2 |
| Lucas Mejía | Mission address with OpenStreetMap Nominatim | External service | 2 |
| Lucas Mejía | BQ3 onboarding drop-off | BQ (analytics) | 2 |
| Lucas Mejía | BQ5 personalized quest recommendation | BQ | 3 |
| Lucas Mejía | Eventual connectivity strategies ES1–ES5 | Eventual connectivity | 3 |
| Lucas Mejía | Network-first quest cache with write-through | Caching | 3 |
| Alejandro Pardo | Shake for a Surprise Quest | Sensor | 2 |
| Alejandro Pardo | Instant Plan – "Start now" (BQ4) | Type 2 BQ | 2 |
| Alejandro Pardo | Context-aware Explore (rain / night) | Context-aware | 2 |
| Alejandro Pardo | You Might Like | Smart feature | 2 |
| Alejandro Pardo | Biometric unlock | Authentication | 2 |
| Alejandro Pardo | Weather at the quest location (Open-Meteo) | External service | 2 |
| Alejandro Pardo | BQ8 recommendation diversity | Type 3 BQ | 2 |
| Alejandro Pardo | BQ6 abandonment reasons in Flutter (shared contract with Kotlin) + alternatives after abandoning | Type 2 BQ | 3 |
| Alejandro Pardo | Eventual connectivity strategies ES6–ES11 | Eventual connectivity | 3 |
| Alejandro Pardo | Local storage strategy | Local storage | 3 |
| Julián Contreras | Mission pedometer | Sensor | 2 |
| Julián Contreras | "¿Cómo te sientes hoy?" (answers BQ5) | Type 2 BQ | 2 |
| Julián Contreras | Automatic location check-in | Context-aware | 2 |
| Julián Contreras | Probability of finishing a quest | Smart feature | 2 |
| Julián Contreras | Login with email code | Authentication | 2 |
| Julián Contreras | Photo proof to Supabase Storage | External service | 2 |

## **Kotlin Team**

| Owner | Feature | Type | Sprint |
|---|---|---|---|
| Sebastián Maldonado | BQ5 Smart Picks | Type 2 BQ / Smart feature | 2 |
| Sebastián Maldonado | Context evidence in recommendations | Context-aware | 2 |
| Sebastián Maldonado | Photo-proof completion policy | Sensor (camera) | 2 |
| Sebastián Maldonado | BQ9 quest category performance (with durable events through the WorkManager outbox) | Type 3 BQ | 3 |
| Sebastián Maldonado | Offline quest catalogue (private JSON) with retry | Eventual connectivity / Local storage / Caching | 3 |
| Sebastián Maldonado | Offline quest acceptance and saved Explore preferences | Eventual connectivity / Local storage | 3 |
| Sebastián Maldonado | Sponsor business type in quests | Feature | 3 |
| Lex | Camera photo proof | Sensor | 2 |
| Lex | BQ6 quest abandonment reasons | Type 2 BQ | 2 |
| Lex | Photo-proof upload to Supabase Storage | External service | 2 |
| Lex | Contextual quest alternatives after abandonment | Feature | 3 |
| Lex | BQ3 onboarding analytics in Kotlin | BQ | 3 |
| Lex | Persistent photo-upload queue (WorkManager) | Eventual connectivity / Multi-threading / Local storage | 3 |
| Julian | GPS device location | Sensor | 2 |
| Julian | BQ10 location-independent mode usage | Type 2 BQ | 2 |
| Julian | Open-Meteo weather context | External service | 2 |
| Julian | Context-aware recommendations (location, time, weather) | Context-aware | 2 |
| Julian | Supabase Auth (sign up, sign in, sign out) | Authentication | 2 |
| Carlos Poveda | Ambient light sensor automatic theme | Sensor | 2 (catch-up) |
| Carlos Poveda | BQ13 smart difficulty | BQ (Type 5, Type 2 part) | 2 (catch-up) |
| Carlos Poveda | Offline banner and battery saver | Context-aware | 2 (catch-up) |
| Carlos Poveda | Smart available time | Smart feature | 2 (catch-up) |
| Carlos Poveda | Change password from Profile | Authentication | 2 (catch-up) |
| Carlos Poveda | Address with OpenStreetMap Nominatim | External service | 2 (catch-up) |
| Carlos Poveda | BQ1 module failures after a long resume | Type 1 BQ | 3 |
| Carlos Poveda | SQLite telemetry queue + WorkManager upload | Eventual connectivity / Local storage / Multi-threading | 3 |
| Carlos Poveda | Smart Picks LRU cache with TTL | Caching | 3 |
| Carlos Poveda | DataStore for theme and smart-feature history | Local storage | 3 |

---

# **Flutter Team**
## **Business Questions**
### **1. Lucas Mejia**
### **BQ5 — Personalized Quest Recommendation**

**Type:** Type 2 — Direct User Experience Improvement

**Question:** Given the user's available time, preferred level of social interaction, interests, and previous quest interactions, which three available Sidequests have the highest relevance for the current session?

### How it works

- The ranking runs in the backend, in the shared RPC `public.recommend_quests` (Sidequests-Backend, migration 008). Kotlin and Flutter both call it, so they always use the same scoring.
- Each active quest is scored as follows:

| Criterion | Rule |
|---|---|
| Available time | +4. Quests longer than the available time are excluded. |
| Interests | +3 if the quest's category or tags match the user's interests. |
| Social level | +2 if it matches `solo` / `social` / `group`. |
| Location mode | +1 if it matches the selected scope. |
| Previous interactions | −1.5 for each time the user abandoned the quest, −1.0 for each time they skipped it. Completed and in-progress quests are excluded. |
| Current session | Quests rejected with "Ahora no" are excluded (`p_excluded_quest_ids`). |

- The RPC returns the **top 3** (`p_limit = 3`).
- The app sends the session's criteria:
  - available time: the "TENGO..." chip
  - social level: the "¿Cómo te sientes hoy?" choice, or the profile's value
  - interests: from the profile
  - location scope
  - quests skipped in this session
- Each recommendation shown is logged as a `recommendation_shown` event, with `available_minutes`, `social_level`, `rank` and `batch_id`.
- In Sidequests-Analytics, `BQ5_PERSONALIZED_RECOMMENDATION_SQL` stores the latest top 3 per user and session in `analytics.bq_results`.

### What was implemented (Flutter, branch `lucas-bq5`)

The Backend and Analytics repos already supported BQ5, so only the Flutter app changed:

- **Available time:** the session starts from the profile's typical time, set to the largest chip that fits it (for example, 25 min → 20). Once the user picks a chip, the chip wins. That choice lasts only for the session and is never saved to the profile.
- **Previous interactions:** an accepted quest leaves the list right away, so it can't be started twice. Completing or abandoning a quest reloads the top 3.
- **Interests and social level:** saving new preferences in the profile reloads the session's recommendations.
- **Offline:**
  - A network failure becomes a retryable error.
  - Any list ranked for other criteria is cleared.
  - Explore shows the reason and a "Reintentar" button.
  - The list reloads automatically when the connection comes back.
- **Tests:** 16 new tests (ViewModel, repository and widget). All 243 tests pass.

**Files changed:** `quest_view_model.dart`, `quest_repository.dart`, `explore_view.dart`, `edit_preferences_view.dart`, plus tests.

### **2. Alejandro Pardo**

### **BQ6 — Quest Abandonment Reasons (cross-platform)**

**Type:** Type 2 — Direct User Experience Improvement

**Question:** What are the most frequent reasons users select when abandoning an active Side-Quest, and how do these reasons vary according to the quest's estimated duration, cost and distance?

**Rationale:** Knowing *why* a quest is abandoned, and for which kind of quest, tells the team what to change so users finish more of them: shorter quests if time runs out, cheaper ones if cost is the problem, closer or "anywhere" ones if distance is. The same answer drives a feature the user sees right away: after abandoning, the app suggests alternatives that avoid the reason they just gave. Both improve the user's experience directly, so it is Type 2.

BQ6 already existed in the Kotlin app (Lex). This Sprint 3 work brings it to Flutter and makes the shared query compare both apps correctly.

### How it works

- When the user leaves a quest with **"Empezar otra misión"**, they pick a reason. The attempt is saved as `abandoned` in `user_quests.abandon_reason`, and a `quest_abandoned` event is logged with the BQ6 evidence.
- **Both apps use the same reason codes**, defined by Kotlin's `AbandonmentReason`:

| Code | Meaning |
|---|---|
| `ran_out_of_time` | Ran out of time |
| `too_far` | Too far away |
| `too_expensive` | More expensive than expected |
| `place_unavailable` | Place closed or unavailable |
| `too_difficult` | Too difficult for today |
| `weather_or_mood_changed` | Weather or mood changed |
| `other` | Something else / no reason chosen |

- The `quest_abandoned` event follows the shared contract (`docs/EVENT_SCHEMA.md` in Sidequests-Analytics):

| Field | Content |
|---|---|
| `schema_version`, `platform` | Contract version; `flutter` (Kotlin is identified by `schema_version`) |
| `reason`, `reason_code`, `reason_label` | The reason chosen |
| `quest_duration_minutes`, `estimated_cost` | The quest's duration and cost |
| `quest_distance_meters`, `quest_distance_band`, `quest_distance_label`, `quest_distance_source` | Distance to the quest and its band |
| `current_step_index`, `completed_step_count`, `total_step_count`, `progress_percent` | How far the user got |
| `had_photo_proof`, `uploaded_photo_proof_count` | Photo evidence before leaving |
| `attempt_id` | The `user_quests` row of this attempt |

- **Distance bands** use Kotlin's thresholds in both apps: `location_independent` ("anywhere" quests), `under_500_m`, `500_m_to_1_5_km`, `over_1_5_km`, and `unknown` when there is no location.
- **The two apps measure distance differently**, and the query keeps them apart with `distance_source`:
  - **Kotlin** uses the quest's catalogue distance (`catalogue`).
  - **Flutter** uses the real GPS distance from the user to the quest at the moment of abandoning (`gps`).
- In Sidequests-Analytics, the `bq6` job runs `BQ6_ABANDONMENT_BASE_SQL` and stores the result in `analytics.bq_results`. The result counts abandonments per reason × duration × cost × distance band × platform.

### How the query counts

| Step | Rule |
|---|---|
| Source | Attempts with `status = 'abandoned'` in `user_quests`, joined with `quests` for duration and cost |
| Reason normalization | Old Flutter codes are mapped to Kotlin's: `place_closed` → `place_unavailable`, `too_hard` → `too_difficult`, `bad_weather` → `weather_or_mood_changed`, `lost_interest` and `not_specified` → `other`. A null reason stays as `Unspecified`, because it is unknown data, not a user who chose "other". |
| Matching the event | By `attempt_id` first. Old events without it fall back to the closest event in time, but an event that names another attempt is never used. |
| Distance | `quest_distance_band` when present. Older events, which only had `distance_meters`, go to separate `legacy_gps_*` buckets so they never mix with the new bands. |
| Platform | `platform` from the event; if absent, `kotlin` when the event has `schema_version`, `flutter` for old Flutter events. |

### What was implemented

**Sidequests-Analytics (branch `feature/bq6-cross-platform`)**

- Rewrote `BQ6_ABANDONMENT_BASE_SQL`: reason normalization, matching by `attempt_id`, distance bands with a legacy fallback, and new `platform` and `distance_source` columns.
- Documented the BQ6 contract and the alternatives events in `docs/EVENT_SCHEMA.md`, and updated `BUSINESS_QUESTIONS.md` and `IMPLEMENTATION_STATUS.md`.
- `docs/BQ6_ALTERNATIVES_VALIDATION.sql`: a copy of Kotlin's validation query with the user id as a parameter and a `platform` column. Kotlin's original is untouched.
- **Tests:** `tests/test_bq6_postgres.py` **runs the real query** against a temporary PostgreSQL with events from both platforms. It checks that reasons and bands from Kotlin and Flutter are grouped together, and that the query catches deliberately broken versions of itself. Without PostgreSQL on the machine the test is skipped, but it is required in CI. 88 of 88 tests pass.

**Flutter (branch `feature/bq6-flutter`)**

- **Same reasons as Kotlin:** a new `AbandonmentReason` model with Kotlin's seven codes, with Spanish labels and emojis. A reason not chosen is saved as `other`.
- **Full BQ6 evidence:** `quest_abandoned` now sends the whole shared contract instead of only `reason`, `step` and `completed_steps`, plus `available_minutes`, `social_level` and `location_mode`.
- **Pause is not abandonment:** "Guardar y volver después" now only goes back, as in Kotlin. Before, every pause counted as an abandonment and inflated BQ6. Only "Empezar otra misión" abandons.
- **An abandoned attempt is closed:** it no longer appears in "Continúa donde lo dejaste" or in the Misión tab, as in Kotlin.
- **Alternatives after abandoning:** a port of Kotlin's `QuestAlternativeRecommender` to pure Dart. It suggests up to 3 quests that avoid the reason given (shorter if time ran out, cheaper if cost, "anywhere" or closer if distance, easier if difficulty), using the current time of day and weather. Each suggestion explains why it was chosen. Tapping one opens its detail and never accepts it automatically. `quest_alternative_shown` and `quest_alternative_selected` are logged with the same fields as Kotlin.
- **Offline:** if the abandonment can't be sent, it is queued with its real `abandoned_at` in the pending-writes queue (ES7), behind any pending acceptance of the same attempt. The alternatives are computed from the saved catalog, so the screen works without a connection.
- **Navigation:** after abandoning, the app returns to Explore with the bottom bar, instead of leaving a screen without navigation.
- **Tests:** reason codes, event metadata, the alternatives recommender (one case per reason) and offline abandonment.

**Files changed:** new `abandonment_reason.dart`, `bq6_evidence.dart`, `quest_alternative_recommender.dart` and `quest_alternatives_view.dart`; modified `analytics_event_type.dart`, `analytics_tracker.dart`, `pending_write.dart`, `quest_repository.dart`, `quest_view_model.dart`, `home_shell.dart`, `abandon_mission_view.dart`, `mission_tab_view.dart` and `quest_detail_view.dart`. New tests: `test/analytics/bq6_abandonment_test.dart`, `test/core/quest_alternative_recommender_test.dart`, `test/repository/abandon_queue_test.dart`, `test/view/abandon_mission_flow_test.dart`. All 624 tests pass.

### 3. Julián Contreras

### BQ10 — Location-Independent Mode Usage

**Type:** Type 3 — Feature Analysis

**Question:** What proportion of sessions uses the location-independent filter instead of location-based Side-Quests, and how do time of day and weather conditions affect that proportion?

**Rationale:** "Donde sea" (location-independent) and "Cerca" (location-based) are two ways of using the same catalogue. Knowing how often each one is chosen, and whether rain or the time of day changes that choice, tells the team whether to keep investing in location-independent quests, how many to add to the catalogue, and when to promote them. That is a decision about an existing feature, so it is Type 3.

### How it works

- The answer comes from the shared query `BQ10_LOCATION_INDEPENDENT_USAGE_SQL` in Sidequests-Analytics. It reads `public.analytics_events`, so it doesn't matter whether an event came from Kotlin or Flutter: both apps send the same contract.
- The app emits one event each time the user picks a location filter in Explore:

| User picks | Event | `location_mode` |
|---|---|---|
| Donde sea | `location_independent_mode_selected` | `anywhere` |
| Cerca | `location_based_mode_selected` | `gps` |
| Todas | `location_mode_selected` (not part of BQ10) | `all` |

- Each BQ10 event carries this metadata:

| Field | Values | Source |
|---|---|---|
| `time_of_day` | `morning` (6–12 h), `afternoon` (12–18 h), `evening` (18–22 h), `night` (22–6 h) | The phone's clock |
| `weather_condition` | `clear`, `cloudy`, `rain`, `snow`, `storm`, `unknown` | The last context snapshot (Open-Meteo WMO code) |

- How the query counts:
  - Only the last 30 days, and only events with a session.
  - Each **session** is counted once. A session is location-independent if it picked "Donde sea" at least once.
  - The proportion is given overall, and broken down by time of day × weather.
- The `bq10` job of the analytics pipeline runs the query and stores the result in `analytics.bq_results`, which the dashboard reads.

### What was implemented (Flutter, branch `feature/bq10-flutter`)

The query and the pipeline job already existed in Sidequests-Analytics, and the Kotlin app already sent these events. Flutter only sent a generic `location_mode_selected` event, which the query ignores, so Flutter sessions were invisible to BQ10. Only the Flutter app changed:

- **Events:** `QuestViewModel.setLocationScope()` now emits `location_independent_mode_selected` or `location_based_mode_selected`, with the same names, columns and metadata keys as Kotlin. "Todas" keeps the old event.
- **Same vocabulary as Kotlin:** the values were checked against the events Kotlin had already stored in Supabase. Different spellings would split the same situation into two groups.
  - Weather uses the same WMO code table as Kotlin's `WeatherService`. A storm counts as `storm`, not `rain`.
  - Time of day uses the same hour ranges.
- **One definition of time of day:** the hour ranges moved to `lib/core/bq10_context.dart`, and `ContextManager` now uses them too. The app and the BQ can't drift apart.
- **No extra GPS request:** the weather comes from the last context snapshot (`currentContext`), so tapping a chip doesn't trigger a new location or weather call. Without a snapshot, weather is `unknown`, which the query already handles.
- **Offline:** if the event can't be sent, it goes to the analytics queue (ES1) with its original time and is sent on reconnection (ES2).
- **Tests:** `test/core/bq10_context_test.dart` covers the hour boundaries and the weather mapping. `test/analytics/bq10_location_mode_test.dart` covers the event and metadata for each chip.

**Files changed:** `analytics_event_type.dart`, `bq10_context.dart` (new), `context_manager.dart`, `quest_view_model.dart`, plus tests.

## **Eventual Connectivity Strategies**
### **1. Lucas Mejia**

| Feature | Needs the network? | Scenario | Strategy |
|---|---|---|---|
| a) Compass toward the mission | No | — | None needed: works fully offline |
| b) BQ6 abandonment analytics | Yes, to send events | ES1 | Store-and-forward queue for analytics events |
| c) Phone-context banner | No (it detects the connection) | ES2 | Detect reconnection and refresh once |
| d) Smart geolocation | Partly (Android network positioning) | ES3 | Offline-aware GPS sampling |
| e) Change password | Yes, server-only | — | None: fails clearly, deliberately not queued |
| f) Mission address (Nominatim) | Yes, for the first lookup | ES4 | Addresses saved on the phone, checked first |
| Mission actions: accept / abandon / complete a step (support b and d) | Yes, server-only | ES5 | Clear failure, consistent state |

### Scenarios

| ID | Scenario |
|---|---|
| ES1 | An analytics event (for BQ6, `quest_abandoned`) is created but can't be sent |
| ES2 | The connection comes back after an outage |
| ES3 | The user walks to a mission without mobile data |
| ES4 | The user opens a mission's detail offline or on a slow network |
| ES5 | The user accepts, abandons or completes a step of a mission while offline |

---

### ES1 — Analytics events that can't be sent (feature b, BQ6)

#### Why it was necessary

`AnalyticsTracker` writes each event straight to `public.analytics_events`, and a failed write used to be dropped silently. `quest_abandoned` is tracked right after the abandonment is saved. Before inserting it, though, the tracker takes a GPS fix and asks for the weather, which can take up to 5 s. If the connection drops in that window, the event is lost.

These losses are not random: they happen most where coverage is poor, such as far-away or outdoor spots. That skews BQ6's breakdown of abandonments by distance.

#### Strategy: store-and-forward queue

- When an insert fails for lack of connection, the event is saved on the phone (Hive) exactly as it was built.
- The distance to the mission is the one computed **at the moment of abandonment**. It is never recalculated later, because the user will have moved.
- Queued events carry an explicit `occurred_at`. The column defaults to `now()`, so without it a late event would be stamped with the time it was sent. Events sent immediately keep the server timestamp, as before.
- Events the server rejects (invalid value, RLS) are dropped, as before, because retrying won't help.
- The queue holds at most 200 events; past that, the oldest are dropped. It is deleted at sign-out, because the server stamps `user_id` from the session at insert time.

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| The connection drops before the abandonment event is sent | Event lost | Event saved on the phone, with the distance and time of the abandonment |
| The next analytics event is sent successfully | — | Saved events are sent right after, oldest first, unchanged |
| The connection comes back (ES2) | — | Saved events are sent |
| Still offline while sending the queue | — | Sending stops; the rest waits for the next attempt |
| The server rejects an event | Dropped | Dropped (unchanged) |
| The user signs out with events still queued | — | The queue is deleted |

#### After reconnection

The queue is sent oldest first after the next successful insert, or when ES2 detects that the connection came back.

#### Trade-offs

- If an insert actually reached the server but its reply was lost, a resend creates a duplicate. This is rare, and the analysis can tolerate it.
- Queued events use the phone's clock for `occurred_at`.

#### Implementation

`lib/analytics/analytics_tracker.dart` (`track`, `flushPending`), `lib/data/local/local_data_source.dart` (`pending_analytics_events`), `lib/app.dart`. No backend change: `occurred_at` already exists, and the insert policy only checks `user_id`.

#### How to see it

1. Turn on airplane mode and change the Explore location filter (Todas / Cerca / Donde sea). This emits `location_mode_selected`.
2. Turn the connection back on.
3. The row appears in `analytics_events` with `occurred_at` equal to the moment of the tap, not the moment it was sent.

### ES2 — The connection comes back (feature c, phone-context banner)

#### Why it was necessary

The offline banner says *"Sin conexión: las misiones nuevas no cargarán hasta reconectar"*. When the connection came back, though, the banner just disappeared and nothing reloaded. Explore kept its failed or empty list and Misión kept old data until the user reloaded by hand. Photo uploads saved offline were only retried when the app returned from the background.

#### Strategy: detect reconnection and refresh once

- `ContextStatusViewModel` already listens for connection changes. When the phone goes from offline to online, it immediately shows a green banner: *"Conexión restablecida: actualizando misiones"*.
- If the connection is still up 3 s later, the app refreshes **once**:
  - It reloads the catalog and the user's missions. This also retries pending photo uploads (that retry already existed).
  - It reloads recommendations **only if Explore has none to show**. Reloading a list the user already has would log `recommendation_shown` again and inflate BQ8's impression counts.
  - It sends the queued analytics events (ES1).
- If the connection drops again within those 3 s, nothing is refreshed. This prevents repeated reloads when the connection keeps dropping in and out.

#### How the app behaves

| Situation | Banner | What happens |
|---|---|---|
| Offline | Red: *"Sin conexión…"* | Cached data is shown |
| Comes back online | Green: *"Conexión restablecida: actualizando misiones"* | Waits 3 s to confirm the connection holds |
| Connection still up after 3 s | Hidden (or the low-battery banner) | One refresh: missions, recommendations if empty, pending photos, analytics queue |
| Drops again within 3 s | Red again | No refresh |
| App starts while online | Nothing | No refresh (it isn't a reconnection) |

Banner priority: offline > reconnected > low battery.

#### Limitations

`connectivity_plus` reports whether a network is connected, not whether the internet actually works. On a Wi-Fi with a login page, the refresh fails and the app keeps its cached data, which is no worse than before.

#### Implementation

`lib/viewmodel/context/context_status_view_model.dart`, `lib/view/widgets/context_banner.dart`, `lib/view/home_shell.dart`.

#### How to see it

1. With the app open, turn on airplane mode: the red banner appears.
2. Turn it off: the green banner appears and, about 3 s later, the missions reload.
3. Toggling airplane mode on and off within 3 s does not trigger a refresh.


### ES3 — Walking to a mission without data (feature d, smart geolocation)

#### Why it was necessary

GPS works without internet, but the far-away mode didn't use it. To save battery, it requests low or medium accuracy. On Android, `geolocator` maps these to `PRIORITY_LOW_POWER` and `PRIORITY_BALANCED_POWER_ACCURACY`, which mostly locate the phone by Wi-Fi and cell towers. That usually needs a network lookup.

Without data, location updates can stop. The app then never sees the user come within 300 m, never switches to precise GPS, and the automatic check-in never happens.

#### Strategy: offline-aware GPS sampling

While offline **and far away**, the app requests GPS (high accuracy) but keeps the far-away update spacing, so updates stay infrequent. Nothing changes within 300 m of the mission or for the 100 m margin that prevents rapid back-and-forth switching. The service listens for connection changes only while a check-in is active.

| Situation | Accuracy | Update every |
|---|---|---|
| Online, far | Medium (Wi-Fi/cell) | 50 m (low battery: low accuracy, 100 m) |
| **Offline, far** | **High (GPS)** | **50 m (low battery: 100 m)** |
| Within 300 m, any connection | High (GPS) | 5 m (low battery: 15 m) |

#### After reconnection

If the user is still far away, the app switches back to Wi-Fi/cell positioning to save battery. If they're already within 300 m, nothing changes, because that mode already uses GPS.

#### Trade-offs

- GPS uses more battery than Wi-Fi/cell positioning, so walking offline costs more battery. Spacing out updates reduces how often the app is notified, not how long the GPS runs.
- The benefit is mainly on Android; iOS falls back to GPS on its own.
- This keeps arrival *detection* working. Saving the completed step still needs the server (see ES5).

#### Implementation

`lib/core/verification/check_in_sampling.dart` (new `offline` input) and `lib/data/services/location_check_in_service.dart`. The service also no longer infers "near the mission" from the accuracy level, since the far-away mode can now use GPS too.

#### How to see it

On an Android phone, turn off Wi-Fi and mobile data but keep location on. Start a mission whose step needs a location and walk toward it. The distance in the "Ubicación" row keeps updating, and the step completes automatically within 50 m once the connection is back (ES5).


### ES4 — Mission address offline (feature f, Nominatim)

#### Why it was necessary

The detail screen asked Nominatim for the address every time it opened and kept nothing. Offline, the address was hidden even for missions the user had already seen, although a mission's coordinates never change. On slow networks the loading bar could sit for up to 8 s on every visit.

#### Strategy: addresses saved on the phone, checked first

- Each resolved address is saved on the phone (Hive), keyed by the coordinates rounded to 5 decimals (about 1 m).
- When the screen opens, the app looks on the phone first. If the address is there, it is shown immediately with no request.
- **Only successful lookups are saved.** Saving a failure would hide the address permanently after one offline visit.
- No expiry: the address for fixed coordinates doesn't change. No pre-fetching of the whole catalog either, since bulk lookups go against Nominatim's usage policy.

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| Offline, mission seen before | Address hidden | Address shown |
| Offline, mission never seen | Hidden | Hidden (no data to show) |
| Online, mission seen before | New request; loading bar | Shown instantly, no request |
| Lookup fails or is rate-limited | Hidden | Hidden, and not saved, so the next online visit tries again |

#### After reconnection

No background sync. The next time a mission without a saved address is opened online, its address is fetched and saved. Saved addresses are cleared at sign-out with the rest of the local data.

###I# mplementation

`lib/data/services/reverse_geocoding_service.dart`, `lib/data/local/local_data_source.dart`, `lib/view/widgets/quest_address.dart`. The service is now created once in `lib/app.dart`.

#### How to see it

1. Open a mission's detail online: the address appears.
2. Turn on airplane mode and open the same mission again: the address is still there.
3. Open a mission you never opened before: no address.


### ES5 — Mission actions while offline (support for b and d)

#### Why it was necessary

Accepting, abandoning, saving progress, completing and rating a mission are server writes. They update the attempt's state, and the backend's lifecycle trigger stamps `started_at`. The repository only caught database errors, but offline the Supabase client throws raw network errors, which nothing caught. As a result:

- the abandon screen stayed stuck on "saving";
- "Aceptar misión" got stuck the same way;
- "Completar" failed without saying anything.

#### Strategy: fail fast and clearly, keep the state consistent

These operations need the server, so they are **not** queued. A deferred write would make the backend stamp the wrong times and could conflict with what the user does in the meantime.

Instead:

- Network errors become a clear, retryable message: *"Sin conexión: no se pudo guardar el cambio. Inténtalo de nuevo cuando tengas internet."*
- Each screen stays where it is, shows the message and turns its buttons back on.
- Nothing is changed or tracked locally unless the server confirmed it.

#### How the app behaves

| Action while offline | Before | Now |
|---|---|---|
| Abandon a mission | Spinner forever | Message shown; screen stays; mission still active; no `quest_abandoned` event tracked |
| Accept a mission | Spinner forever | Message shown; stays on the detail; button works again |
| "Completar" a step | Nothing happened | Message shown; step unchanged; button works again |
| Rate a finished mission | Raw error | Offline message in the rating screen |
| Database rejection (RLS) | Error message | Same error message (unchanged) |

#### After reconnection

The user repeats the action. The automatic location check-in retries on its own at the next GPS update, at most every 30 s.

#### Implementation

`lib/repository/quest_repository.dart` (`_remoteWrite`), `lib/viewmodel/quests/quest_view_model.dart` (`abandonQuest` and `acceptQuest` return whether they saved; new `stepErrorMessage`), `lib/view/quests/abandon_mission_view.dart`, `lib/view/quests/quest_detail_view.dart`, `lib/view/quests/mission_tab_view.dart`.

#### How to see it

In airplane mode, try to abandon a mission, accept one, or tap "Completar". Each shows the offline message and stays usable.


### **Features that did not need an EC strategy**

#### a) Compass toward the mission — fully on the phone

Everything the compass needs is local:

- the user's position from GPS, which works without internet;
- the heading from the magnetometer;
- the mission coordinates from the catalog already saved on the phone.

Bearing and distance are computed on the device. Offline, the compass behaves exactly as it does online for any mission loaded at least once. There is nothing to queue, refresh or save, so an EC mechanism would only add complexity.

*Note:* "Activar" gets the location through the context snapshot, which also asks for the weather (5 s timeout). On a weak but present connection, the arrow can therefore appear a few seconds late. Making that call location-only is a possible small improvement; it is not implemented.

#### e) Change password — server-only, deliberately not queued

`auth.updateUser` runs on Supabase and cannot succeed offline. Queuing it was rejected:

- it would mean storing the new password as plain text on the phone;
- the user expects "success" to mean the password changed **now**, not some time later;
- the session could expire before a delayed change runs.

Offline, the request fails. The dialog shows the error and stays open with both fields filled, so the user can try again once online. Nothing is changed or stored.

### **2. Alejandro Pardo**

| Feature | Needs the network? | Scenario | Strategy |
|---|---|---|---|
| a) Shake for a surprise quest | No to pick and open; yes to accept | ES6 | Cache only: prefer missions whose steps are saved on the phone |
| b) Instant Plan – "Start now" (BQ4) | Yes, for recommendations and to accept | ES7 | Cache-then-network for recommendations + queue & sync for the acceptance |
| c) Context-aware Explore (rain / night) | Partly: weather yes, time of day no | ES8 | Network falling back to the last known weather (max. 3 h) |
| d) You Might Like + rating | No to recommend; yes to save the rating | ES9 | Local-first recommendation + queue & sync for the rating |
| e) Biometric unlock | No | ES10 | Local-only, with a safe way out while offline |
| f) Weather at the quest location (Open-Meteo) | Yes, for the first reading | ES11 | Network falling back to a persisted reading (max. 6 h) |

All the network calls in these strategies go through `NetworkGuard` (`lib/data/remote/network_guard.dart`):
- **When the phone reports no network,** the call is skipped and the app goes straight to the phone's data.
- **Otherwise,** each request has a 5 s timeout.

Without it, the Supabase client retries reads and tries to refresh the session first. Offline, a screen could then wait almost a minute before falling back to saved data.

### Scenarios

| ID | Scenario |
|---|---|
| ES6 | The user shakes the phone in Explore without a connection |
| ES7 | The user wants to start a recommended mission with "Empezar ya" while offline |
| ES8 | Explore opens without a connection while it is raining or at night |
| ES9 | The user finishes a mission and rates it while offline |
| ES10 | The user opens the app without a connection and biometric unlock is on |
| ES11 | The user opens a mission's detail without a connection |

---

### ES6 — Shake for a surprise quest offline (feature a)

#### Why it was necessary

The shake picks a random mission from Explore's list and opens its detail. Offline, the list comes from the saved catalog (Cache Strategy), but the chosen mission's steps might never have been downloaded. The user would open a mission they could not follow. With no saved catalog at all, shaking did nothing and gave no explanation.

#### Strategy: cache only, preferring missions that can be followed offline

- When the phone is offline (or the catalog came from the phone), the candidates are the missions in Explore's current filters that **have their steps saved on the phone**.
- If none has saved steps, any mission from the saved catalog can still be picked; its detail shows the existing "no saved data" message.
- If no catalog was ever saved, a message explains why nothing happens.
- The `shake_surprise` event is tracked as usual; the analytics queue (ES1) sends it later.

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| Offline, saved catalog and steps | Random mission, maybe with no steps | Random mission among those with saved steps |
| Offline, catalog saved but no steps | Random mission | Random mission; its detail explains that there is no saved data |
| Offline, nothing ever saved | Nothing happened | *"Sin conexión y sin misiones guardadas: conéctate una vez para usar la misión sorpresa"* |
| Online | Random mission from the filtered list | Same (unchanged) |
| Device with no accelerometer | Uncaught error | The feature turns itself off silently |

#### After reconnection

Nothing to sync: the next shake picks from the refreshed catalog.

#### Trade-offs

- Offline, the random choice is narrower: only missions the user (or a recommendation prefetch, ES7) already loaded.
- The mission can be **opened** offline but not **accepted** from its detail: that action stays as described in ES5. "Empezar ya" (ES7) is the offline way to start a mission.

#### Implementation

`lib/viewmodel/quests/quest_view_model.dart` (`shakeCandidates`, `shakeHasNoSavedCatalog`), `lib/view/home_shell.dart` (`_onShake`), `lib/data/services/shake_detector.dart` (disables itself on sensor errors), `lib/repository/quest_repository.dart` (`hasCachedSteps`, `catalogFromCache`).

The detector only listens while Explore is the visible tab, no other screen is on top and the app is in the foreground. When the sensor is not needed, the subscription is cancelled.

#### How to see it

1. Online, open two or three missions so their steps are saved.
2. Turn on airplane mode and shake in Explore: one of those missions opens.
3. On a fresh install with no data ever loaded, shake offline: the message appears.

### ES7 — "Empezar ya" offline (feature b, BQ4)

#### Why it was necessary

"Empezar ya" exists to start a mission with the fewest steps (BQ4). It had two offline problems:

- **No button.** Recommendations come from the `recommend_quests` RPC, so offline Explore had no recommendation cards and the button never appeared.
- **No start.** If the connection dropped right as the user tapped it, the acceptance failed (ES5). That happens exactly when someone is outside, ready to go.

#### Strategy

**1. Cache-then-network for the recommendations**

- Every non-empty list from the RPC is saved on the phone (Hive) together with its `batch_id`. An empty answer, such as a very narrow filter, never replaces a usable saved list.
- When the list arrives, the steps of its missions are **prefetched**, so they can be followed offline.
- Offline, Explore shows the saved list with the label **"Recomendaciones guardadas"**. Missions the user has since skipped, started or completed are filtered out.
- A saved list does **not** log `recommendation_shown` again: it was logged when it was shown online, and logging it again would inflate BQ8. BQ4 keeps the list's original `batch_id`.

**2. Queue & sync for the acceptance**

- The attempt's id (UUID) is generated on the phone, so the same row can be sent more than once without creating duplicates.
- If the acceptance fails for lack of connection **and the mission's steps are saved**:
  - the attempt is saved locally as `accepted`, with `accepted_at` set to the moment of the tap;
  - it is added to a persistent queue of pending writes;
  - the mission opens normally.
- If the steps are not saved, it fails like ES5: there would be nothing to follow.
- Tapping again on a mission that is already active writes nothing and just opens it.
- The BQ4 event (`start_path`, `seconds_to_start`, `interactions_to_start`) is tracked at the moment of the start; the analytics queue (ES1) keeps that time.
- Since BQ6 (Sprint 3), the same queue also holds **abandonments** (`abandon_quest`), with the real `abandoned_at`, behind any pending acceptance of the same attempt. See BQ6.

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| Explore offline | No recommendation cards | Saved list with "Recomendaciones guardadas" |
| "Empezar ya" offline, steps saved | Error, mission not started | Mission starts; *"Misión iniciada sin conexión: se sincronizará al reconectar"* |
| "Empezar ya" offline, steps not saved | Error | Same offline error as ES5 (nothing to follow) |
| Tapping the same card again | — | Opens the active mission; nothing new is written |
| Online | Normal start | Same (unchanged) |

#### After reconnection

The queue is sent **in order** (oldest first) when the app starts online and when ES2 detects that the connection came back. Before the user's missions are reloaded, any pending writes are sent first.

| Server response | What happens |
|---|---|
| Accepted | The entry leaves the queue |
| No answer, session expired or server down | Sending stops; the rest waits for the next sync |
| Rejected (for example, RLS) | The local mission is removed, along with any rating queued for it, and the queue moves on |

The acceptance is sent as **insert-if-absent**: if the first attempt did reach the server and only the answer was lost, no second attempt is created. Only one sync runs at a time.

#### Trade-offs

- `accepted_at` uses the phone's clock.
- If the server rejects a queued acceptance, the mission disappears from the phone without a dedicated message.
- The saved recommendations may not fit the current context (time, weather). They are a fallback, replaced by a fresh list as soon as the connection returns.
- The queue is deleted at sign-out, so pending writes of one account never go out under another.

#### Implementation

`lib/repository/quest_repository.dart` (`getRecommendations`, `_savedRecommendations`, `_prefetchSteps`, `acceptQuestOrQueue`, `syncPendingWrites`), `lib/models/pending_write.dart`, `lib/data/local/local_data_source.dart` (`saved_recommendations`, `pending_writes`), `lib/viewmodel/quests/quest_view_model.dart` (`startInstantPlan`), `lib/view/quests/explore_view.dart`, `lib/view/home_shell.dart`.

No backend change: `user_quests.id` accepts a client-generated UUID, and the lifecycle trigger does not touch `accepted_at`.

#### How to see it

1. Online, open Explore and wait a few seconds so the recommendations and their steps are saved.
2. Turn on airplane mode and reopen the app: the cards show "Recomendaciones guardadas".
3. Tap "Empezar ya": the mission starts and the snackbar appears.
4. Turn the connection back on: after the green banner, the attempt appears in `user_quests` with the `accepted_at` of the tap.

### ES8 — Context-aware Explore offline (feature c)

#### Why it was necessary

Explore moves "anywhere" missions to the top when it is raining or at night. Rain comes from the weather service, so offline the weather was unknown. The app treated it as "no rain", and the adaptation disappeared exactly when the user could not check the weather themselves.

#### Strategy: network falling back to the last known weather

- **Night** uses the phone's clock, so it works offline and without GPS.
- For **rain**, the weather service returns the last reading saved on the phone when the request fails (ES11).
- For Explore, a saved reading counts as rain only if it is **less than 3 h old**. Older readings count as "no rain", because rain does not last that long reliably.
- When the adaptation is based on a saved reading, the banner says so: *"Según el último clima conocido (hace X min): te mostramos primero misiones bajo techo."*

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| Offline, at night | Adapted | Adapted (unchanged): *"Es de noche…"* |
| Offline, rain saved < 3 h ago | No adaptation | Reordered, with the "último clima conocido" banner |
| Offline, rain saved 3–6 h ago | No adaptation | No adaptation (too old to count) |
| Offline, no saved reading | No adaptation | No adaptation |
| Online and raining | *"Está lloviendo…"* | Same (unchanged) |

The adaptation reorders the list; it never hides missions.

#### After reconnection

ES2's refresh brings a new context, and a real reading replaces the saved one. If Explore was showing a saved recommendation list, it is replaced by a fresh one.

#### Trade-offs

- Up to 3 h, Explore may adapt to rain that has already stopped. The banner says how old the data is, so the user can judge.
- `weather_code` in analytics events keeps the saved value (up to 6 h old) without flagging it as old.

#### Implementation

`lib/data/context/context_manager.dart` (`rainFallbackMaxAge`), `lib/models/app_context.dart` (`weatherIsStale`, `weatherAge`), `lib/viewmodel/quests/quest_view_model.dart` (`isAdaptingToContext`), `lib/view/quests/explore_view.dart` (`_ContextAdaptationBanner`).

#### How to see it

1. In the emulator, set a location where it is raining and open Explore online: *"Está lloviendo…"*.
2. Turn on airplane mode and pull to refresh: the banner changes to *"Según el último clima conocido (hace X min)…"* and the order stays the same.
3. Set the phone clock to 23:00 offline: the night banner appears.

### ES9 — Rating a mission offline (feature d)

#### Why it was necessary

"Te podría gustar" is computed on the phone from the saved catalog and the user's missions, so it already worked offline. Saving the rating, though, is a server write. Offline it failed (ES5), and the rating the user had just given was lost: the exact feedback this feature uses to adapt.

#### Strategy: local-first recommendation + queue & sync for the rating

- The recommendations keep being computed locally, so they never need the network. A low rating (2 or less) still steers them away from the same category.
- If the attempt already reached the server, the app tries to save the rating online first.
- If that fails for lack of connection, or if the attempt's own acceptance is still queued (ES7):
  - the rating and tags are saved on the cached attempt;
  - the rating is added to the same pending-writes queue, **behind** the acceptance, so the server always receives the attempt before its rating.
- The rating is applied to the cached row, not to the copy the screen holds. That copy is from before completion, and caching it would bring the finished mission back as active.

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| Rate offline | Error; rating lost | *"Calificación guardada en el teléfono: se enviará al reconectar"*; the screen does not stay loading |
| "Te podría gustar" offline | Worked | Works (unchanged) |
| Mission started offline (ES7) and rated before syncing | — | Rating queued after the acceptance |
| The rating can't be saved even on the phone | — | Offline message with "Reintentar" (nothing is lost silently) |

#### After reconnection

Sent with ES7's queue, in order. If the server rejects a rating, it leaves the queue, and the next online read replaces the cached rating with the server's.

#### Trade-offs

- If the acceptance it depends on is rejected, the rating is discarded with it: there is no attempt to rate.
- While offline, the "Te podría gustar" list is computed from the saved catalog, which may not include missions added since the last sync.

#### Implementation

`lib/core/similar_quest_recommender.dart`, `lib/repository/quest_repository.dart` (`rateQuestOrQueue`, `_queueRating`), `lib/viewmodel/quests/quest_view_model.dart` (`submitRating`), `lib/view/quests/quest_completed_view.dart`.

#### How to see it

1. Complete a mission online, turn on airplane mode in the rating screen, and save a rating: the snackbar appears and the screen closes normally.
2. Turn the connection back on: `user_quests.rating` and `feedback_tags` are filled.

### ES10 — Biometric unlock offline (feature e)

#### Why it was necessary

The lock itself works on the phone: the fingerprint check, the setting and the decision to show the lock screen are all local. Two edge cases were not safe offline:

- **"Usar contraseña" signs the user out.** Offline, there is no way to sign back in, so the user ended up stuck at the login screen.
- **A sign-out not started by the user** (for example, an invalid session) has to wipe the local data, but **a failed session refresh while offline** must not be treated as a sign-out.

#### Strategy: local-only, with a safe way out while offline

- No network call is involved in locking or unlocking. The switch in Profile can be turned on and off offline.
- A saved session is restored offline. The session client keeps it and refreshes it once back online, so the user is not sent to the login screen.
- Offline, "Usar contraseña" first asks: *"Sin conexión no podrás iniciar sesión con tu contraseña hasta reconectar. ¿Salir de todos modos?"* Online, it behaves as before.
- A forced sign-out clears the cache and pending queues only when the phone is online. Offline it is not a verdict on the account.

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| Open the app offline, unlock on | Lock screen, fingerprint works | Same (unchanged) |
| "Usar contraseña" offline | Signed out immediately, stuck at login | Confirmation dialog first |
| "Usar contraseña" online | Sign out → login | Same (unchanged) |
| Session refresh fails offline | — | Session kept; nothing cleared |
| Forced sign-out online | Local data kept | Cache, queues and the unlock flag are cleared |

#### After reconnection

Nothing to sync. The session client refreshes the session on its own.

#### Trade-offs

If the user confirms the dialog offline, they can't use the app until they are back online. The dialog makes this explicit instead of preventing it.

#### Implementation

`lib/data/services/biometric_service.dart`, `lib/viewmodel/auth/auth_view_model.dart` (`isOffline`, `_isForcedSignOut`, `_clearAfterForcedSignOut`), `lib/view/auth/biometric_lock_view.dart` (`_usePassword`), `lib/view/auth/auth_gate.dart`.

#### How to see it

1. Turn on biometric unlock in Profile and close the app completely.
2. Turn on airplane mode and open the app: the lock screen appears and the fingerprint unlocks it.
3. Close and reopen it, then tap "Usar contraseña": the confirmation dialog appears.

### ES11 — Weather at the quest location offline (feature f)

#### Why it was necessary

The weather card used an in-memory cache only. After restarting the app offline, there was no reading, and the card simply disappeared without saying why. A reading from an hour ago is still useful to someone deciding whether to go out.

#### Strategy: network falling back to a persisted reading

Reading order inside `WeatherService` (the Adapter over Open-Meteo):

1. **In-memory reading less than 15 min old.** Returned without any request (TTL).
2. **Network,** with a 5 s timeout. A successful reading is also **saved on the phone (Hive)**, keyed by the coordinates rounded to about 1 km.
3. **If the request fails:** the last in-memory reading, or the one saved on the phone, as long as it is **less than 6 h old**. Older readings are discarded.

`fetch()` never throws, and a reading that comes from the fallback is marked as stale.

#### How the app behaves

| Situation | Before | Now |
|---|---|---|
| Offline, reading saved < 6 h ago (even after a restart) | Card hidden | Card shown with *"Último dato: hace X min · sin conexión"* |
| Reading older than 3 h | — | Rain probability hidden: it was a forecast for the next 3 h |
| Offline, no saved reading | Card hidden | *"Clima no disponible sin conexión"* |
| Online | Fresh reading | Same (unchanged), also saved for later |

#### After reconnection

No background sync: the next time a mission's detail is opened, the network is tried first and the saved reading is replaced.

#### Trade-offs

- Weather changes quickly, so a saved reading is labelled with its age and expires at 6 h.
- Readings are saved only for locations the user actually looked at; nothing is pre-fetched.
- Saved readings are cleared at sign-out with the rest of the local data.

#### Implementation

`lib/data/services/weather_service.dart` (`fallbackMaxAge`, `_persist`), `lib/models/weather_snapshot.dart` (`isStale`, `asStale`), `lib/data/local/local_data_source.dart` (`weather_snapshots`), `lib/view/quests/quest_detail_view.dart` (`_WeatherCard`).

#### How to see it

1. Online, open a mission's detail: the weather card appears.
2. Close the app completely, turn on airplane mode, open it and go to the same mission: *"Último dato: hace X min · sin conexión"*.
3. Open a mission at a location never looked at: *"Clima no disponible sin conexión"*.

#### Tests

`test/shake_surprise_offline_test.dart`, `test/instant_plan_offline_test.dart`, `test/quest_rating_offline_test.dart`, `test/viewmodel/quest_view_model_context_test.dart`, `test/viewmodel/auth_biometric_offline_test.dart`, `test/weather_service_test.dart`, `test/view/weather_card_test.dart`.

## 3. Julián Contreras

| Feature | Needs the network? | Scenario | Strategy |
|---|---|---|---|
| a) Mission pedometer | No | ES12 | Offline-first: counted and saved on the phone |
| b) "¿Cómo te sientes hoy?" (BQ5 chips) | Yes, for the ranking | ES13 | Keep the choice, show the saved list, apply it on reconnect |
| c) Automatic location check-in | Only to save the step | ES14 | Check-in verified on the phone, step completed on reconnect |
| d) "Probabilidad de que la termines" | Only to refresh the data | ES15 | Computed from cached data, marked as saved data |
| e) Login with email code | Yes, server-only | ES16 | Fail fast and clearly, re-enable on reconnect, deliberately not queued |
| f) Photo proof (Supabase Storage) | Yes, to upload | ES17 | Store-and-forward with retry |

### Scenarios

| ID | Scenario |
|---|---|
| ES12 | The user walks during a mission without a connection, or the app is closed and reopened offline |
| ES13 | The user picks a social level chip in Explore while offline |
| ES14 | The user reaches a mission's location without a connection |
| ES15 | Explore is opened offline and the quest labels must still be computed |
| ES16 | The user tries to request or verify a login code while offline |
| ES17 | The user takes a verification photo without a connection |

---

### ES12 — Pedometer during a mission offline (feature a)

**Why it was necessary**
The step counter is a phone sensor, so counting never needs the network. Two things could still lose data: the app being closed mid-mission, and finishing a mission that can't be saved because there is no connection (ES5).

**Strategy: offline-first, everything on the phone**
- The OS step counter keeps counting without internet. The active step session (attempt, baseline, steps so far) is saved in Hive on every change.
- If the app is closed or restarted offline, the session is restored, including the steps walked while it was closed.
- If completing a step fails offline, counting continues. The final total is saved only once the mission really finishes, and it survives another restart.
- No request is ever made, so there is nothing to queue or sync.

**How the app behaves**

| Situation | What happens |
|---|---|
| Walking offline | Steps keep counting in the Mission tab |
| App restarted offline | Same session restored, steps walked while closed included |
| A step fails to save offline (ES5) | The count does not stop |
| Mission finishes | Total saved on the phone and shown in "Mis estadísticas" |

**Implementation**
`lib/data/services/step_counter_service.dart`, `lib/repository/quest_repository.dart` (`saveActiveStepSession`, `saveStepTotal`), `lib/data/local/local_data_source.dart`. Tests: `test/offline_device_features_test.dart`, group "(a) podómetro".

**How to see it**
1. Start a mission and turn on airplane mode. Walk: the counter goes up.
2. Close the app, walk a little, and reopen it offline: the count continues from where it was, plus the new steps.

---

### ES13 — Social level chip offline (feature b, BQ5)

**Why it was necessary**
The chips "Solo yo / Con alguien / En grupo" change the social level sent to the `recommend_quests` RPC, which runs on the server. Offline the ranking can't be requested, and the list on screen was ranked for a different level, with nothing telling the user so.

**Strategy: keep the choice, show the saved list, apply it on reconnect**
- The chosen level is kept for the session, even offline.
- Explore keeps showing the last list the server answered, marked "Recomendaciones guardadas".
- A short note explains the situation: *"Sin conexión: estas son tus últimas recomendaciones. Aplicaremos '<chip>' al reconectar."*
- When the connection comes back, the reconnection refresh (ES2) reloads the list because it came from the device, using the chosen level. The note disappears once the new list arrives.

**How the app behaves**

| Situation | What happens |
|---|---|
| Chip tapped offline | Chip stays selected; saved list shown with the note |
| Chip tapped online | Normal: new top 3 for that level |
| Connection comes back | List reloaded with the chosen level; note removed |

**Implementation**
`lib/view/quests/explore_view.dart` (`_SocialMoodFilter` and the note), `lib/viewmodel/quests/quest_view_model.dart`. Tests: `test/social_level_offline_test.dart`.

**How to see it**
1. Open Explore online, then turn on airplane mode.
2. Tap "En grupo": the chip stays selected and the note appears.
3. Turn the connection back on: after the green banner, the list reloads for "En grupo".

---

### ES14 — Arriving at a mission without a connection (feature c)

**Why it was necessary**
Arrival is detected on the phone, since GPS works offline (ES3). Saving the completed step, however, is a server write (ES5). Before, the app retried on every GPS update and failed each time. If the user walked away before the connection came back, the arrival was lost.

**Strategy: verified on the phone, completed on reconnect**
- When the location is verified but completing the step fails for lack of a connection, the app saves a small record on the phone (Hive): attempt, step index and time. It only proves the user was there.
- The step shows *" Llegaste. Se guardará cuando vuelvas a tener conexión."*, even if the user walks away.
- GPS updates stop retrying, because another fix can't help until there is a connection.
- On `load()`, which runs at app start and on every reconnection (ES2), the step is completed if it is still the current step of an active mission. Otherwise the record is dropped.
- This is **not** a queued write, in line with ES5: the completion itself still happens online, only later.

**How the app behaves**

| Situation | What happens |
|---|---|
| Arrives offline | Step marked "Llegaste…", saved on the phone |
| Walks away before reconnecting | The arrival is kept |
| Connection comes back, step still current | Step completed automatically |
| User already moved past that step | Record dropped |
| Server rejects the completion | Not saved: retrying wouldn't change the answer |
| Step is `photo_and_location` | Arrival kept until the photo is also registered (ES17) |
| Sign-out | Record cleared with the rest of local data |

**Trade-offs**
- Only one saved check-in exists at a time: the current step of the current mission.
- The server stamps the completion time when it is saved, not when the user arrived. The arrival time is kept only on the phone.

**Implementation**
`lib/models/verified_check_in.dart`, `lib/data/local/local_data_source.dart` (`verified_check_in`), `lib/repository/quest_repository.dart`, `lib/viewmodel/quests/quest_view_model.dart`, `lib/view/quests/mission_tab_view.dart`. Tests: `test/viewmodel/quest_view_model_check_in_test.dart`.

**How to see it**
1. Start a mission whose step needs a location and turn off Wi-Fi and mobile data, keeping location on.
2. Walk to within 50 m: the step shows "Llegaste. Se guardará…".
3. Turn the connection back on: the step completes by itself.

---

### ES15 — Completion labels offline (feature d)

**Why it was necessary**
The labels "Alta / Media / Baja / Nueva para ti" are computed from the user's attempts per category. Offline, the catalog and attempts come from the cache, and the labels could be out of date without the user knowing.

**Strategy: compute from cached data and say so**
- The labels are still computed on the phone from the cached catalog and attempts, including missions accepted offline that are waiting to sync.
- When either source came from the cache, Explore shows *"Según tus datos guardados"* next to the labels.
- After reconnecting, `load()` fetches fresh data, the labels are recomputed and the note disappears.

**How the app behaves**

| Situation | What happens |
|---|---|
| Online | Labels from fresh data, no note |
| Offline with cached data | Labels shown with "Según tus datos guardados" |
| Connection comes back | Labels recomputed, note removed |

**Implementation**
`lib/repository/quest_repository.dart` (flag for attempts read from the cache), `lib/viewmodel/quests/quest_view_model.dart`, `lib/view/quests/explore_view.dart`. Tests: `test/completion_labels_offline_test.dart`.

**How to see it**
Open Explore online, turn on airplane mode, and reopen the app: the labels are still there with "Según tus datos guardados".

---

### ES16 — Login code offline (feature e)

**Why it was necessary**
Sending and verifying the 6-digit code are Supabase Auth calls. Offline, they failed with a generic error, and a failed send could still start the 60 s resend cooldown.

**Strategy: fail fast and clearly, re-enable on reconnect, deliberately not queued**
- Before sending or verifying, the app checks the connection. Offline, Supabase is not called:
  - Send: *"Sin conexión. Conéctate para recibir tu código."* The resend cooldown is not used up.
  - Verify: *"Sin conexión. Conéctate para verificar tu código."* The code is not tried, so it isn't spent.
- The email and code the user typed are kept.
- While the screen is open it listens for the connection. When it comes back, the buttons turn back on and the message disappears. **Nothing is sent by itself.**
- Not queued, for the same reasons as Lucas's change password: codes expire, a delayed login would surprise the user, and credentials are never kept for later.

**How the app behaves**

| Situation | What happens |
|---|---|
| "Enviar código" offline | Message shown, no request, cooldown untouched |
| "Verificar" offline | Message shown, code kept and not tried |
| Connection comes back | Buttons enabled again; the user taps to continue |
| Wrong or expired code online | Normal error, unchanged |

**Implementation**
`lib/viewmodel/auth/auth_view_model.dart`, `lib/view/auth/otp_login_view.dart`. Tests: `test/viewmodel/auth_view_model_otp_test.dart`.

**How to see it**
1. On the login screen, tap "Entrar con código" and turn on airplane mode.
2. Type your email and tap send: the offline message appears and nothing is sent.
3. Turn the connection back on: the button is enabled again.

---

### ES17 — Verification photo without a connection (feature f)

**Why it was necessary**
Verification photos are taken at the mission's location, often with poor coverage. Losing one would force the user to go back.

**Strategy: store-and-forward with retry (Retry tactic from Sprint 2)**
- The photo is first saved on the phone as a pending proof: a real file, plus its data in Hive. Only then is it uploaded to the private `quest-proofs` bucket and registered in `quest_photo_proofs`.
- Offline, it stays pending and the step stays blocked, because a photo step requires the registered proof.
- The pending photo survives restarting the app.
- "Reintentar subida" lets the user retry. The reconnection refresh (ES2) also uploads it automatically, once, with the same bytes and path.
- If the server rejects it (RLS or invalid data), the photo is discarded. If the upload worked but the registration failed, the uploaded file is deleted so no orphan files are left.

**How the app behaves**

| Situation | What happens |
|---|---|
| Photo taken offline | Saved as pending; "Reintentar subida" shown; step blocked |
| App restarted offline | Same photo still pending |
| Connection comes back | Uploaded and registered automatically; step can be completed |
| Server rejects it | Discarded, with a message |

**Implementation**
`lib/repository/quest_repository.dart` (`savePendingPhotoProof`, `uploadPendingPhotoProof`), `lib/data/local/local_data_source.dart`, `lib/viewmodel/quests/quest_view_model.dart` (`retryPendingPhotoUploads`), `lib/view/home_shell.dart`. Tests: `test/offline_device_features_test.dart`, group "(f) foto".

**How to see it**
1. On a step that needs a photo, turn on airplane mode and take the photo: it shows as pending.
2. Turn the connection back on: it uploads by itself and the step can be completed.
---

## **Multi-threading/Concurrency Strategy**
### Multi-threading Strategy: Concurrent I/O on the Event Loop + CPU Work on a Background Isolate

**Implemented by:** Julián Contreras

#### Overview

Dart runs each isolate on a single thread with an event loop. That gives two different kinds of work two different answers:

- **I/O-bound work** (Supabase requests, GPS, connectivity, weather) doesn't need another thread. While a request is waiting, the event loop keeps the UI running. What it needs is **concurrency**: independent requests should be started together, not one after the other.
- **CPU-bound work** blocks the event loop while it runs, so the UI can't paint a frame. It needs **real multi-threading**: a separate isolate, which is a thread with its own memory.

The strategy applies each technique only where it pays off:

| Technique | Kind | Where |
|---|---|---|
| `Future.wait` | Concurrency (I/O) | `QuestViewModel.load()` |
| Parallel connectivity check + single-flight | Concurrency (I/O) | `ContextManager.snapshot()` |
| Time limit on the GPS fix | Safety for the shared reading | `LocationService.getCurrentPosition()` |
| `compute()` (background isolate) | Multi-threading (CPU) | `StatsViewModel.load()` |

#### Where it lives in the architecture
View → ViewModel ──(Future.wait: two repository reads at once)──→ Repository
│
└─(compute)──→ background isolate: summarizeStats (pure function)

AnalyticsTracker / QuestViewModel → ContextManager.snapshot()
├─ connectivity (in parallel)
└─ battery → GPS → weather (in order)


Views never deal with threads. Concurrency stays in the ViewModels and in `ContextManager`, so MVVM is unchanged.

#### How it works

**1. Catalog and attempts loaded at the same time (`QuestViewModel.load()`)**

Explore needs the quest catalog and the user's attempts. The two requests don't depend on each other, but they used to run one after the other, so the screen waited for the sum of both.

```dart
await Future.wait([
  _questRepository.getCatalog().then((quests) {
    catalog = quests;
    _dropMissingCategory();
  }),
  _questRepository.getUserQuests(_userId).then((attempts) {
    userQuests = attempts;
  }),
]);
```

- Explore now waits for the **slower** request, not for both.
- Each result is stored as soon as it arrives, so if one request fails the other's data is not lost. The first error is rethrown once both have finished, so the existing `AppException` handling didn't change.
- Both reads keep the cache fallback, so this works offline too.

**2. One shared device reading (`ContextManager.snapshot()`)**

Each context snapshot reads the battery, the GPS, the weather and the connectivity. Two improvements:

```mermaid
flowchart LR
    S[snapshot] --> R{Reading in flight?}
    R -- yes --> J[Join it]
    R -- no --> N[Start a new reading]
    N --> C[Connectivity]
    N --> B[Battery] --> G[GPS] --> W[Weather]
    C --> D[Device reading]
    W --> D
    J --> D
    D --> A[AppContext per caller]
```

- **Connectivity in parallel.** It depends on nothing else, so it runs alongside the battery → GPS → weather chain. That chain stays in order on purpose: the battery level decides the GPS accuracy, and the weather needs the position.
- **Single-flight.** When a recommendation list loads, the app takes one snapshot and then tracks one `recommendation_shown` event per quest, all at the same moment. Each event used to ask the GPS for its own fix. Now every caller that arrives while a reading is in progress **joins that reading**:

```dart
final reading = await (_readingInFlight ??= _readDevice().whenComplete(
  () => _readingInFlight = null,
));
```

- This is **not a cache**. Once the reading finishes, the next call reads the device again. Each caller still gets its own `AppContext`, because values like `availableMinutes` differ per caller.

**3. Time limit on the GPS fix (`LocationService`)**

Since many callers now share one reading, a GPS that never answers would block all of them. The fix has a **10-second limit** (`fixTimeLimit`). Past it, the position is `null` and features degrade the same way they already did without a location. The permission dialog is not limited, because that wait is up to the user.

**4. "Mis estadísticas" computed on a background isolate (`StatsViewModel`)**

The Stats screen aggregates the user's whole history: attempts, completed quests, completion rate and level per category (sorted), and total steps walked. That is CPU work, and the history only grows.

```mermaid
flowchart TD
    A[StatsViewModel.load] --> B[I/O on the main isolate: catalog + attempts + step totals]
    B --> C[compute: copy StatsInput to a background isolate]
    C --> D[summarizeStats runs there]
    D --> E[StatsSummary copied back]
    E --> F[notifyListeners: the view paints]
```

```dart
Future<StatsSummary> _summarizeInBackground(StatsInput input) =>
    compute(summarizeStats, input);
```

- `summarizeStats` is a **pure top-level function**. It can't be a ViewModel method, because the ViewModel holds a repository, and a repository can't be sent to another isolate.
- `StatsInput` holds **plain data only** (quests, attempts, step totals), already read on the main isolate, because Hive and the repositories aren't available inside the background isolate.
- The runner is injected into `StatsViewModel`. Production uses `compute`. Widget tests run `summarizeStats` inline, because a real isolate never finishes inside `testWidgets`' fake clock.
- The I/O before it is also concurrent: the catalog request starts before the attempts are awaited.

#### Where the strategy is applied, and why

| Place | Technique | Why here |
|---|---|---|
| `QuestViewModel.load()` | `Future.wait` | It runs at app start and on every reconnection (ES2). Two independent requests made in sequence were pure waiting time. |
| `ContextManager.snapshot()` | Parallel connectivity + single-flight | Every recommendation list fired several GPS requests at once. One reading is faster, and it uses less battery. |
| `LocationService.getCurrentPosition()` | 10 s time limit | A shared reading must never hang every caller. |
| `StatsViewModel.load()` | `compute()` isolate | The only real CPU work in the app that grows with the user's history. It never competes with the frame that opens the screen. |

#### Where it was NOT applied, and why

| Work | Decision | Reason |
|---|---|---|
| Network requests (Supabase, Open-Meteo, Nominatim) | No isolate | They are I/O. Dart doesn't block while waiting, so another thread would only add the cost of copying data. |
| Battery → GPS → weather chain | Kept sequential | Each step needs the previous one. |
| Decoding Supabase responses | No isolate | The payloads are small (tens of rows). Copying them to an isolate and back would cost more than decoding them. |
| Photo compression | Not needed | `image_picker` resizes and compresses natively, outside Dart. |
| Sensors (pedometer, compass, shake) | Not needed | They arrive as platform streams, and the work per event is tiny. |
| Hive reads | Not needed | Hive keeps the open box in memory, so reads are fast. |
| Work while the app is closed | Not used | Pending writes, photos and analytics are sent at app start and on reconnection (ES2), so no background scheduler is needed. |

#### Trade-offs

- **Spawning an isolate has a cost of a few milliseconds.** With a short history, the gain is small. It is justified because the history only grows, and the work is kept off the UI thread from the start.
- **Data is copied** into and out of the isolate. This is why `StatsInput` contains only what `summarizeStats` needs.
- **`Future.wait` only helps when requests are independent.** It was not applied to code where one result feeds the next.

#### Tests

`test/viewmodel/quest_view_model_load_test.dart` (both requests start together; one failing doesn't lose the other), `test/context_manager_test.dart` (single-flight and parallel connectivity), `test/location_service_test.dart` (GPS time limit) and `test/viewmodel/stats_view_model_test.dart` (the isolate gives the same result as running inline).

#### How to see it

1. Run the app in profile mode on a real device and open Flutter DevTools.
2. Open "Mis estadísticas": the **Performance** view shows the `summarizeStats` work on a separate isolate, not on the UI thread.
3. Open Explore while watching the **Network** view: the catalog and attempts requests start at the same time.

## **Local Storage Strategy**
### **1. Alejandro Pardo — Device-level Explore filters + account-bound offline data**

#### **Overview**

Sidequests stores two kinds of data on the phone, and each one goes to the storage that matches how long it should live:

- **Key-value storage (SharedPreferences) for Explore's filters.** The "Tengo…" available time, the location scope (all / GPS / anywhere) and the category the user last picked are saved locally, so Explore opens the way the user left it, even after closing the app or without a connection.
- **Structured storage (Hive box) for the offline data of my eventual connectivity strategies:** the queue of quest writes waiting for a connection, the last recommendation list, and the last weather reading per location.

The filters belong to **the device** (like dark mode) and survive sign-out. The Hive data belongs to **the account** and is wiped on sign-out.

#### **Where it lives in the architecture**

```
ExploreView → QuestViewModel → QuestRepository → LocalDataSource → SharedPreferences ('explore_filters')
                                                                 → Hive box 'sidequests_cache'
                                                                     ('pending_writes', 'saved_recommendations', 'weather_snapshots')
```

- **`ExploreFilters`** (`lib/models/explore_filters.dart`) is the domain model: `minutes` (default 30), `locationScope` (default `all`) and `category` (default `null` = "Todo"). Its `fromJson` falls back to the defaults for any missing field.
- **`QuestRepository`** exposes `getExploreFilters()` and `saveExploreFilters()`. Following the Repository pattern, the ViewModel never knows that SharedPreferences is involved.
- **`LocalDataSource`** stores the three filters together as one JSON string under a single key, `explore_filters`.

#### **How it works**

**Restore on launch.** The saved filters are read **before** Explore's first frame and before the first recommendation request:

```dart
// app.dart — QuestViewModel is created with the filters the user left
QuestViewModel(
  ...,
  initialFilters: context.read<QuestRepository>().getExploreFilters(),
)
```

SharedPreferences loads all its values into memory when `LocalDataSource.init()` runs at startup, so this read is **synchronous**. The screen does not flash the defaults and then jump to the saved values, and the first recommendation request already uses the user's available time.

**Save on change.** Each filter setter saves the full set right after the user changes it:

```dart
void setMinutes(int minutes) {
  selectedMinutes = minutes;
  _saveFilters();          // fire-and-forget: the UI never waits for the disk
  registerInteraction();
  notifyListeners();
}
```

```mermaid
flowchart TD
    A[App starts] --> B[LocalDataSource.init loads SharedPreferences]
    B --> C[QuestRepository.getExploreFilters]
    C --> D{Saved filters?}
    D -- no --> E[Defaults: 30 min, all, Todo]
    D -- yes --> F[Saved minutes, scope, category]
    E --> G[QuestViewModel starts with these filters]
    F --> G
    G --> H[Catalog loads]
    H --> I{Saved category still in the catalog?}
    I -- yes --> J[Explore shows the filtered list]
    I -- no --> K[Reset category to Todo and save]
    K --> J
    J --> L[User changes a filter]
    L --> M[Save the 3 filters as one JSON value]
```

**Validation of saved data.** A category saved yesterday can disappear from the catalog today. Keeping it would show an empty list with no selected chip to explain why. After the catalog loads, `_dropMissingCategory()` resets it to "Todo" and saves that. Two cases are skipped on purpose:

- `sponsored`, which is a special filter and not a catalog category;
- an **empty catalog** (offline with nothing cached), which says nothing about whether the category still exists.

**Analytics stay honest.** Restoring the filters sets the fields directly. It does **not** emit `location_mode_selected` (BQ10) and does **not** count as a BQ4 interaction. Only real user changes produce events, so the analytics never record choices the user did not make in that session.

#### **Lifecycle and scope**

| Data | Storage | Scope | Cleared on sign-out? | Why |
|---|---|---|---|---|
| Explore filters (`explore_filters`) | SharedPreferences, JSON | Device | No | It describes how this phone gets used, like dark mode. It is not sensitive. |
| Pending quest writes (`pending_writes`) | Hive, FIFO list | Account | Yes | Offline accepts and ratings of this account. Sending them as another user would be rejected by RLS. |
| Last recommendation list (`saved_recommendations`) | Hive, `{batch_id, rows}` | Account | Yes | Recommendations are personal. Offline, "Start now" uses them, keeping the original `batch_id` for BQ4 without logging `recommendation_shown` again. |
| Last weather per location (`weather_snapshots`) | Hive, map keyed by coordinates rounded to ~1 km | Account | Yes | Stale-if-error fallback for weather, used only if it is less than 6 h old (less than 3 h to count as rain in Explore). |

There is **no TTL** on the filters: they change only when the user changes them. The weather snapshots carry their own `fetchedAt`, and the age limit is checked when they are read.

#### **Why two storages**

- **SharedPreferences for the filters:** three small flat values, read once and synchronously at launch. It is the lightest option for key-value settings. Storing them as **one JSON value** saves the set together and makes the model easy to extend.
- **Hive for the offline data:** lists and maps of structured records that the repositories read and write as a whole. Most importantly, `LocalDataSource.clear()` wipes the Hive box on sign-out. Putting the filters there would erase them at every sign-out, and putting the account data in SharedPreferences would leak it to the next account.

#### **What is deliberately NOT stored**

| Data | Decision | Reason |
|---|---|---|
| "¿Cómo te sientes hoy?" (session social level, BQ5) | Session only | Mood changes from one moment to the next; yesterday's answer should not drive today's recommendations. |
| Quests skipped with "Ahora no" | Session only | BQ5 excludes them only in the current session by design (`p_excluded_quest_ids`). |
| Rating draft in the completed-quest view | Not stored | It is written in seconds. Once submitted, it goes to the server or to the pending-writes queue. |
| Biometric unlock flag | Not mine (SharedPreferences) | Existing flag, cleared on sign-out so the next account does not inherit the lock. |

#### **Trade-offs**

- Another account signing in on the same phone sees the previous account's filters. This was accepted: the filters are not personal data, and keeping them matches how dark mode already behaves.
- Filters are saved without awaiting the disk write. If the app is killed in the same instant the user changes a filter, that last change can be lost. The cost is one filter tap, in exchange for a UI that never waits for storage.

#### **Implementation**

`lib/models/explore_filters.dart`, `lib/data/local/local_data_source.dart` (`getExploreFilters`, `saveExploreFilters`, `getPendingWrites`, `getSavedRecommendations`, `getWeatherSnapshot`, `clear`), `lib/repository/quest_repository.dart`, `lib/viewmodel/quests/quest_view_model.dart` (`_saveFilters`, `_dropMissingCategory`), `lib/app.dart`.

**Tests** (`test/viewmodel/explore_filters_persistence_test.dart`):
- first launch with nothing saved uses the defaults;
- the three filters survive a restart and still filter the catalog;
- going back to "Todo" is saved too;
- signing out does not erase them;
- a category that left the catalog goes back to "Todo", also after a restart;
- an empty catalog does not discard the saved category;
- "¿Cómo te sientes hoy?" stays session-only.

#### **How to see it**

1. In Explore, choose 60 min, "Donde sea" and a category.
2. Close the app completely (remove it from recent apps) and open it again: Explore opens with the same three filters.
3. Repeat step 2 in airplane mode: the filters are restored the same way, because they never depend on the network.
4. Sign out and sign in: the filters are still there, but "¿Cómo te sientes hoy?" is back to its default.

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


# Kotlin Team

## Business Questions

### 1. Sebastián Maldonado

### BQ9 — Quest Category Performance

**Type:** Type 3 — Feature Analysis

**Question:** What is the completion rate of each Sidequest category among quests accepted during the last 30 days, and which categories have the lowest completion rates?

### How it works

BQ9 uses data from the shared Supabase database to evaluate quest completion rates by category.

- `public.quests` identifies each quest's category.
- `public.user_quests` provides accepted attempts and their completion status.
- `public.analytics_events` records recommendation impressions, acceptances and skipped recommendations.
- `BQ9_CATEGORY_PERFORMANCE_SQL` calculates category-level metrics for the last 30 days.
- The shared Analytics dashboard displays a comparison chart and a detailed table.

The main metric is:

**Completion rate (%) = Completed attempts / Accepted attempts × 100**

Skipped attempts are excluded from the completion-rate denominator.

### Kotlin implementation

The application distinguishes between quests opened from **Smart Picks** and quests opened from the general Explore catalogue.

A `recommendation_accepted` event is recorded only when the quest came from the remote Smart Picks list, a new attempt is created and Supabase confirms the acceptance.

This avoids counting catalogue interactions, resumed attempts or failed remote operations as successful recommendation acceptances.

### Results

The BQ9 calculation was executed against the shared Supabase database and its result was stored in `analytics.bq_results`.

| Category | Accepted | Completed | Completion rate |
|---|---:|---:|---:|
| Learning | 3 | 2 | 66.67% |
| Mindfulness | 10 | 5 | 50.00% |
| Art | 11 | 5 | 45.45% |
| Movement | 11 | 4 | 36.36% |
| Food | 8 | 2 | 25.00% |
| Outdoors | 16 | 2 | 12.50% |

*Snapshot computed on October 29, 2026. Results may change as new activity is recorded.*

**Learning** had the highest observed completion rate, while **Outdoors** had the lowest. These results are descriptive and should be interpreted considering the number of attempts in each category.

### BQ9 — Results Visualization

![BQ9 Analytics Dashboard](https://github.com/user-attachments/assets/afba5b95-72be-47ce-87ce-ec2983f2fdb0)

The Streamlit dashboard retrieves the stored BQ9 results from the shared PostgreSQL database and visualizes completion rates across six quest categories.

The dashboard was successfully validated using real activity data from the shared Supabase database.

The BQ9 results were successfully calculated and stored in the shared Supabase database. The Streamlit dashboard retrieves these results and displays completion rates across six quest categories.

Learning had the highest observed completion rate (66.67%, 2 of 3 attempts), while Outdoors had the lowest (12.50%, 2 of 16 attempts).

The results are based on 59 accepted quest attempts, of which 20 were completed, during the analyzed 30-day period.

The dashboard was validated using the shared PostgreSQL database.

---

### 2. Carlos Poveda

### BQ1 — Module Failures After a Long Resume

**Type:** Type 1 — App Telemetry

**Question:** At what specific software module does the app most frequently crash when a user brings the app back to the foreground after tracking a location-based quest in the background for more than 10 minutes?

**Decision supported:** which module the team fixes first so that coming back to the app after walking to a Nearby quest is reliable, and whether a new release lowered that module's failure rate.

### Why this moment

Returning to the app after a long background period is one of the most fragile moments on Android: the OS may have killed the process, Doze and battery saver pause GPS and network, the connection may have changed and the Supabase session may need a refresh. In Sidequests it happens in the main use case: the user accepts a Nearby quest, puts the phone away, walks to the place and opens the app again.

### Scope decision

The app does not use GPS in the background (battery and extra permissions), so *"tracking a location-based quest in the background"* is implemented as **an accepted, unfinished Nearby (GPS) quest while the app is in the background**.

### How it works

| Piece | Responsibility | Issue |
|---|---|---|
| `SidequestsApplication` + `ProcessLifecycleOwner` | Detects when the whole app (not a single screen) goes to the background and comes back | #21 |
| `ResumeSessionTracker` | A resume qualifies after **>10 min** in the background with an active Nearby quest. The background start is persisted, so the resume is detected even if Android killed the process | #21 |
| `UncaughtExceptionHandler` + `ModuleClassifier` | Fatal crashes are written synchronously before the process dies; the module is taken from the first app frame of the stack trace (`context`, `geocoding`, `catalog`, `ui`…) | #22 |
| `FailureReporter` in `AppViewModel` | Non-fatal failures per module: context (GPS/weather), geocoding, catalogue, Smart Picks, quest progress and photo proof | #22 |
| `TelemetryStore` (SQLite) + `TelemetryUploadWorker` (WorkManager) | Every event is queued on the phone first and uploaded to `analytics_events` when there is internet | #21 #22 |

Events:

- `bq1_resume_after_background` — **denominator**: qualifying resumes.
- `module_failure` — **numerator**: `module`, `fatal`, `after_long_resume` (failure within **5 minutes** of the resume), `online`, `app_version`, `resume_at_millis`.

### Calculation (Sidequests-Analytics)

`BQ1_MODULE_FAILURES_AFTER_RESUME_SQL` (last 30 days, per app version):

**Failure rate (%) = resumes with at least one failure of the module while online / resumes after >10 min with a Nearby quest × 100**

- Each resume is counted once (`session_id` + `resume_at_millis`), so several failures in the same resume do not inflate the rate.
- Failures **without internet** are listed but excluded from the rate: GPS, weather or address failures offline are expected, not bugs.
- The device time (`occurred_at_millis`) is used because events can be uploaded later (a crash is uploaded on the next start).
- The rate is computed per `app_version`, to verify that a fix lowered it.
- Job `--job bq1` stores the result as `BQ1` in `analytics.bq_results`; the dashboard shows a bar chart of the failure rate per module.

### Design decisions

| Decision | Why |
|---|---|
| 5-minute window after the resume | Time the app needs to re-sync GPS, weather, catalogue and Smart Picks after coming back |
| `online` flag | Separates real bugs from expected offline failures |
| Own pipeline instead of Firebase Crashlytics | Crashlytics only reports crashes and does not know the resume context nor non-fatal failures per module; this keeps every BQ in the team's Supabase table |
| Debug-only card in Profile | Simulates a long resume, a failure and a crash to validate the whole chain without waiting 10 minutes; it is not included in release builds |

### Validation

- Unit tests: `ResumeSessionTrackerTest`, `ModuleClassifierTest` (Kotlin) and 3 query tests (Analytics).
- The SQL was executed on PostgreSQL 16 with synthetic events: two failures in the same resume count once, an offline failure is excluded from the rate, a failure outside a long resume is ignored and events older than 30 days are ignored.
- On a Samsung Galaxy S21 FE: the simulated resume is uploaded; in airplane mode failures stay queued (pending counter > 0) and are uploaded when the network returns (counter back to 0); a simulated crash is uploaded on the next start.

### Results

The BQ1 query was executed on the shared Supabase database (October 30, 2026). All events come from the validation sessions on a Samsung Galaxy S21 FE, so they are **test data**: the `ui` crashes and `geocoding` failures were triggered with the debug-only card, while the `catalog` and `recommendations` failures are real errors recorded by the app.

**App version 0.2.0** (4 resumes after >10 min with a Nearby quest):

| Rank | Module | Failures after resume | Fatal | Online | Offline (excluded) | Resumes with a real failure | Failure rate |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | ui | 2 | 2 | 1 | 1 | 1 | 25.00% |
| 2 | geocoding | 8 | 0 | 2 | 6 | 1 | 25.00% |

In total the app recorded 25 resume events and 63 module failures (all versions, including a first build without the `online` and `app_version` fields).

**What the data already shows:**

- The `online` flag works as intended: 6 of the 8 geocoding failures happened without internet and were excluded from the rate, so they do not look like bugs.
- The telemetry also captured **real** failures: `recommendations` (16 `HttpRequestException` after long resumes, recorded while testing in airplane mode with the first build) and one `catalog` failure **with internet**: `permission denied for table quests (42501)`, a backend permission issue that the team can now investigate.
- With real users, the same query ranks the modules by failure rate per app version; the result is stored as `BQ1` in `analytics.bq_results` by `--job bq1`.

**Pull requests:** Kotlin [#55](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/55) · Analytics [#11](https://github.com/Moviles-SEC-2-G25/Sidequests-Analytics/pull/11) (BQ1 query, closes Analytics #9).

---

### 3. Lex Betancourt

### BQ3 — Onboarding Drop-off

**Type:** Type 2

**Question:** At which step of the initial preference setup do users most frequently abandon the process, and how does completing each step affect the acceptance rate of their first recommended Side-Quest?

### How it works

BQ3 combines the initial preference-setup journey with the user's response to the first recommended Side-Quest.

- `public.analytics_events` stores versioned Kotlin onboarding and first-recommendation events.
- `OnboardingRecorder` records step views, completions, explicit skips, setup completion and the first recommendation shown and accepted.
- `BQ3_ONBOARDING_DROPOFF_SQL` retrieves Kotlin v2 events.
- `summarize_bq3` deduplicates deliveries and calculates the funnel and acceptance comparisons.
- The Python pipeline stores the result in `analytics.bq_results`.
- The shared Streamlit dashboard displays drop-off counts, acceptance rates and their denominators.

The four setup steps are:

1. Interests
2. Difficulty
3. Typical time
4. Budget and social preferences

**Drop-off rate (%) = (Explicit skips + Inferred inactivity exits) / (Step completions + Explicit skips + Inferred inactivity exits) × 100**

Recent unfinished journeys remain pending. Under the normal configuration, inactivity is inferred after 24 hours without setup interaction; reopening an unfinished journey refreshes that activity timestamp.

For each step, acceptance is compared between users who completed it and users who did not:

**First-recommendation acceptance rate (%) = Users accepting their first shown quest within the observation window / Users shown a first quest whose full observation window has elapsed × 100**

The denominator is calculated separately for each comparison group. Users without an exposure are excluded; a group without eligible exposures has no rate rather than a rate of 0%.

The analysis selects each user's earliest instrumented journey, with starts in the last 30 days. Its normal observation window is 24 hours.

### Kotlin implementation

The application persists the onboarding journey, its completed steps and selected preferences, allowing an unfinished setup to resume after restarting the app.

The first recommendation is recorded when its Smart Picks card is actually displayed after loading. Refreshing the list does not replace that first exposure.

The onboarding acceptance event links the same user, journey, exposure and quest to a new attempt. Catalogue interactions, a different recommended quest and resumed attempts do not count as acceptance of that first onboarding recommendation.

This event records the user's acceptance action. In the live validation, a separate SQL check also confirmed the corresponding owned quest attempt in Supabase.

Each event has a stable `event_id`, an `onboarding_id`, an increasing sequence number and its original timestamp. Events are saved locally before delivery, and the Analytics calculation deduplicates repeated deliveries.

**Implementation:** `OnboardingRecorder.kt`, `LexLocalStore.kt`, `LexSyncWorker.kt`, `AppViewModel.kt`, `ScreensDiscover.kt`, `bq3.py`, `queries.py`, `pipeline.py` and `dashboard.py`.

### Results

The calculation was executed against the shared Supabase database, stored in `analytics.bq_results` and displayed in the local Streamlit dashboard.

The controlled demonstration used an explicitly configured **five-minute observation window** and included three instrumented journeys.

| Step | Reached | Completed | Explicit skips | Drop-off rate |
|---|---:|---:|---:|---:|
| Interests | 3 | 1 | 2 | 66.67% |
| Difficulty | 1 | 1 | 0 | 0.00% |
| Typical time | 1 | 1 | 0 | 0.00% |
| Budget and social preferences | 1 | 1 | 0 | 0.00% |

| Setup group | Eligible first exposures | First quests accepted within five minutes | Acceptance rate |
|---|---:|---:|---:|
| Completed all four steps | 1 | 1 | 100.00% |
| Skipped before completing any step | 2 | 0 | 0.00% |

*Snapshot computed on October 29, 2026, at 22:35:15 UTC. These are demonstration data, not a population-level estimate.*

Interests had the highest observed drop-off. The same completing user belongs to all four step-completion groups, so the four 100% acceptance bars represent **one accepted quest, not four**. There were no partially completed setups in this snapshot, so it cannot isolate the contribution of individual steps.

### BQ3 — Results Visualizations

<img width="1560" height="500" alt="image" src="https://github.com/user-attachments/assets/9ba055d9-217a-462d-a3f4-ae3c43ee9eda" />

The dashboard retrieves the stored BQ3 result and shows where setup stops and how first-recommendation acceptance differs between step completers and non-completers. The observation window and sample sizes are displayed with the result.

**Published implementation:** [Kotlin PR #51](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/51) and [Analytics PR #13](https://github.com/Moviles-SEC-2-G25/Sidequests-Analytics/pull/13).

---

## Eventual Connectivity Strategies

### 1. Sebastián Maldonado — Offline Quest Catalogue

### Strategy: Network-First with Persistent Cache Fallback

The application requests the latest quest catalogue from Supabase when a refresh is performed. After a successful response, it updates the in-memory catalogue and saves a local JSON snapshot.

If the network request fails, the application attempts to load the last saved catalogue. This allows previously downloaded quests to remain available without internet.

### Functionalities covered

- Explore quest catalogue
- Quest categories and steps
- Local catalogue recovery after restarting the application
- Manual retry after a failed catalogue request

### Connectivity scenarios

| ID | Event | System response | Antipattern avoided | Cache and recovery | Storage |
|---|---|---|---|---|---|
| EC-K1 | Internet fails while loading quests | Displays previously downloaded quests when available | Losing usable data after a network failure | Network-first, cache fallback | Private JSON: quests and steps |
| EC-K2 | The application restarts without internet | Restores the saved catalogue | Depending only on volatile memory | Persistent snapshot recovery | Private JSON file |
| EC-K3 | The first launch occurs without internet and no saved catalogue exists | Shows bundled sample quests, identified as sample data | Presenting sample data as real server data | Bundled fallback | Packaged sample data |
| EC-K4 | Internet returns after a failed request | The user can retry the download | Requiring an application restart | Manual refresh and cache replacement | Memory and private JSON |

### Connectivity diagram

```mermaid
flowchart TD
    A[Explore requests quests] --> B[Request catalogue from Supabase]
    B --> C{Request successful?}
    C -->|Yes| D[Update memory and save JSON]
    D --> E[Display updated quests]
    C -->|No| F{Saved catalogue exists?}
    F -->|Yes| G[Restore saved quests]
    G --> H[Display cached quests]
    F -->|No| I[Use bundled sample quests]
    H --> J[User can retry]
    I --> J
    J --> B
```

**Implementation:** `SidequestsRepository.kt`, `LocalQuestCatalogueStore.kt`, `AppViewModel.kt` and `ScreensDiscover.kt`.

The application does not automatically synchronize every operation when connectivity returns. The catalogue supports manual refresh through the retry action.

---

### 2. Carlos Poveda — Queue, Detect and Degrade Gracefully

Each of Carlos's features has an explicit behaviour without internet. Three patterns are used: **store-and-forward** (data that must reach the server), **stale-if-error** (data the user needs to see) and **detect-and-explain** (actions that only the server can do).

### Functionalities covered

- BQ1 telemetry (resume and module failure events)
- Smart Picks (LRU cache, #23)
- Theme and smart-feature history (DataStore, #31)
- Sprint 2 features: offline/battery banner, reverse geocoding, change password, ambient light theme, smart difficulty (BQ13), smart available time

### Connectivity scenarios

| ID | Event | System response | Antipattern avoided | Cache and recovery | Storage |
|---|---|---|---|---|---|
| EC-C1 | A failure or a long resume happens without internet | The BQ1 event is saved in a local SQLite queue; WorkManager uploads it when a network is available | Losing telemetry exactly when the app fails | Store-and-forward with network constraint and exponential backoff | SQLite (`sidequests_telemetry.db`) |
| EC-C2 | The app crashes | The crash is written synchronously before the process dies and uploaded on the next start | Losing the most important failure | Upload scheduled at app start | SQLite |
| EC-C3 | Smart Picks request fails | The last answer for the same request is shown, labelled *saved (offline)* | Showing an error when a recent answer exists | LRU stale-if-error | Memory (LRU) |
| EC-C4 | The connection drops while using the app | Red *You're offline* banner with Retry on every screen | Silent failures and spinners that never end | — | — |
| EC-C5 | The connection comes back | Catalogue, Smart Picks, context and address are refreshed automatically once | Requiring a manual restart | Automatic refresh on the offline→online transition | — |
| EC-C6 | Address lookup without internet | Keeps the last known address and shows *Address unavailable offline*; retried on reconnection | Blocking the context card | Nominatim LRU cache (32 entries) | Memory |
| EC-C7 | Change password without internet | The dialog explains it needs internet and does not send the request | Generic network error or a queued password change (a credential must never be stored for later) | — | — |
| EC-C8 | App restarted without internet | Theme and smart-feature history are restored | Depending on volatile memory | — | DataStore |

The light sensor theme, smart difficulty and smart available time are computed on the device and work fully offline.

### Connectivity diagram (BQ1 telemetry)

![BQ1 telemetry: SQLite queue and WorkManager upload](https://github.com/user-attachments/assets/df3931c3-47ed-42a1-b810-85b01bee5aa7)

**Implementation:** `Bq1Telemetry.kt`, `TelemetryStore.kt`, `TelemetryUploadWorker.kt`, `CachedRecommendationRepository.kt`, `DeviceStatusMonitor.kt`, `ReverseGeocodingService.kt`, `UserSettingsStore.kt`.

---

### 3. Lex Betancourt — Photo Proofs and Onboarding Events

### Strategy: Local-First Capture with a Persistent Outbox and Background Retry

A valid photo is kept locally and associated with its owner, quest attempt and step before remote delivery. A photo-required step can continue with local evidence while its upload remains pending.

Onboarding state and its analytics events are also saved locally. A WorkManager task delivers queued work when a network connection and the corresponding authenticated account are available. Failed operations remain pending and are retried with exponential backoff.

### Functionalities covered

- Camera photo proof and local step evidence
- Recovery of pending photo uploads after reopening the app
- Automatic upload after connectivity returns
- Manual Retry upload
- Durable onboarding state and delayed delivery of BQ3 events

### Connectivity scenarios

| ID | Event | System response | Antipattern avoided | Recovery | Storage |
|---|---|---|---|---|---|
| EC-L1 | A photo is captured without internet | Keeps valid local evidence, shows a pending upload and permits step completion | Requiring a successful remote upload to use an existing local capture | Persistent outbox and deferred upload | Private JPEG and JSON metadata |
| EC-L2 | The app reopens while the photo upload is pending | Restores the proof association, pending state and open photo-bearing attempt | Depending only on volatile memory | Restore the persisted snapshot | Private JPEG and JSON |
| EC-L3 | Upload or proof registration fails | Preserves the photo and pending state; does not report successful upload | Losing evidence or reporting false success | Retry with the same proof identifier and Storage path | Local outbox and private remote object when present |
| EC-L4 | Connectivity returns | WorkManager can resume queued work; the UI updates after upload and registration are confirmed | Requiring a new capture or app restart | Network-constrained work with exponential backoff | Outbox, Supabase Storage and proof records |
| EC-L5 | BQ3 events cannot be delivered | Retains events with their original timestamps and stable IDs | Losing analytics or treating delivery time as interaction time | Deferred delivery and Analytics deduplication | Private JSON event queue |
| EC-L6 | The user signs out or changes accounts | Retains the previous owner's queued work without displaying or uploading it under another account | Mixing private evidence between users | Resume delivery when the owning account is available again | Owner-scoped records in private storage |

### Connectivity diagram

```mermaid
flowchart TD
    A[Camera captures a valid JPEG] --> B[Persist local proof and outbox entry]
    B --> C[Show local capture and pending upload]
    C --> D[Allow completion of the photo-required step]
    C --> E{Network available?}
    E -->|No| F[Keep evidence on the device]
    F --> E
    E -->|Yes| G[WorkManager validates the owning account]
    G --> H[Upload or verify the private object]
    H --> I[Register or verify the proof record]
    I --> J{Both operations confirmed?}
    J -->|No| K[Keep pending and retry with backoff]
    K --> E
    J -->|Yes| L[Mark uploaded and update the UI]
```

### Validation and limitations

On a physical Android phone, a photo was captured offline, recovered after closing and reopening the app, and uploaded automatically after connectivity returned without pressing Retry. An independent Supabase check confirmed one proof record and its private Storage object.

Account separation, cancellation and retry edge cases also have automated coverage; they were not all repeated manually on the phone.

The quest attempt must first be accepted online. Offline reopening requires a valid cached session. This contribution does not implement a general offline queue for every quest-lifecycle operation.

WorkManager schedules execution according to Android's constraints; reconnection does not guarantee immediate execution. A force-stop can defer background work until the app is reopened.

**Implementation:** `LexSyncWorker.kt`, `PhotoProofSyncEngine.kt`, `PhotoProofRepository.kt`, `LexLocalStore.kt`, `AppViewModel.kt` and `SidequestsApp.kt`.

---

## Multi-threading/Concurrency Strategy

### 1. Sebastián Maldonado — Kotlin Coroutines for Network and Storage Operations

The application uses Kotlin Coroutines to perform network and file operations without blocking the main UI thread.

### Implementation

- `viewModelScope.launch` starts asynchronous operations tied to the ViewModel lifecycle.
- `withContext(Dispatchers.IO)` handles catalogue downloads and local file operations.
- `StateFlow` exposes loading, success and error states to Jetpack Compose.

### Why this strategy?

Network and disk operations can take an unpredictable amount of time. Moving these operations to an I/O dispatcher allows the application interface to remain responsive.

The ViewModel coordinates the requests and updates the UI when the repository returns a result.

**Implementation:** `AppViewModel.kt` and `SidequestsRepository.kt`.

---

### 2. Carlos Poveda — WorkManager for Deferrable Uploads + Coroutines

### Implementation

- **WorkManager** (`TelemetryUploadWorker`, a `CoroutineWorker`) uploads the BQ1 queue in the background with a `NetworkType.CONNECTED` constraint, exponential backoff and unique work (`APPEND_OR_REPLACE`). It runs even if the user leaves the app and survives restarts.
- **`Dispatchers.IO`** for SQLite reads/writes and the upload loop; a dedicated `CoroutineScope(SupervisorJob() + Dispatchers.IO)` in `Bq1Telemetry`, so a failing insert never cancels the others.
- **`Mutex`** in `CachedRecommendationRepository` (Smart Picks) and in the Nominatim client, so concurrent coroutines do not corrupt the LRU map and requests respect the 1 request/second policy.
- **DataStore** performs its file I/O on its own background dispatcher; the ViewModel only collects `Flow`s.
- **Lifecycle-aware collection** (`repeatOnLifecycle(STARTED)`) for the connectivity, battery and light sensor monitors: they only run while the screen is visible.

### Why this strategy?

Telemetry is *deferrable but guaranteed* work: it does not need to happen now, but it must eventually happen even if the app is closed. That is exactly WorkManager's purpose, while short UI-bound work stays in coroutines tied to the ViewModel.

**Implementation:** `TelemetryUploadWorker.kt`, `Bq1Telemetry.kt`, `CachedRecommendationRepository.kt`, `MainActivity.kt`.

---

### 3. Lex Betancourt — Serialized Local Updates and Background Photo Synchronization

The application combines lifecycle-scoped coroutines, I/O dispatching and synchronization to keep photo and onboarding operations consistent without blocking the Compose UI.

### Implementation

- `viewModelScope.launch` coordinates asynchronous onboarding and photo-state operations.
- `withContext(Dispatchers.IO)` handles private-file and upload operations. The local dispatcher is injectable for deterministic tests.
- `LexLocalStore` synchronizes read-modify-write operations so callers do not overwrite each other's outbox updates.
- Separate mutexes serialize onboarding changes and photo-progress updates in `AppViewModel`.
- A per-owner mutex in `PhotoProofSyncEngine` serializes photo drains, including when a manual retry replaces an existing worker.
- WorkManager maintains a unique work chain per owner, constrained by network availability.
- `StateFlow` exposes state changes to Compose, including pending counts and upload status.

### Why this strategy?

File access and remote requests have unpredictable duration. I/O dispatching keeps this work away from the UI thread, while synchronization protects state when capture callbacks, account restoration and background workers overlap.

Serializing photo delivery also reduces duplicate retry operations. Retry safety uses a stable proof identifier and checks existing remote state rather than assuming that every failed acknowledgement means the upload failed.

Automated ViewModel tests clear their ViewModels and await scope cancellation before restoring the main dispatcher, preventing unfinished work from leaking into later tests.

**Implementation:** `AppViewModel.kt`, `LexLocalStore.kt`, `LexSyncWorker.kt` and `PhotoProofSyncEngine.kt`.

---

## Local Storage Strategy

### 1. Sebastián Maldonado — Persistent Quest Catalogue

### Strategy: Private JSON File Storage

The application stores the most recently downloaded public quest catalogue in Android's private application storage.

The saved snapshot contains:

- Quest information
- Quest steps

The catalogue file does not store authentication tokens, user credentials, private mission progress or photographic evidence.

### Why JSON storage?

- The catalogue can be serialized as a complete snapshot.
- No relational queries are required.
- It can be recovered after the application process is closed.
- It avoids introducing an unnecessary database dependency for this data.

### Reliability

`LocalQuestCatalogueStore` uses a temporary file before replacing the previous snapshot, reducing the risk of losing the last valid catalogue during an interrupted write.

Malformed local JSON is handled without crashing the catalogue reader.

**Implementation:** `LocalQuestCatalogueStore.kt` and `SidequestsRepository.kt`.

---

### 2. Carlos Poveda — SQLite Queue + DataStore Preferences

### Strategy 1: SQLite queue for BQ1 telemetry

`TelemetryStore` (`SQLiteOpenHelper`, table `pending_events`) keeps the telemetry events until they are uploaded.

- **Why a database:** events are appended one by one from several threads, read in ordered batches of 50 and deleted by id after the upload — row-level operations that a single JSON file would have to rewrite completely.
- **Why SQLite directly and not Room:** Room needs the KSP annotation processor, and with the project's AGP 9 (built-in Kotlin) that means changing the root build configuration. The queue has a single table, so `SQLiteOpenHelper` gives the same guarantees without that risk.
- **Bounded:** at most 500 rows, so a phone that stays offline for days does not grow the database without limit.
- **Crash-safe:** the crash handler writes synchronously before the process dies.
- No credentials or personal data are stored: module, exception class, a short message, app version and timestamps.

### Strategy 2: DataStore (Preferences) for settings and history

`DataStoreSettingsStore` keeps:

| Data | Scope |
|---|---|
| Dark mode and automatic theme (light sensor) | Device |
| Smart available time history | Per user id |
| Smart difficulty history (BQ13) and last dismissed suggestion | Per user id |

- **Why DataStore:** small key-value data, asynchronous and transactional, the recommended replacement for SharedPreferences.
- **Per user:** two accounts on the same phone never mix their histories.
- **Reliability:** read errors fall back to defaults; a compact codec skips corrupted entries instead of crashing; saving starts only after each restore, so defaults never overwrite saved data.

**Implementation:** `TelemetryStore.kt`, `UserSettingsStore.kt`, `AppViewModel.kt`.

---

### 3. Lex Betancourt — Persistent Photo Evidence and Onboarding Outbox

### Strategy: Private Files with a Serialized JSON Outbox

The application keeps captured JPEGs in private application files. Their metadata, onboarding journeys and queued events are stored in `noBackupFilesDir/lex_outbox_v1.json`.

The JSON state contains:

- Owner-scoped onboarding journeys, selected preferences and completed steps
- First-recommendation exposure and acceptance state
- Pending analytics events with stable IDs, sequence numbers and original timestamps
- Photo identifiers, local file paths, attempt/step associations, upload status and retry counts
- Snapshots used to restore open photo-bearing quest attempts

Photo bytes are stored in JPEG files, not embedded in JSON or analytics events. This outbox does not store passwords or authentication tokens.

### Why private files and JSON?

- The state can be serialized as a small snapshot without relational queries.
- JPEGs remain available independently of the network.
- Pending work and unfinished setup survive process restarts.
- The design reuses the existing private photo-file flow without adding a database dependency for this scope.

### Reliability

`LexLocalStore` writes a temporary file, flushes it with `fsync` and atomically replaces the previous JSON file. Journey changes and their generated events are saved in the same state update.

Malformed state is surfaced as a recovery error rather than silently discarded. A missing photo file is marked as missing and requires recapture. A valid local photo is retained after upload failure.

Signing out does not transfer queued evidence to another account. Closed photo-bearing attempts are not restored as active, while their outstanding photos can still be delivered under the owning account.

**Implementation:** `LexLocalStore.kt`, `OnboardingRecorder.kt`, `PhotoProofSyncEngine.kt`, `LexSyncWorker.kt` and `AppViewModel.kt`.

---

## Cache Strategy

### 1. Sebastián Maldonado — Quest Catalogue Cache

**Strategy:** Network-First with Cache Fallback.

The repository keeps the available quest catalogue in memory and saves a persistent copy after a successful download.

### Read strategy

1. Request the latest catalogue from Supabase.
2. If successful, update the memory cache and save the JSON snapshot.
3. If the request fails, attempt to load the previously saved snapshot.
4. If no saved catalogue exists, use the bundled sample quests.

### Cache invalidation

There is no time-based expiration for the saved catalogue.

A successful remote refresh replaces the cached information with the latest downloaded snapshot. This is suitable for a catalogue that does not require continuous updates every second.

### Benefits

- Previously downloaded quests remain available without internet.
- The application can recover catalogue data after restarting.
- The UI can reuse quest information already loaded into memory.
- Failed network requests do not automatically remove the last saved catalogue.

### Limitations

Cached quests can become outdated while the device is offline. The user must refresh the catalogue when internet access is available to retrieve newer information.

**Implementation:** `SidequestsRepository.kt` and `LocalQuestCatalogueStore.kt`.

---

### 2. Carlos Poveda — Smart Picks LRU Cache with TTL

**Strategy:** Cache-first within a TTL, LRU eviction, stale-if-error.

`CachedRecommendationRepository` is a decorator in front of the Smart Picks RPC (`recommend_quests`); the ViewModel uses it through the same `RecommendationRepository` interface.

### What is cached

The answer of the RPC for a request — the recommended quest ids and scores — keyed by everything that changes it: available time, social level, interests, location mode, excluded quests and limit. Quest details are not duplicated; they come from the saved catalogue.

### Read strategy

1. Same request within **10 minutes** → served from memory (*cached*), no network call.
2. Otherwise → call the RPC and store the answer.
3. If the call fails → return the last answer for the same request, even if older than 10 minutes (*saved (offline)*).

### Eviction and invalidation

- **LRU, 16 entries** (`LinkedHashMap` in access order + `removeEldestEntry`): keeps the combinations the user repeats.
- **TTL 10 minutes:** recommendations change with time and with what the user already did.
- In memory only: answers expire in minutes, so persisting them would show outdated picks after a restart.

### Benefits

- Switching between time filters and back is instant and saves data and battery.
- Smart Picks keep working offline with the last known answer.

### Limitations

The cache is lost when the process ends; the first request after a restart always goes to the network (or falls back to the local recommendation logic offline).

**Implementation:** `CachedRecommendationRepository.kt` (tests: `CachedRecommendationRepositoryTest`). Also: the Nominatim client keeps an LRU cache of 32 addresses keyed by coordinates rounded to ~100 m.

___
# Julian Ramirez Contributions

---

## Business Questions

### 4. Julian

### BQ7 — Group vs. Individual Quest Performance

**Type:** Type 3 — Feature Analysis

**Question:** How does the performance of group quests compare with individual quests in terms of adoption, acceptance, completion and abandonment?

### How it works

BQ7 analyzes user activity associated with group and individual quests over the last 30 days.

- `public.quests` provides the quest classification through the `is_group` field.
- `public.user_quests` provides user quest activity and attempt status.
- `compute_bq7()` processes the data and calculates the comparison metrics.
- The Analytics pipeline executes the BQ7 job.
- The resulting metrics are stored in `analytics.bq_results`.

### Metrics

The analysis compares:

| Metric | Description |
|---|---|
| Adoption | User activity associated with group and individual quests. |
| Acceptance | Quest attempts accepted by users. |
| Completion | Accepted attempts that reached completion. |
| Abandonment | Accepted attempts that were abandoned. |

The analysis uses a 30-day observation period to compare both quest classifications.

### Implementation

The implementation was added to the shared Sidequests-Analytics repository.

- Added the BQ7 SQL query in `queries.py`.
- Implemented `compute_bq7()` to process the comparison.
- Integrated the BQ7 job into `pipeline.py`.
- Added tests and documentation for the new analysis.
- Stored the calculated results in `analytics.bq_results`.

### Data limitation

The current database schema identifies whether a quest is classified as a group quest through `is_group`. However, it does not store actual group membership or the participants who joined each group quest.

Therefore, BQ7 compares quest classifications and recorded user activity. It cannot independently establish whether users actually participated together in a group.

---



## Multi-threading/Concurrency Strategy

### 1. Julian Ramirez — Concurrent Context Retrieval 

### Strategy: Parallel Execution with Kotlin Coroutines

The context retrieval process was improved to execute independent operations concurrently.

Previously, retrieving user context could involve waiting for independent information such as the device location and current time. These operations do not depend on each other, so they can run in parallel.

Weather retrieval, however, depends on obtaining a valid location first.

### Implementation

- `async` is used to start independent operations concurrently.
- `coroutineScope` coordinates the concurrent tasks and preserves structured concurrency.
- Location and current time are retrieved in parallel.
- Weather retrieval starts only after a valid location is available.
- `withContext(Dispatchers.IO)` is maintained for I/O operations.
- Cancellation and exceptions are propagated through the coroutine scope.

### Functional scenarios

| ID | Scenario | Expected behavior |
|---|---|---|
| CTX-1 | Location and time are requested. | Both operations execute concurrently. |
| CTX-2 | Location is successfully retrieved. | Weather retrieval starts using the obtained coordinates. |
| CTX-3 | Location is unavailable. | Weather retrieval is skipped. |
| CTX-4 | A concurrent operation fails or is cancelled. | The error or cancellation is propagated correctly. |

### Concurrency diagram

<img width="287" height="321" alt="image" src="https://github.com/user-attachments/assets/709d26fa-e568-433f-befb-c92389171bc0" />

### Why this strategy?

Location and time retrieval are independent operations. Running them concurrently reduces the time required to obtain the complete context.

Weather retrieval remains dependent on location, avoiding unnecessary requests when no valid coordinates are available.

Structured concurrency also ensures that the operations remain within the lifecycle of the parent coroutine.

**Implementation:** `ContextManager.kt` and `ContextManagerTest.kt`.

---

## Local Storage Strategy

### 1. Julian Ramirez — Active Quest Local Progress Persistence 

### Strategy: Local Progress Snapshots Using the Existing LexLocalStore

The application persists active quest progress locally so users can recover an unfinished quest after leaving the active quest screen or recreating the ViewModel.

The implementation reuses the existing `LexLocalStore` rather than introducing a separate storage mechanism.

### What is stored

Each active quest progress snapshot contains:

| Field | Description |
|---|---|
| `userId` | Owner of the quest attempt. |
| `questId` | Identifier of the quest. |
| `attemptId` | Identifier of the specific attempt. |
| `currentStep` | Current quest step. |
| `completedSteps` | Steps already completed. |
| `closed` | Indicates whether the attempt is closed. |

### Persistence strategy

Progress is saved throughout the active quest lifecycle:

1. When the user accepts a quest, an initial snapshot is created.
2. When the user changes or completes a step, the snapshot is updated.
3. When the user saves and leaves the quest, progress is persisted.
4. When the user abandons or closes the quest, the snapshot is updated accordingly.
5. When the authenticated account is attached again, eligible unfinished progress is restored.

### Functional scenarios

| ID | Scenario | Expected behavior |
|---|---|---|
| PRG-1 | The user accepts a quest. | An initial progress snapshot is saved. |
| PRG-2 | The user completes a step. | The current step and completed steps are updated. |
| PRG-3 | The user leaves an active quest. | The latest progress is persisted locally. |
| PRG-4 | The ViewModel is recreated. | The unfinished quest can be restored. |
| PRG-5 | A different account signs in. | Only progress belonging to the authenticated user is restored. |

### Restoration diagram

<img width="202" height="321" alt="image" src="https://github.com/user-attachments/assets/3dc01402-f612-40f0-bcea-c2f3cdcbb54d" />

### Why reuse the existing storage?

- Avoids creating a second local storage mechanism for quest progress.
- Keeps active quest information associated with the existing local data structure.
- Allows progress to survive ViewModel recreation.
- Preserves account isolation by associating snapshots with the authenticated user.

**Implementation:** `AppViewModel.kt`, `LexLocalStore` and `Sprint3LocalFlowTest.kt`.

---

## Cache Strategy

### 1. Julian — Open-Meteo Weather Cache

**Strategy:** In-memory LRU cache with TTL and stale-if-error fallback.

The Open-Meteo weather provider uses a local in-memory cache to reduce repeated network requests for the same geographic location.

The cache stores recently retrieved weather information and returns it directly while the entry remains valid.

### What is cached

Weather information is stored by geographic location.

- Coordinates are rounded to two decimal places when generating cache keys.
- The cache supports up to three different locations.
- Each entry has a 10-minute time-to-live (TTL).

### Read strategy

1. The provider receives a weather request for a location.
2. It generates the cache key using the rounded coordinates.
3. If a valid entry exists, the cached weather is returned without making a network request.
4. If the entry is missing or expired, the provider requests updated information from Open-Meteo.
5. If the request succeeds, the cache is updated.
6. If the request fails and a previous value exists, that value is returned as stale data.
7. If no previous value exists, the provider returns `null`.

### Cache invalidation and eviction

- **TTL: 10 minutes.** Entries are refreshed after expiration.
- **LRU: 3 locations.** When the cache exceeds its capacity, the least recently used entry is evicted.
- **Successful refresh only.** An existing entry is replaced only after a successful network response.
- **Mutex synchronization.** Cache reads and refresh operations are coordinated to prevent duplicated concurrent requests.

### Functional scenarios

| ID | Scenario | Expected behavior |
|---|---|---|
| WTH-1 | A valid cached entry exists. | Weather is returned without a network request. |
| WTH-2 | A cached entry has expired. | The provider attempts to refresh the information. |
| WTH-3 | A different location is requested. | A separate cache entry is used. |
| WTH-4 | A refresh fails but an older value exists. | The previous value is returned and marked as stale. |
| WTH-5 | A request fails without a previous value. | The provider returns `null`. |
| WTH-6 | More than three locations are stored. | The least recently used entry is removed. |

### Cache diagram

<img width="362" height="237" alt="image" src="https://github.com/user-attachments/assets/87890c04-8217-4980-a3fa-96128113d402" />

### Why this strategy?

Weather information changes over time, so permanent storage would risk presenting outdated conditions.

An in-memory cache with a short TTL reduces unnecessary requests while keeping the information reasonably fresh.

The stale-if-error fallback also allows the application to retain the last successfully retrieved weather information when the network is unavailable.

**Implementation:** `WeatherService.kt`, `ContextModels.kt` and `OpenMeteoWeatherProviderTest.kt`.

---

## Testing Summary

| Feature | Main testing scenarios |
|---|---|
| Concurrent Context Retrieval | Parallel execution, unavailable location, error propagation and cancellation. |
| Active Quest Local Progress Persistence | Snapshot storage, progress restoration, unfinished quests and account isolation. |
| Open-Meteo Weather Cache | Cache hits, TTL expiration, location separation, stale fallback and LRU eviction. |
| BQ7 | Query computation, metric processing and Analytics pipeline integration. |




_____
# ethics video
https://uniandes-my.sharepoint.com/:v:/g/personal/jr_ramireza1_uniandes_edu_co/IQCvWiAbjHITRLEtHElAM06FAc63NSlhVJsKLv4BPS119FM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=4gC97n
____