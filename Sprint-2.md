# **1. Business Questions**
## **Type 1 — App Telemetry**

**BQ1:**  
At what specific software module does the app most frequently crash when a user brings the app back to the foreground after tracking a location-based quest in the background for more than 10 minutes?

**BQ2: Group Challenge Module**  
How many participants successfully join a Group Challenge, and how often does the Group Challenge module fail to create, register, or update participant progress during an active challenge?

## **Type 2 — Direct User Experience Improvement**

**BQ3: Onboarding Drop-off**  
At which step of the initial preference setup do users most frequently abandon the process, and how does completing each step affect the acceptance rate of their first recommended Side-Quest?

**BQ4: Instant Plans**  
How much does providing ready-to-execute Side-Quest plans reduce the time and number of interactions required for a user to start a Side-Quest?

**BQ5: Personalized Quest Recommendation:**  
Given the user's available time, preferred level of social interaction, interests, and previous quest interactions, which three available Sidequests have the highest relevance for the current session?

**BQ6: Quest Abandonment Reasons**  
What are the most frequent reasons users select when abandoning an active Side-Quest, and how do these reasons vary according to the quest's estimated duration, cost and distance?

## **Type 3 — Feature Analysis**

**BQ7: Group Challenge Adoption**  
What percentage of active users join at least one Group Quest Challenge, and how does the completion rate of group challenges compare with individual Side-Quests for the same users?

**BQ8: Recommendation Diversity**  
How does increasing the diversity of Side-Quest recommendations affect acceptance and return rates among users who have already completed multiple Side-Quests?

**BQ9: Quest Category Performance:**  
What is the completion rate of each Sidequest category among quests accepted during the last 30 days, and which categories have the lowest completion rates?

**BQ10: Location-Independent Mode Usage**  
What proportion of sessions uses the location-independent filter instead of location-based Side-Quests, and how do time of day and weather conditions affect that proportion?

## **Type 4 — Benefits from Data**

**BQ11:**  
What are the specific commercial blocks in Bogotá where users spend more than 20 minutes completing physical sidequests on weekends, providing high-value foot-traffic data to pitch to local businesses for sponsored "checkpoint" quests?

**BQ12: Sponsored Quest Performance**  
What is the acceptance and completion rate of sponsored Side-Quests compared with non-sponsored ones, segmented by business category and by the user's declared interests?

## **Type 5 — Combined Business Questions**

**BQ13: Adaptive Quest Optimization:**  
For users who frequently skip recommended Side-Quests, how does automatically adapting quest duration, difficulty, and category based on previous interactions affect both recommendation acceptance rate and overall quest completion rate?

**BQ14: Social Comfort Personalization:**  
For users with low willingness to participate in socially demanding activities, does adapting Side-Quest recommendations to their preferred social exposure level increase completion and return rates compared with showing non-personalized social challenges?


# **2. Analytics Pipeline**
<img width="1600" height="450" alt="image" src="https://github.com/user-attachments/assets/17b6be7a-13c2-46ef-97d3-b27d670d6076" />

# **3. Architectural Design**

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/7bd453ee-c39e-45b0-8e3e-2da6b1ae43ba" />
<img width="1600" height="800" alt="image" src="https://github.com/user-attachments/assets/56700f2e-77f3-421c-9657-4ee4bf1b2e06" />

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

### **Alejandro Pardo**
* **Business Question Feature:**
* **Design pattern and Architecture Tactic:**
* **Views Implemented:**
* **Functionalities:**

