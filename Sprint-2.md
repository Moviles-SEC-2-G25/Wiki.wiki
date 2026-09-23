# **1. Business Questions**

# **2. Analytics Pipeline**
<img width="1600" height="450" alt="image" src="https://github.com/user-attachments/assets/17b6be7a-13c2-46ef-97d3-b27d670d6076" />

# **3. Architectural Design**

<img width="1600" height="1004" alt="image" src="https://github.com/user-attachments/assets/7bd453ee-c39e-45b0-8e3e-2da6b1ae43ba" />
<img width="1600" height="875" alt="image" src="https://github.com/user-attachments/assets/56700f2e-77f3-421c-9657-4ee4bf1b2e06" />

# **4. Implemented Features**
## **4.1 Group**
* Analytics Pipeline
* Backend: Supabase

## **4.2 Individual**
### **Lucas Mejía**
* **Business Question Feature:** <br> Implemented BQ number 3 from the analytics pipeline. BQ3 was created as a session-level onboarding funnel analysis using the shared _analytics_events_ table. A new event contract records each completed onboarding step with its order and name, implemented in Flutter for the “welcome” and “preferences” screens. The analytics query deduplicates step completions per session, calculates reach and drop-off between consecutive steps, and excludes the final step. Its results are stored as a versioned BQ3 entry in analytics.bq_results, allowing the dashboard to display the results without changes. The implementation was validated end-to-end using real onboarding sessions, including one abandoned after the first step, confirming that the “welcome” step produced a non-zero drop-off rate.

* **Design pattern and Architecture Tactic:**
  * **Cache Tactic (Availability):** Implemented the cache tactic to maintain information availability in the app. Created the _QuestRepository_ which uses a write-through cache to improve availability and resilience when the remote backend is unavailable. _LocalDataSource_ stores structured quest data in Hive (`sidequests_cache`) and small flags in _SharedPreferences_. Whenever a remote fetch succeeds, the repository immediately updates the local cache (`cacheQuestCatalog` and `cacheUserQuests`), keeping it refreshed opportunistically rather than on a schedule. If the remote request fails, the repository returns the last cached copy instead of propagating the error. Since there is no TTL or invalidation mechanism, cached data remains until a successful fetch replaces it or `LocalDataSource.clear()` removes it on sign-out. The purpose of this tactic is to prioritize availability and offline resilience over strict data freshness.
  * **Repository Pattern:** Implemented the Repository Pattern to separate ViewModels from the details of data access. _AuthRepository_, _ProfileRepository_, _QuestRepository_, and _SocialRepository_ sit between the ViewModels and the remote _SupabaseRemoteDataSource_ and local _LocalDataSource_, which are injected through `app.dart`. ViewModels therefore interact with domain-level methods such as `getCatalog()` and `signUp()` without depending directly on Supabase, Hive, or other storage technologies. Repositories also translate backend-specific exceptions such as `PostgrestException` and `AuthException` into the common `AppException` type. The purpose of this pattern is to centralize data access and error handling while decoupling the rest of the application from specific backend and storage implementations.

* **Views Implemented**
  * **Explore Page:** Implemented and connected to the recommendation engine.
  * **Near Me Map:** Implemented and connected to the proximity smart feature to list location-based sidequests near the user.
  * **Onboarding Page:** Implemented with questionnaires for capturing initial user preferences.

* **Functionality**
  * **Smart Feature:** Implemented a geo-localization feature using `LocationService` for safe GPS handling and `ContextManager` to optimize power consumption dynamically. This system retrieves the user's location to power backend recommendations and allows `NearbyView` to calculate precise straight-line distances using the Haversine formula, successfully listing and sorting sidequests near the user.