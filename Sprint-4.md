# **Value Proposition Analysis**

## Original Value Proposition

> For university students who want more variety in their free time but are held back by planning effort, choice overload, limited time, or social friction, Sidequests transforms available moments into small personalized challenges adapted to the user's interests and current context, making trying something new easier than planning it independently.

The original value proposition of Sidequests focused on reducing the friction associated with discovering, selecting, and starting new activities. University students may have available free time but often return to familiar routines because organizing a different experience requires additional effort, planning, and decision-making.

Throughout Sprints 2, 3, and 4, the application evolved from a personalized quest recommendation platform into a broader experience that supports activity discovery, execution, participation, progress tracking, and reflection.

## Relationship Between the Value Proposition and the Implemented Features

| Original user need | Implemented solution | Contribution to the value proposition |
|---|---|---|
| Reduce planning effort | Smart Picks and Instant Plan | Provides relevant, ready-to-execute activities without requiring extensive independent planning. |
| Find relevant activities | Personalized and context-aware recommendations | Considers available time, interests, difficulty, social preferences, location, and contextual information. |
| Reduce uncertainty before starting an activity | Quest details, estimated duration, cost, difficulty, and location | Helps users make more informed decisions before accepting a quest. |
| Overcome repetitive routines | Recommendation diversity and contextual alternatives | Provides opportunities to discover activities outside the user's usual categories. |
| Improve motivation and social participation | Group Challenges | Allows users to create and join shared challenges while tracking their individual progress. |
| Reflect on previous experiences | Personal Quest History | Allows users to search, filter, and review completed, abandoned, and ongoing quests. |
| Maintain usability under unstable connectivity | Eventual connectivity, local storage, and caching strategies | Keeps previously downloaded information accessible and refreshes it when connectivity returns. |
| Support efficient mobile experiences | Multithreading and micro-optimizations | Reduces unnecessary processing and moves appropriate computational work away from the main UI thread. |

## Evolution of the Product

```mermaid
flowchart LR
    A["Available free time"] --> B["Personalized recommendations"]
    B --> C["Select a Side-Quest"]
    C --> D["Individual or group experience"]
    D --> E["Track personal progress"]
    E --> F["Review previous experiences"]
    F --> G["Identify interests and future opportunities"]
```

The application now supports more stages of the user's experience. Instead of focusing exclusively on recommending activities, Sidequests also provides tools that help users participate in challenges, track their activities, and revisit their previous experiences.

Personal Quest History strengthens the value proposition by allowing users to understand their own activity history. Group Challenges extends the experience by introducing a collaborative alternative for users who prefer to participate with others.

These features address two additional sources of friction: difficulty maintaining motivation and difficulty organizing shared activities.

## Business Questions and Data-Driven Product Decisions

The Business Questions implemented throughout the project provide mechanisms for evaluating the application's functionality and identifying opportunities for improvement.

| Business Question | Relationship to the value proposition |
|---|---|
| BQ2 — Group Challenge Module | Evaluates successful participation and the reliability of challenge creation, registration, and progress updates. |
| BQ4 — Instant Plans | Evaluates whether ready-to-execute activities reduce the effort required to start a quest. |
| BQ5 — Personalized Recommendations | Supports the identification of relevant activities according to user preferences and contextual information. |
| BQ6 — Abandonment Reasons | Helps identify obstacles that prevent users from completing activities. |
| BQ7 — Group Challenge Adoption | Provides information about the adoption and performance of group versus individual activities. |
| BQ8 — Recommendation Diversity | Supports the evaluation of whether diverse recommendations are associated with continued engagement. |
| BQ9 — Quest Category Performance | Identifies categories with lower completion rates and potential opportunities for improvement. |
| BQ10 — Location-Independent Usage | Helps evaluate the relevance of activities that do not require a specific physical location. |
| BQ11 — Weekend Commercial-Block Activity | Uses observed activity during completed physical Side-Quests to identify pilot locations that could be evaluated for sponsored checkpoint quests. Only blocks with at least five qualifying participants are reported. |
| BQ12 — Sponsored Side-Quests | Supports the evaluation of sponsored content and its relationship with user acceptance and completion. |
| BQ13 — Adaptive Difficulty | Evaluates the relationship between difficulty adaptation and quest acceptance or completion. |
| BQ14 — Social Comfort Personalization | Tests whether adapting Smart Picks to how social a user is willing to be keeps low-comfort users completing quests and coming back, instead of pushing social or group challenges they skip. |

### Sprint 4 Validation Evidence

The Group Challenges module was evaluated through functional tests involving two different user accounts.

| Metric | Observed result |
|---|---:|
| Group challenges created | 1 |
| Participant memberships | 2 |
| Participants joining an existing challenge | 1 |
| Successful challenge creation operations | 1 |
| Successful registration operations | 1 |
| Successful progress update operations | 5 |
| Total successful operations | 7 |
| Recorded operation failures | 0 |

These results demonstrate that the implemented module can support shared challenges, independent participant progress, and the collection of operational telemetry.

However, the results correspond to functional validation and should not be interpreted as evidence of widespread adoption or long-term user engagement.

Personal Quest History was also validated by retrieving 27 quest attempts from a test account and checking search, filtering, offline access, persistent storage, and automatic refresh after reconnection.

**Attempt Evidence (F54, Kotlin)** was validated on a physical Android device. A previously uploaded photo reopened from its local copy in airplane mode after the app process was restarted. The photo stayed visible when connectivity returned, and the offline notice cleared.

| Attempt Evidence gallery | Full-screen photo viewer |
|---|---|
| <img width="240" alt="image" src="https://github.com/user-attachments/assets/c8301ce4-6182-4538-a431-bd48fa7fcd4d" /> | <img width="240" alt="image" src="https://github.com/user-attachments/assets/9d2b69f1-5a5b-4039-b6a4-06ac0df5ccf7" /> |

Social comfort personalization (BQ14, Kotlin) was validated on a Samsung Galaxy S21 FE (SM-G990E, Android 15) with a real account. The view loaded the account's history (solo quests: 5 finished, 2 left). Choosing **Low** with **Adapt my Smart Picks** on made Explore show "Adapted to your social comfort (Low)", and the server returned only solo quests. After the app was force-stopped and reopened, the level was still Low. In airplane mode, the view showed the offline notice and "Showing your saved history", changing to **Medium** applied immediately, and 2 analytics events were shown as waiting for internet. About 6 seconds after reconnecting, the history refreshed, the offline notices disappeared and the pending events dropped to 0 (`TelemetryUploadWorker` finished with `SUCCESS`).

| Entry from Profile | Low + adaptation on | Smart Picks adapted |
|---|---|---|
| <img src="images/carlos-s4/profile-entry.png" width="240"> | <img src="images/carlos-s4/social-comfort-low-adapted.png" width="240"> | <img src="images/carlos-s4/smart-picks-adapted.png" width="240"> |

| Online (real history) | Airplane mode (saved history, 2 events waiting) | After reconnecting (pending events = 0) |
|---|---|---|
| <img src="images/carlos-s4/social-comfort-online.png" width="240"> | <img src="images/carlos-s4/social-comfort-offline.png" width="240"> | <img src="images/carlos-s4/social-comfort-reconnected.png" width="240"> |

These tests provide evidence that the implemented functionalities operate under the evaluated scenarios. Additional user studies would be required to establish their impact on students' routines and motivation.

## Revenue Model: Sponsored Side-Quests

The proposed revenue model remains Sponsored Side-Quests.

Local businesses, cultural institutions, university organizations, and event organizers could sponsor relevant activities that appear within the existing Side-Quest format.

Sponsored activities should remain clearly identified and should respect the user's interests, available time, budget, location, and preferences.

BQ12 supports this revenue model by comparing the acceptance and completion rates of sponsored and non-sponsored quests, including segmentation by business category and declared user interests.

This information could help the team evaluate the relevance of sponsored activities and identify whether commercial content negatively affects the user experience.

The revenue model is consistent with the original value proposition because users can continue accessing the core discovery experience without being required to pay for each activity.

Nevertheless, commercial viability has not yet been demonstrated. Further validation would require actual sponsorship agreements, sufficient user activity, and evidence of business willingness to pay.

## Final Assessment

The final implementation remains aligned with the original value proposition of reducing the effort required to discover and start meaningful activities.

Sprint 4 extends that proposition by introducing personal activity history, collaborative challenges, and additional data-driven mechanisms for evaluating the application.

Technical strategies such as eventual connectivity, local storage, caching, multithreading, and micro-optimizations support the reliability and accessibility of the experience.

The implemented functionalities and collected validation data demonstrate progress toward the proposed solution. However, long-term behavioral impact, sustained user retention, and commercial viability remain hypotheses that require further evaluation.

The value proposition therefore remains focused on making it easier for university students to transform available free time into relevant, manageable, and meaningful experiences.

# **Micro-optimization strategies**

## **Lucas Mejía**

## **Micro-optimization: Isolating the compass repaint on Quest Detail**

| | |
|---|---|
| **Screen** | Quest Detail (`QuestDetailView`) → "Sigue la flecha" compass |
| **File changed** | `lib/view/widgets/quest_compass.dart` (`_CompassArrow`) |
| **Technique** | Repaint isolation with a `RepaintBoundary` |
| **Profiling tool** | Flutter DevTools 2.60.0 — Performance view (profile mode) and Highlight Repaints (debug mode) |
| **Device** | Honor ALT-LX3, Android 14, Impeller renderer · Flutter 3.47.2 (stable), Dart 3.13.2 |
| **Headline result** | UI-thread time per frame **−55.6 %** (3.81 → 1.69 ms); paint phase **−85.9 %** (2.40 → 0.34 ms); RenderObjects repainted per compass update **168 → 6** |

---

### 1. Problem identification

The Quest Detail screen shows a compass that points from the user's position to the quest's coordinates. It appears for every GPS quest (11 of the 13 quests in the catalogue have coordinates) once the user has shared their location.

The arrow is driven by the `flutter_compass` plugin. When I read its Android source, I found that it samples the rotation sensors every 30 ms, throttles its output to one event every 32 ms, and **emits every update without a change threshold**. The stream therefore keeps producing headings even when the phone is lying still. On my test device this produced about **18 frames per second while I was doing nothing on the screen**.

Each event goes through a `StreamBuilder` that rotates the icon with `Transform.rotate`:

```dart
// lib/view/widgets/quest_compass.dart — BEFORE
return StreamBuilder<CompassEvent>(
  stream: events,
  builder: (context, snapshot) {
    final heading = snapshot.data?.heading;
    if (heading == null) return const Text('Calibrando brújula…');
    final angle = (bearing - heading) * pi / 180;
    return Row(
      children: [
        Transform.rotate(
          angle: angle,
          child: const Icon(Icons.navigation, size: 48, color: AppColors.primary),
        ),
        const SizedBox(width: 16),
        Expanded(child: Column(/* "Sigue la flecha" + distance */)),
      ],
    );
  },
);
```

The widget **rebuild** is already narrow: only the `StreamBuilder`'s row rebuilds, which is 4 widgets. The problem I found is the **repaint**. A new angle calls `markNeedsPaint()` on the `RenderTransform`, and Flutter propagates that request up the render tree until it reaches the nearest *repaint boundary*. In `QuestDetailView` that boundary is the viewport of the `SingleChildScrollView` that holds the whole screen. So, to rotate one 48 dp icon, Flutter re-recorded the paint commands of the **entire screen content** (title, description, address, stat cards, weather card, steps and buttons) on every compass event.

I confirmed this with three independent pieces of evidence before changing anything:

1. **Highlight Repaints (DevTools, debug mode).** Flutter draws a coloured border around every layer that repaints, and changes the colour each time it repaints. In two consecutive screenshots I took, the border around the whole screen content has changed colour, so the whole screen is repainting.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/before_repaints_1.jpeg" width="260"><br><sub>Before — frame <i>n</i></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/before_repaints_2.jpeg" width="260"><br><sub>Before — frame <i>n+1</i>: the border of the whole content changed colour</sub></td>
  </tr>
</table>

2. **Performance view (DevTools, profile mode).** The paint phase took **2.40 ms of the 3.81 ms** that the UI thread spent per frame (63 %), while the build phase took only 0.30 ms (8 %). Section 5 has the full numbers.

3. **Render-pipeline probe (widget test).** I mounted the real `QuestDetailView` and fed it 100 compass events. Per event, **4 widgets were rebuilt but 168 of the 221 RenderObjects on the screen were repainted**.

---

### 2. Optimization strategy

#### Technique: repaint isolation

A `RepaintBoundary` gives its subtree its own compositing layer. When something inside it asks to repaint, the request stops at the boundary: only that layer is re-recorded, and the parent layer, which holds the rest of the screen, is reused unchanged in the next frame.

I placed the boundary **directly above** `Transform.rotate`, because the rotating `RenderTransform` is the node that calls `markNeedsPaint()`.

<!-- 📊 DIAGRAM: GitHub renders Mermaid blocks. If your wiki doesn't, delete this block. -->
```mermaid
flowchart TB
  E["Compass event (~18 per second)"] --> SB["StreamBuilder rebuilds the arrow row"]
  SB --> T["RenderTransform.markNeedsPaint()"]
  T -->|Before| VP["Nearest repaint boundary: SingleChildScrollView viewport"]
  VP --> P1["Whole screen re-painted: 168 RenderObjects"]
  T -->|After| RB["New RepaintBoundary right above the arrow"]
  RB --> P2["Only the arrow re-painted: 6 RenderObjects"]
```

#### Why I chose it

- **It fixes a real, continuous cost.** The whole screen was repainted ~18 times per second, even while the user was only looking at it.
- **It targets the measured cost.** Paint was the dominant phase; rebuilding was already cheap.
- **It is minimal and safe.** One widget in one file, no new dependencies, no change in behaviour or appearance.
- **It is objectively measurable and reproducible.** DevTools reports paint time per frame, Highlight Repaints shows the repaint area, and the scenario (phone lying still on the same screen) can be repeated identically before and after.

---

### 3. Implementation

My whole change is wrapping the rotating arrow in a `RepaintBoundary`:

```dart
// lib/view/widgets/quest_compass.dart — AFTER
return Row(
  children: [
    // Micro-optimization: the compass sends a heading every ~32 ms, and
    // each new angle repaints up to the nearest repaint boundary. Without
    // this one that was the whole QuestDetailView scroll content; with
    // it, only the arrow's own layer is repainted.
    RepaintBoundary(
      child: Transform.rotate(
        angle: angle,
        child: const Icon(Icons.navigation, size: 48, color: AppColors.primary),
      ),
    ),
    const SizedBox(width: 16),
    Expanded(child: Column(/* "Sigue la flecha" + distance — unchanged */)),
  ],
);
```

<!-- 📷 OPTIONAL IMAGE: a screenshot of the GitHub diff of quest_compass.dart (after you commit) can go here. -->

**How I verified it:**

- `flutter analyze` reports no new issues.
- All 904 existing tests pass.
- The UI is visually identical.

---

### 4. Profiling methodology

#### Tools

- **Flutter DevTools, Performance view, profile mode** (`flutter run --profile`). I used it for the main timing measurement. Profile mode is AOT-compiled like release builds but keeps the timeline, so the numbers represent real performance. I did not use debug mode for timing.
- **Flutter DevTools, Highlight Repaints, debug mode** (`flutter run`, Flutter Inspector). I used it for the visual evidence of the repaint area.
- **Analysis of the DevTools export.**
  - The exported JSON contains the per-frame UI and raster times (`flutterFrames`) and the full Perfetto timeline (`traceBinary`).
  - I wrote a small Node.js script that decodes the timeline and matches every frame to the framework phases that ran inside it: `BUILD`, `LAYOUT`, `PAINT` and `COMPOSITING`.
  - The script then computes average, p50, p90 and p99 for each phase.
- **Render-pipeline probe** (complementary, deterministic).
  - I wrote a `flutter_test` widget test that mounts the real `QuestDetailView` with a GPS quest and a known user position.
  - It injects 100 headings through the plugin's real `EventChannel` (mocked) and counts work using Flutter's own debug hooks: `debugOnRebuildDirtyWidget` for rebuilds and `debugOnProfilePaint` for painted RenderObjects.
  - It counts work, not time, so it is independent of the device.

#### Scenario (identical before and after)

1. I used the same phone and the same build configuration. The only difference between the two runs is the change described above.
2. I signed in, enabled location ("Activar ubicación" in the *Cerca* tab), and opened **"Explore the Botanical Garden"**.
3. I scrolled until the compass ("Sigue la flecha") was visible.
4. I put the phone **flat and still on a table** and waited about 5 s.
5. In DevTools → Performance, with *Enhance Tracing* off, I pressed **Clear all**, recorded for **~20 s**, paused and pressed **Export**.
6. For the visual evidence, I repeated the scenario in debug mode with **Highlight Repaints** on and took two screenshots on the phone about 1 s apart.

#### Notes on the data

- The frame rate is set by the compass stream, not by the app: 17.7 fps before and 18.2 fps after, so both runs had the same workload.
- The timeline embedded in each export did not cover the first ~2 s of the recording, so I computed the phase statistics over the 321 (before) and 285 (after) frames that the trace covers. Frame-level UI and raster statistics use all recorded frames.

---

### 5. Before and after comparison

#### 5.1 Repaint area (Highlight Repaints, debug mode)

<table>
  <tr>
    <th></th><th>Frame <i>n</i></th><th>Frame <i>n+1</i></th>
  </tr>
  <tr>
    <th>Before</th>
    <td><img src="https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/before_repaints_1.jpeg" width="230"></td>
    <td><img src="https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/before_repaints_2.jpeg" width="230"></td>
  </tr>
  <tr>
    <th>After</th>
    <td><img src="https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/after_repaints_1.jpeg" width="230"></td>
    <td><img src="https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/after_repaints_2.jpeg" width="230"></td>
  </tr>
</table>

**Before:** the border around the **entire screen content** changes colour between frames, so everything repaints on every compass update.
**After:** the outer border keeps the same colour; only the **small box around the arrow** changes colour, so it is the only part repainted.

#### 5.2 Frame timeline (DevTools Performance view, profile mode)

![DevTools frame chart — before](https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/before_frames.png)
*Before: light-blue bars (UI thread) are clearly visible on every frame.*

![DevTools frame chart — after](https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-lucas/after_frames.png)
*After: same workload (~18 frames/s, driven by the compass), but the UI-thread bars are much shorter. The dark-blue raster bars are unchanged.*

#### 5.3 Frame times (from the DevTools exports)

<!-- 📊 TABLE: main quantitative result -->
| Metric (per frame, ms) | Before | After | Change |
|---|---:|---:|---:|
| Frames recorded / duration | 356 / 20.1 s | 346 / 19.0 s | — |
| Frame rate (set by the compass stream) | 17.7 fps | 18.2 fps | ≈ same workload |
| **UI thread — average** | **3.81** | **1.69** | **−55.6 %** |
| UI thread — p50 | 3.61 | 1.56 | −57.0 % |
| UI thread — p90 | 5.67 | 2.90 | −48.8 % |
| UI thread — p99 | 7.12 | 3.71 | −47.9 % |
| Raster thread — average | 6.42 | 6.49 | +1.1 % |
| Raster thread — p50 | 6.17 | 6.01 | −2.6 % |
| Raster thread — p90 | 7.68 | 7.60 | −1.1 % |
| Slow frames (> 16.7 ms) | 1 | 1 | — |

#### 5.4 Framework phases on the UI thread (from the timeline in the exports)

<!-- 📊 TABLE: shows WHERE the time was saved -->
| Phase (ms per frame) | Before avg | After avg | Change (avg) | Before p50 | After p50 | Before p90 | After p90 |
|---|---:|---:|---:|---:|---:|---:|---:|
| BUILD | 0.304 | 0.265 | −12.8 % | 0.285 | 0.241 | 0.386 | 0.340 |
| LAYOUT | 0.030 | 0.063 | (noise) | 0.006 | 0.006 | 0.008 | 0.009 |
| **PAINT** | **2.396** | **0.338** | **−85.9 %** | **2.373** | **0.257** | **3.608** | **0.481** |
| COMPOSITING | 0.519 | 0.527 | +1.5 % | 0.424 | 0.390 | 0.777 | 0.851 |

#### 5.5 Render-pipeline probe (100 compass events, deterministic)

<!-- 📊 TABLE -->
| Per compass event | Before | After | Change |
|---|---:|---:|---:|
| Widgets rebuilt | 4.0 | 4.0 | unchanged |
| **RenderObjects repainted** | **168.0** | **6.0** | **−96.4 %** |
| RenderObjects in the screen | 221 | 222 | +1 (the new `RenderRepaintBoundary`) |

<!-- 📄 LOGS: raw outputs, collapsed so the page stays readable. -->
<details>
<summary>Profiling logs — DevTools export analysis (before)</summary>

```text
File: before_profile.json
App: profileBuild=true  flutter=3.47.2  DevTools=2.60.0
Frames: 356 over 20.11 s  => 17.7 frames/s
UI thread per frame      : n= 356  avg=3.806  p50=3.613  p90=5.669  p99=7.119  max=7.505 ms
Raster thread per frame  : n= 356  avg=6.415  p50=6.172  p90=7.681  p99=9.138  max=21.614 ms
Frames over 16.7 ms (UI or raster): 1
Frames matched to a PAINT slice in the trace: 321 / 356
Phase BUILD                     : n= 321  avg=0.304  p50=0.285  p90=0.386  p99=0.981  max=1.440 ms
Phase LAYOUT                    : n= 321  avg=0.030  p50=0.006  p90=0.008  p99=1.231  max=1.473 ms
Phase UPDATING COMPOSITING BITS : n= 321  avg=0.058  p50=0.006  p90=0.007  p99=1.297  max=1.529 ms
Phase PAINT                     : n= 321  avg=2.396  p50=2.373  p90=3.608  p99=4.699  max=5.482 ms
Phase COMPOSITING               : n= 321  avg=0.519  p50=0.424  p90=0.777  p99=1.983  max=2.340 ms
Phase FINALIZE TREE             : n= 321  avg=0.015  p50=0.013  p90=0.019  p99=0.079  max=0.124 ms
```
</details>

<details>
<summary>Profiling logs — DevTools export analysis (after)</summary>

```text
File: after_profile.json
App: profileBuild=true  flutter=3.47.2  DevTools=2.60.0
Frames: 346 over 18.97 s  => 18.2 frames/s
UI thread per frame      : n= 346  avg=1.691  p50=1.555  p90=2.902  p99=3.712  max=4.704 ms
Raster thread per frame  : n= 346  avg=6.485  p50=6.013  p90=7.596  p99=10.653  max=78.210 ms
Frames over 16.7 ms (UI or raster): 1
Frames matched to a PAINT slice in the trace: 285 / 346
Phase BUILD                     : n= 285  avg=0.265  p50=0.241  p90=0.340  p99=0.584  max=1.439 ms
Phase LAYOUT                    : n= 285  avg=0.063  p50=0.006  p90=0.009  p99=1.265  max=1.820 ms
Phase UPDATING COMPOSITING BITS : n= 285  avg=0.050  p50=0.005  p90=0.007  p99=1.279  max=1.353 ms
Phase PAINT                     : n= 285  avg=0.338  p50=0.257  p90=0.481  p99=1.706  max=2.424 ms
Phase COMPOSITING               : n= 285  avg=0.527  p50=0.390  p90=0.851  p99=1.982  max=2.658 ms
Phase FINALIZE TREE             : n= 285  avg=0.014  p50=0.010  p90=0.020  p99=0.079  max=0.102 ms
```
</details>

<details>
<summary>Profiling logs — render-pipeline probe (before / after)</summary>

```text
=== BEFORE: QuestDetailView + compass probe (100 events, 1 frame each) ===
RenderObjects in the tree:            221
Widget rebuilds   total / per event:  400 / 4.0
RenderObject paints total / per event: 16800 / 168.0
Top painted RenderObject types per event:
    RenderConstrainedBox: 44.0   RenderParagraph: 31.0   RenderFlex: 19.0
    RenderSemanticsAnnotations: 16.0   RenderPadding: 13.0   RenderPositionedBox: 12.0
    RenderExcludeSemantics: 9.0   RenderDecoratedBox: 8.0   (…)

=== AFTER: QuestDetailView + compass probe (100 events, 1 frame each) ===
RenderObjects in the tree:            222
Widget rebuilds   total / per event:  400 / 4.0
RenderObject paints total / per event: 600 / 6.0
Top painted RenderObject types per event:
    RenderTransform: 1.0   RenderSemanticsAnnotations: 1.0   RenderExcludeSemantics: 1.0
    RenderConstrainedBox: 1.0   RenderPositionedBox: 1.0   RenderParagraph: 1.0
```
</details>

<details>
<summary>Code supporting the measurement — how my probe counts work</summary>

```dart
// Flutter's own debug hooks: called for every widget rebuilt and every
// RenderObject painted, so the counts come from the framework itself.
debugOnRebuildDirtyWidget = (element, _) => builds++;
debugOnProfilePaint = (renderObject) => paints++;

for (var i = 1; i <= 100; i++) {
  final heading = (10 + i * 0.7) % 360; // a phone lying still: small drift
  compassSink.success(<double>[heading, heading, 15]); // real plugin channel, mocked
  await tester.pump(const Duration(milliseconds: 32)); // one frame per event
}
```
</details>

**Raw evidence:**

- [`before_profile.zip`](https://github.com/Moviles-SEC-2-G25/Wiki/blob/main/assets/micro-optimizations-lucas/before_profile.zip) and [`after_profile.zip`](https://github.com/Moviles-SEC-2-G25/Wiki/blob/main/assets/micro-optimizations-lucas/after_profile.zip): my DevTools exports, zipped. Unzip them and open them in DevTools → Performance → Import.
- [`analyze_devtools.js`](https://github.com/Moviles-SEC-2-G25/Wiki/blob/main/assets/micro-optimizations-lucas/analyze_devtools.js): the export analysis script (`node analyze_devtools.js <export.json>`).
- [`compass_probe_test.dart`](https://github.com/Moviles-SEC-2-G25/Wiki/blob/main/assets/micro-optimizations-lucas/compass_probe_test.dart): the probe (`flutter test <path>` from the app's root).

---

### 6. Results and analysis

- **The optimization did what I designed it to do.**
  - The paint phase dropped from **2.40 ms to 0.34 ms per frame (−85.9 %)**.
  - The number of RenderObjects repainted per compass update dropped from **168 to 6 (−96.4 %)**.
  - Highlight Repaints shows the repaint area shrinking from the whole screen to the arrow.
- **The saving is attributable to my change.**
  - Total UI-thread time per frame fell by **2.12 ms** on average (3.81 → 1.69 ms, −55.6 %), and **2.06 ms of it, about 97 %, came from the paint phase alone**, the phase the change targets.
  - Build, layout and compositing stayed essentially the same. The small differences are within run-to-run noise: layout's average moves because of a few occasional relayout frames, while its median is identical.
  - The improvement holds at every percentile: p50 −57 %, p90 −49 %, p99 −48 %. It is a consistent shift, not the effect of a few outliers.
- **Practical meaning.**
  - While the compass is on screen, the UI thread was busy about **67 ms of every second** before (356 frames × 3.81 ms over 20.1 s) and about **31 ms** after (346 × 1.69 ms over 19.0 s).
  - That frees roughly **36 ms per second (−54 %)** of main-isolate time for gestures, scrolling, animations and other app work, and means less CPU work for the same visual result.
- **Raster time did not change** (average +1.1 %, median −2.6 %). I expected this: with Impeller, the GPU thread draws the full layer tree every frame, and there is no raster cache for the unchanged part of the screen to take advantage of. The optimization reduces CPU work on the UI thread, not GPU work.
- **Slow frames.** Each run had exactly one frame over 16.7 ms (21.6 ms before, 78.2 ms after, both in raster). Both happened in the first ~2 s after I pressed *Clear all* and fall outside the timeline included in the exports, so I cannot attribute their cause. I report them for transparency but don't use them in my conclusions; I rely on averages and percentiles instead of max values.

---

### 7. Conclusion

A single `RepaintBoundary` in the right place halved the UI-thread cost of every frame on the Quest Detail screen while the compass is visible (−55.6 % on average), by cutting the paint phase by 86 %. The change is one widget in one file, with no new dependencies and no change in behaviour, and its effect is visible (Highlight Repaints), measurable (DevTools Performance timeline) and reproducible (deterministic probe).

**Limitations:**

- **Efficiency, not visible smoothness.** Frames were already well within the 16.7 ms budget before the change (UI p99 of 7.1 ms), so the user does not see a difference. The value is lower CPU usage and more headroom on the UI thread. I did not measure energy use directly.
- **Scope.** It only applies while the compass is on screen: GPS quests, with location shared.
- **Raster cost is unchanged** under Impeller, and **the number of frames is unchanged** (~18 fps, set by the sensor stream). A complementary next step would be to ignore heading changes smaller than ~1°, which would remove most frames when the phone is still. I left it out because it changes the arrow's behaviour.
- **One extra compositing layer.** `RepaintBoundary` is not free: it pays off here because the arrow changes ~18 times per second while the rest of the screen stays static. Placing boundaries everywhere would add layers without benefit.
- **One device.** Absolute numbers depend on my test device (Honor ALT-LX3, Android 14). The relative change in paint work, measured by the probe, is device-independent.

---

## **Julián Contreras**

## **Micro-optimization: Rebuilding only the step counter on each pedometer step**

| | |
|---|---|
| **Screen** | Mission tab (`MissionTabView`) → "Pasos caminados" card, while every tab stays mounted in `HomeShell`'s `IndexedStack` |
| **Files changed** | `lib/viewmodel/quests/quest_view_model.dart`, `lib/view/quests/mission_tab_view.dart` (`_WalkedStepsCard`) |
| **Technique** | Rebuild scoping with a `ValueNotifier` + `ValueListenableBuilder` |
| **Profiling tools** | Deterministic rebuild probe (`flutter_test` with Flutter's debug hooks `debugOnRebuildDirtyWidget` and `debugOnProfilePaint`) and Flutter DevTools 2.60.0 — Performance view (profile mode) |
| **Device** | Samsung Galaxy A54, Android 14 · Flutter 3.47.6, Dart 3.13.5 (probe: `flutter_test` on Windows 11) |
| **Headline result** | Widgets rebuilt per step **1459 → 2 (−99.9 %)**; rebuilds of the screens watching the ViewModel per step **1453 → 0**; UI-thread build phase per frame **2.7 → 1.2 ms** |

### 1. Problem identification

The Mission tab shows the steps walked during the active quest. The number comes from the phone's step counter (`StepCounterService`, `pedometer` plugin) and changes on every step while walking.

Each step ran `QuestViewModel._onStepCounterChange()`, which ended with `notifyListeners()`:

```dart
// lib/viewmodel/quests/quest_view_model.dart — BEFORE
void _onStepCounterChange() {
  // ... persist the session every N steps ...
  notifyListeners(); // on EVERY step
}

// lib/view/quests/mission_tab_view.dart — BEFORE (_WalkedStepsCard)
// The card read questViewModel.missionSteps inside a screen that watches the whole ViewModel.
```

`notifyListeners()` marks as dirty **every** widget that calls `context.watch<QuestViewModel>()`. In the main tabs that is Explore, Nearby, Mission and Profile. `HomeShell` keeps all five tabs mounted in an `IndexedStack`, so the hidden tabs are rebuilt too: they are not painted, but their `build()` runs. To change **one number** in one card, the app rebuilt several whole screens on every step.

I confirmed this before changing anything:

1. **Rebuild probe (widget test).** I mounted the real tabs as in `HomeShell` and sent 100 step events. **1459 widgets were rebuilt per step**: `ExploreView` (776), `ProfileView` (385), `NearbyView` (167), `MissionTabView` outside the card (125), the step card (5) and 1 outside the screens. Only the Mission tab was visible.
2. **Notification count (unit test).** In 50 steps, the ViewModel called `notifyListeners()` **50 times**, and a widget watching it rebuilt **50 times**.
3. **Frame timeline (DevTools, profile mode, real device).** While walking with the Mission tab open, the build phase took **2.7 ms of the 4.6 ms** that the UI thread spent per frame.

At a typical walking cadence of about 100 steps per minute, that is roughly **146 000 widget rebuilds per minute of walking** (1459 × 100), only to update one number on screen.

### 2. Optimization strategy

#### Technique: rebuild scoping

- The walked steps are published through their own `ValueNotifier<int?>` (`missionStepsListenable`).
- Only the step text listens to it, through a `ValueListenableBuilder`.
- `notifyListeners()` is still called, but only when the **state** of the step counter changes: counting starts or stops, permission denied, no sensor, session started or ended. A new step no longer notifies the ViewModel.

```mermaid
flowchart TD
    A[Pedometer step, about 100 per minute] --> B[QuestViewModel._onStepCounterChange]
    B -- Before --> C[notifyListeners]
    C --> D[Every context.watch QuestViewModel rebuilds: Explore, Nearby, Mission, Profile, also hidden tabs]
    D --> G[1459 widgets rebuilt per step]
    B -- After --> E[missionSteps.value = steps]
    E --> F[Only the ValueListenableBuilder in the step card rebuilds]
    F --> H[2 widgets rebuilt per step]
```

#### Why I chose it

- **It fixes a real, continuous cost.** Several screens were rebuilt on every step during the whole walk, while the GPS is also active for the check-in.
- **It targets the measured cost.** The waste was in the **build** phase, including tabs that are never painted. Lucas's optimization targets the **paint** phase with a `RepaintBoundary`; mine targets which widgets run `build()` again. They are different stages of the rendering pipeline.
- **It is minimal and safe.** One notifier, one builder, and `notifyListeners()` limited to state changes. No new dependency, and no change in behaviour or appearance.
- **It is objectively measurable and reproducible.** Rebuild counts are exact and don't depend on the device.

#### Alternatives considered

| Alternative | Why I didn't use it |
|---|---|
| `context.select` / `Selector` in every screen | It would mean touching every screen that watches the ViewModel, and any new screen could reintroduce the problem. The notifier fixes it at the source. |
| A separate `ChangeNotifier` provider for the steps | Same effect, but more wiring (a new provider in `app.dart`) for a single integer. |
| Notify only every N steps (throttling) | Fewer rebuilds, but the card would lag behind the real count. That changes behaviour. |
| `RepaintBoundary` around the card | It limits painting, not building. The probe showed paint was not the problem (115 RenderObjects before and after). |

### 3. Implementation

```dart
// lib/viewmodel/quests/quest_view_model.dart — AFTER
// Micro-optimization: the walked steps change many times a minute; publishing
// them through their own notifier rebuilds the step card alone instead of every
// widget watching the ViewModel.
final ValueNotifier<int?> _missionSteps = ValueNotifier(null);
ValueListenable<int?> get missionStepsListenable => _missionSteps;
// _onStepCounterChange(): updates _missionSteps.value; notifyListeners() only on a status change.

// lib/view/quests/mission_tab_view.dart — AFTER (_WalkedStepsCard)
ValueListenableBuilder<int?>(
  valueListenable: questViewModel.missionStepsListenable,
  builder: (context, steps, _) => Text(/* "N pasos caminados" */),
)
```

The session is still persisted every 25 steps (`saveActiveStepSession`), the `missionSteps` getter is kept, and the notifier is disposed with the ViewModel.

**How I verified it:**

- `flutter analyze` reports no new issues.
- **All 1098 tests pass** (1 pre-existing skip). That includes `test/viewmodel/step_rebuilds_test.dart`: with 50 steps, a widget watching the ViewModel is rebuilt **0** times, the ViewModel sends **0** notifications, and the card shows "50 pasos caminados". A status change (sensor unavailable) still sends 1 notification and 1 rebuild.
- **Mutation check.** I broke the change on purpose 4 times: notify on every step again, stop updating the notifier, skip disposing it, and ignore status changes. The tests failed all 4 times, so they guard against a regression.
- **No visible change.** The UI is the same: same texts and styles.

### 4. Profiling methodology

#### Tools

- **Rebuild probe** (`test/perf/step_rebuild_probe_test.dart`), deterministic:
  - **Setup.** It mounts the real tabs (`ExploreView`, `NearbyView`, `SocialView`, `MissionTabView`, `ProfileView`) in an `IndexedStack` as in `HomeShell`, with the Mission tab visible and an active quest.
  - **Input.** It feeds 100 step events through a fake `StepCounterService`, one frame per step.
  - **Counting.** `debugOnRebuildDirtyWidget` counts every rebuilt widget and groups it by its nearest screen ancestor. `debugOnProfilePaint` counts every painted RenderObject.
  - **Before vs after.** The same test file ran on the commit before the change (`ccd60c0`) and on the commit with it (`9e2eb3e`), through a temporary git worktree.
- **Flutter DevTools, Performance view, profile mode** (`flutter run --profile`) on a real device, with "Track widget builds" enabled, for frame times and the BUILD phase.

#### Scenario on the device (identical before and after)

1. Same phone and same build configuration; the only difference is the change described above.
2. I signed in, started a quest and opened the **Misión** tab.
3. In DevTools → Performance, I pressed **Clear all**, recorded **about 20 s while walking**, paused and pressed **Export**.

#### Notes on the data

- The probe counts work, not time, so the counts are exact and repeat on any machine.
- Both probe versions receive exactly the same 100 steps.
- Between each step and its frame, the probe lets the step event arrive first (`tester.idle()`). This gives one frame per step, as on a phone; without it, the test's fake clock would merge two steps into one frame.
- On the device the number of steps varies a little between runs, because they come from real walking. I compare per-frame times, not totals.

#### How to reproduce it

```sh
# After the change
flutter test test/perf/step_rebuild_probe_test.dart
# Before the change (temporary worktree)
git worktree add ../probe-before ccd60c0
cp test/perf/step_rebuild_probe_test.dart ../probe-before/test/perf/
cd ../probe-before && flutter test test/perf/step_rebuild_probe_test.dart
```

### 5. Before and after comparison

#### 5.1 Rebuild probe (100 step events, deterministic)

| Metric | Before | After | Change |
|---|---|---|---|
| Widgets rebuilt per step (average) | 1459 | 2 | −99.9 % |
| Widgets rebuilt in 100 steps | 145 900 | 200 | −99.9 % |
| `ExploreView` rebuilt per step | 776 | 0 | −100 % |
| `ProfileView` rebuilt per step | 385 | 0 | −100 % |
| `NearbyView` rebuilt per step | 167 | 0 | −100 % |
| `MissionTabView` (outside the card) rebuilt per step | 125 | 0 | −100 % |
| Outside the screens | 1 | 0 | −100 % |
| Step card widgets rebuilt per step | 5 | 2 | −60 % |
| RenderObjects repainted per step | 115 | 115 | 0 % |

#### 5.2 Notifications (unit test, 50 steps)

| Metric | Before | After |
|---|---|---|
| `notifyListeners()` calls | 50 | 0 |
| Rebuilds of a widget watching the ViewModel | 50 | 0 |
| Card shows the latest count | yes | yes |

#### 5.3 Frame timeline (DevTools Performance view, profile mode, real device)

<img width="1568" height="599" alt="image" src="https://github.com/user-attachments/assets/be46fd9b-0ad3-40c1-aed4-20436d9b3028" />

*Before: every step shows up as a tall UI-thread bar (about 12–16 ms, close to the 16 ms budget line) roughly every 0.6 s, mostly BUILD; the frames in between stay low.*

<img width="1568" height="599" alt="image" src="https://github.com/user-attachments/assets/441bca4f-eace-470d-9334-2559887f6b11" />

*After: the bars are low and even (about 3–6 ms); the frames with a step no longer stand out from the rest.*

#### 5.3 Frame times and build phase (from the DevTools exports)

| Metric (per frame, ms) | Before | After | Change |
|---|---|---|---|
| Frames recorded / duration | 398 frames / 20.4 s | 391 frames / 20.1 s | — |
| UI thread — average | 4.6 | 3.1 | −32.6 % |
| UI thread — p50 / p90 / p99 | 2.9 / 6.8 / 15.7 | 2.8 / 4.9 / 6.2 | −3 % / −28 % / −61 % |
| BUILD phase — average | 2.7 | 1.2 | −55.6 % |
| PAINT phase — average | 0.9 | 0.9 | 0 ms (0 %) |
| Raster thread — average | 3.8 | 3.7 | −0.1 ms (−3 %) |

### 6. Results and analysis

- **The optimization did what I designed it to do.** The screens that watch the ViewModel are no longer rebuilt by walking: 1453 widgets → 0 per step. Only the `ValueListenableBuilder` and its `Text` are rebuilt.
- **The saving is in the build phase**, the phase the change targets. Painting stayed at 115 RenderObjects per step. That was expected: the `IndexedStack` never paints the hidden tabs, so the extra rebuilds never reached the paint phase. On the device, the BUILD phase went from 2.7 to 1.2 ms per frame.
- **Nothing visible changed, and nothing became stale.** State changes that matter to other screens (the counter stops, the permission is denied, the session ends) still notify, as the tests check.
- **Practical meaning.** At about 100 steps per minute, walking went from roughly **146 000** widget rebuilds per minute to **200**. That leaves the main isolate free for the GPS check-in, BQ11 sampling, scrolling and animations.

### 7. Conclusion

A frequent but local change, the step count, was driving app-wide rebuilds through a shared ViewModel, made worse by an `IndexedStack` that keeps every tab mounted. Moving that value to its own `ValueNotifier` reduced the widgets rebuilt per step from 1459 to 2 (−99.9 %), with no new dependency and no change in behaviour. The effect is exact and reproducible (the same probe gives the same counts on both commits), measurable on a real device (DevTools timeline), and guarded by tests that fail if the old behaviour comes back.

**Limitations:**

- **Efficiency, not visible smoothness.** The value is less CPU work on the UI thread. I did not measure energy use.
- **Scope.** It only applies while a quest with the pedometer is active and the user is walking.
- **Steps are infrequent compared with the compass** (about 2 per second against about 18). The saving per second is smaller than the per-event numbers suggest, but each event used to involve whole screens.
- **Paint unchanged.** The 115 RenderObjects repainted per step come from the visible Mission tab. A `RepaintBoundary` around the step card could reduce them, but that is a separate change.
- **One more listenable to keep in sync and to dispose.** The tests cover both.
- **One device.** Absolute times depend on my phone; the probe's rebuild counts don't.

## **Alejandro Pardo**

## **Micro-optimization: Lazily building the "All Quests" list in Explore**

| | |
|---|---|
| **Screen** | Explorar (`ExploreView`) → "All Quests" |
| **File changed** | `lib/view/quests/explore_view.dart` (new test: `test/view/explore_lazy_list_test.dart`) |
| **Technique** | Lazy list building (virtualization): `CustomScrollView` + `SliverList.builder`, and `filteredCatalog` read once per build |
| **Baseline switch** | `--dart-define=EXPLORE_EAGER_LIST=true` keeps the old structure, so before and after are measured on the same build |
| **Profiling tools** | `flutter test` widget benchmark (390×844 phone-sized screen, median of 20 rebuilds after 5 warm-ups) |
| **Device** | Samsung Galaxy S21 FE (SM-G990E), Android [MEDIR: versión] · Flutter [MEDIR: `flutter --version`] |
| **Headline result** | Rows built per Explore rebuild **200 → 2–7** with 200 missions; rebuild pump **291.5 → 26.3 ms** (top of the screen) and **241.4 → 14.4 ms** (inside the list) |

---

### 1. Problem identification

Explorar is the main screen of the app and the one that rebuilds the most. `ExploreView` watches the whole `QuestViewModel`, so it rebuilds on every notification: a filter chip, a recommendations load, a context change (rain / night), a connectivity change or a pull-to-refresh.

When I read how the screen was built, I found two problems in the "All Quests" section:

```dart
// lib/view/quests/explore_view.dart — BEFORE
ListView(
  children: [
    _Header(...),
    _TimeAndScopeFilters(...),
    // ... banners, recommendations, "Descubre más"
    _AllMissionsSection(...),   // the last child of the ListView
  ],
);

// Inside _AllMissionsSection:
Column(
  children: [
    /* category chips, "All Quests" title */
    if (questViewModel.completionLabelsFromCache && questViewModel.filteredCatalog.isNotEmpty) ...,
    if (questViewModel.filteredCatalog.isEmpty) ...,
    ...questViewModel.filteredCatalog.map((quest) => _QuestRow(quest: quest, ...)),
  ],
);
```

1. **Every mission was built and laid out on every rebuild.** All the missions were inside **one `Column`**, which is a single child of the `ListView`. A `ListView` can only skip whole children that are off screen, and this child contained the entire list, so Flutter built and measured **every** `_QuestRow` (a `Card` with a `ListTile`, texts and badges) on each rebuild, including the ones far below the screen. On a phone only about 5 rows fit, and the cost grew with the catalogue: 200 missions meant 200 rows built per rebuild.
2. **`filteredCatalog` was computed 3 times per build.** It is a getter that filters the catalogue by time, scope and category, and moves "anywhere" quests first when it is raining or at night. The same build read it three times, and each read redid all that work.

I confirmed the first problem before changing anything. I added a counter of `_QuestRow` builds per Explore rebuild, and with a 200-mission catalogue every rebuild built **all 200 rows** (451 ms and 257 ms per rebuild pump in the first two runs).

### 2. Optimization strategy

#### Technique: lazy list building (virtualization)

Build only what can be seen:
- The screen body becomes a `CustomScrollView`.
- The sections above the list (header, filters, banners, recommendations, "Descubre más" and the "All Quests" header) go in a `SliverList`, **keeping their keys**. That way the "continuar" banner or the rain/night banner appearing doesn't recreate their `State`.
- The missions go in a **`SliverList.builder`**, which builds only the rows inside the viewport plus the cache extent, and builds the rest only when the user scrolls to them.
- `filteredCatalog` is read **once per build**, in a local variable passed to whoever needs it. Nothing is cached between builds.
- The rows don't have a fixed height (sponsored quests have an extra line and titles can wrap), so I did not force `itemExtent` or `prototypeItem`.

#### Why I chose it

- **Real value:** Explorar is the screen users open most, and it rebuilds often. With this change, the work of a rebuild depends on the **screen size**, not on how many missions the catalogue has.
- **Simple and contained:** the change stays in one file, and the app's behaviour is the same.
- **Easy to measure:** the rows built per rebuild can be counted exactly, and the eager structure stays one `--dart-define` away, so before and after are measured on the same build.
- **Different from the rest of the team:** Lucas's `RepaintBoundary` limits what is **repainted**. Julián's `missionStepsListenable` limits **who is notified**, and his `CompletionLikelihoodMemo` **caches results between builds**. This one limits **how many widgets are built and laid out** when Explore does rebuild.

### 3. Implementation

```dart
// lib/view/quests/explore_view.dart — AFTER
// Micro-optimization (Alejandro, Sprint 4): only the visible mission rows are built.
final missions = questViewModel.filteredCatalog; // read once per build

CustomScrollView(
  slivers: [
    SliverPadding(
      padding: ...,
      sliver: SliverList.list(
        children: [
          ...keyedSections,         // header, filters, banners, recommendations (same keys as before)
          _AllMissionsHeader(...),  // chips + "All Quests" title, without the rows
        ],
      ),
    ),
    SliverPadding(
      padding: ...,
      sliver: SliverList.builder(
        itemCount: missions.length,
        itemBuilder: (context, i) => missionRow(context, missions[i]), // built on demand
      ),
    ),
  ],
);
```

- `_AllMissionsSection` was renamed `_AllMissionsHeader` and no longer contains the rows.
- The error, empty and "sin conexión y sin misiones guardadas" states are unchanged.
- **Instrumentation** (debug and profile only, behind `if (!kReleaseMode)`): `ExploreBuildStats` counts `_QuestRow` builds per Explore rebuild and prints `MicroOpt Explore: rebuild #n → quest rows built: X`.
- **Baseline:** `--dart-define=EXPLORE_EAGER_LIST=true` puts all the rows back in one box, as before.

Points checked:
- **"Agitar para una misión sorpresa"** doesn't depend on the widgets: it uses `shakeCandidates` from the ViewModel, which still returns all 200 missions even though only a few rows exist.
- **The keys still work:** the "continuar" banner test fails if the `recommended` key is removed and passes with it.
- **No existing test looked for missions off screen,** so none had to change; the new tests use `scrollUntilVisible`.

### 4. Profiling methodology

#### Tools

Widget benchmark in `test/view/explore_lazy_list_test.dart`. Phone-sized screen (390×844), with a synthetic catalogue of **200 missions** and the seed catalogue (**10 missions**). Five warm-up rebuilds, then **20 identical rebuilds**; I took the median of the rows built and of the `tester.pump()` time, at the top of the screen and 1,500 px into the list. The baseline is the same code with `EXPLORE_EAGER_LIST=true`, which keeps the old structure.

#### Notes on the data

- Times come from **debug/JIT mode** on a PC, so they are valid for **comparing** before and after, not as absolute phone values. On a busy machine, eager gave 291–523 ms and lazy 26–55 ms; the direction never changed.
- Row counts are exact and don't depend on the machine.
- With the test font, the list starts near the bottom edge, so "top of the screen" builds only 2 rows; inside the list, 6–7.
- The same comparison can be repeated on a phone with `flutter run --profile --dart-define=EXPLORE_EAGER_LIST=true` vs `flutter run --profile` (scroll until the category chips are at the top, tap "Todo" 10 times, compare UI frame, Build and Layout in DevTools → Performance).

### 5. Before and after comparison

#### 5.1 Rows built and rebuild time (widget benchmark, 390×844)

| Catalogue | Position | Rows per rebuild (before → after) | Pump per rebuild (before → after) |
|---|---|---:|---:|
| 200 synthetic | Top of the screen | **200 → 2** | **291.5 → 26.3 ms** |
| 200 synthetic | Inside the list (1,500 px scroll) | **200 → 7** | **241.4 → 14.4 ms** |
| Seed (10) | Top of the screen | 10 → 2 | 34.3 → 24.6 ms |
| Seed (10) | Inside the list | 10 → 6 | 18.5 → 14.0 ms |

The regression test now fails if more than 15 rows are built at the top or more than 20 inside the list.

### 6. Results and analysis

- **The cost of a rebuild no longer grows with the catalogue.** The rows built per rebuild now depend on the screen size (visible rows plus the cache extent), not on the number of missions. With 200 missions they went from 200 to 2–7, and the rebuild pump fell by about **an order of magnitude** (291.5 → 26.3 ms and 241.4 → 14.4 ms).
- **With today's small catalogue the gain is small** (10 rows: 34.3 → 24.6 ms and 18.5 → 14.0 ms), because 10 rows are cheap to build. The optimization matters as the catalogue grows, and it costs nothing in the meantime.
- **On the phone:** [MEDIR: 1–2 frases con tus números: cuánto bajaron el tiempo de frame, Build y Layout, y si se nota en la fluidez al tocar los chips.]
- **Behaviour is unchanged.** Tests cover filters, categories, the rain/night banner, saved recommendations, the empty, offline and error states, pull-to-refresh, scrolling to the last mission and opening its detail, and that the sections above keep their `State` when the "continuar" banner appears.

### 7. Conclusion

Explore no longer builds and lays out every mission on each rebuild. Making the "All Quests" list lazy with `SliverList.builder`, and reading `filteredCatalog` once per build, bounds the cost of each rebuild by the screen instead of the catalogue. Behaviour doesn't change, there is no caching between builds, and the old structure stays one `--dart-define` away, so it can be measured again at any time. It complements the team's other micro-optimizations: less repainting (Lucas), fewer notifications (Julián), and now less building and layout per rebuild.

## **Sebastián Maldonado**

## **Micro-optimization: Eliminating redundant device and sensor monitor initialization**

| | |
|---|---|
| **Component** | MainActivity — connectivity, battery, and ambient light monitoring |
| **File changed** | `app/src/main/java/com/sidequests/app/MainActivity.kt` |
| **Technique** | Elimination of redundant object initialization and coroutine collectors |
| **Profiling tool** | Perfetto v54.0 — Android system tracing through ADB and Perfetto SQL analysis |
| **Device** | Pixel 7 emulator, Android API 37 |
| **Build configuration** | Debug builds with identical temporary tracing instrumentation |
| **Before commit** | `7339af4` |
| **After commit** | `880d219` |
| **Headline result** | Monitor initializations: **4 → 2 (−50%)**; collector starts: **6 → 3 (−50%)** |
| **Observed CPU time reduction** | **18.67%** in the pilot comparison and **3.17%** in the subsequent comparison |

---

### 1. Problem identification

During the review of the Kotlin application, I identified a duplicated initialization block in `MainActivity.kt`.

The application uses two monitors:

- `DeviceStatusMonitor`, responsible for monitoring device connectivity and battery status.
- `AmbientLightMonitor`, responsible for monitoring ambient light conditions and supporting automatic theme behavior.

The original implementation initialized both monitors twice. It also created two equivalent lifecycle-aware coroutine collection blocks.

Each block contained three collectors:

1. Device status updates.
2. Ambient light intensity updates.
3. Dark environment updates.

Consequently, the application created four monitor instances and scheduled six collector starts instead of the two monitor instances and three collector starts required for its intended behavior.

The duplicated block also reassigned the monitor properties. Therefore, the first initialized instances were replaced by the second pair before the Activity finished its initialization.

The duplicated collection logic remained unnecessary and could cause redundant processing of device and environmental information.

#### Original execution structure

```mermaid
flowchart TB
    A["MainActivity.onCreate()"] --> B["First initialization block"]
    A --> C["Duplicated initialization block"]

    B --> D["DeviceStatusMonitor"]
    B --> E["AmbientLightMonitor"]

    C --> F["DeviceStatusMonitor"]
    C --> G["AmbientLightMonitor"]

    B --> H["Status, Lux and Dark collectors"]
    C --> I["Status, Lux and Dark collectors"]

    D --> J["4 monitor initializations"]
    E --> J
    F --> J
    G --> J

    H --> K["6 collector starts"]
    I --> K
```

---

### 2. Optimization strategy

#### Technique: Elimination of redundant initialization

The selected optimization consists of removing the duplicated initialization and collection block while retaining a single implementation of each required monitor and collector.

The optimized Activity initializes one `DeviceStatusMonitor` and one `AmbientLightMonitor`.

It also maintains a single lifecycle-aware coroutine block that collects the three required information streams.

#### Why I selected this strategy

- It directly eliminates unnecessary object creation.
- It removes redundant coroutine collection logic.
- It preserves the existing monitoring architecture.
- It does not require additional libraries or external dependencies.
- It does not introduce new functionality or change the intended user interface.
- Its effect can be evaluated through execution counts and CPU scheduling measurements.

The optimization specifically targets redundant initialization and collection work instead of attempting to optimize unrelated parts of the application.

#### Optimized execution structure

```mermaid
flowchart TB
    A["MainActivity.onCreate()"] --> B["Single initialization block"]

    B --> C["DeviceStatusMonitor"]
    B --> D["AmbientLightMonitor"]

    B --> E["Lifecycle-aware coroutine scope"]

    E --> F["Status collector"]
    E --> G["Lux collector"]
    E --> H["Dark collector"]

    C --> I["AppViewModel"]
    D --> I
    F --> I
    G --> I
    H --> I
```

---

### 3. Implementation

The optimization was implemented directly in `MainActivity.kt`.

#### Before

The following fragment shows the duplicated initialization and collection blocks in commit `7339af4`.

```kotlin
deviceStatusMonitor = DeviceStatusMonitor(applicationContext)
ambientLightMonitor = AmbientLightMonitor(applicationContext)
appViewModel.setLightSensorAvailable(ambientLightMonitor.isAvailable)

// Forward connectivity/battery and ambient light changes only while the screen is visible.
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { deviceStatusMonitor.status.collect { appViewModel.onDeviceStatusChanged(it) } }
        launch { ambientLightMonitor.lux.collect { lux -> if (lux != null) appViewModel.onAmbientLux(lux) } }
        launch {
            ambientLightMonitor.isDark.collect { isDark ->
                if (isDark != null) appViewModel.onAmbientLightChanged(isDark)
            }
        }
    }
}

deviceStatusMonitor = DeviceStatusMonitor(applicationContext)
ambientLightMonitor = AmbientLightMonitor(applicationContext)
appViewModel.setLightSensorAvailable(ambientLightMonitor.isAvailable)

// Forward connectivity/battery and ambient light changes only while the screen is visible.
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { deviceStatusMonitor.status.collect { appViewModel.onDeviceStatusChanged(it) } }
        launch { ambientLightMonitor.lux.collect { lux -> if (lux != null) appViewModel.onAmbientLux(lux) } }
        launch {
            ambientLightMonitor.isDark.collect { isDark ->
                if (isDark != null) appViewModel.onAmbientLightChanged(isDark)
            }
        }
    }
}
```

#### After

The duplicated block was removed in commit `880d219`, leaving only the required initialization and collection logic.

```kotlin
deviceStatusMonitor = DeviceStatusMonitor(applicationContext)
ambientLightMonitor = AmbientLightMonitor(applicationContext)
appViewModel.setLightSensorAvailable(ambientLightMonitor.isAvailable)

// Forward connectivity/battery and ambient light changes only while the screen is visible.
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { deviceStatusMonitor.status.collect { appViewModel.onDeviceStatusChanged(it) } }
        launch { ambientLightMonitor.lux.collect { lux -> if (lux != null) appViewModel.onAmbientLux(lux) } }
        launch {
            ambientLightMonitor.isDark.collect { isDark ->
                if (isDark != null) appViewModel.onAmbientLightChanged(isDark)
            }
        }
    }
}
```

The existing Activity lifecycle behavior was preserved.

```kotlin
override fun onStart() {
    super.onStart()
    deviceStatusMonitor.start()
    ambientLightMonitor.start()
}

override fun onStop() {
    ambientLightMonitor.stop()
    deviceStatusMonitor.stop()
    super.onStop()
}
```

The optimization removed 17 redundant lines from the original implementation.

#### Implementation references

- [Before — MainActivity.kt](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/blob/7339af4/app/src/main/java/com/sidequests/app/MainActivity.kt)
- [After — MainActivity.kt](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/blob/880d219/app/src/main/java/com/sidequests/app/MainActivity.kt)
- [Pull Request #77](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/77)
- [Optimization commit](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/commit/880d219)

The change passed the automated CI checks and was integrated into the Kotlin main branch.

---

### 4. Profiling methodology

#### Profiling tool

I initially attempted to use Android Studio Profiler with Java/Kotlin Method Recording.

However, the computer experienced memory limitations and Android Studio was unable to process the generated method traces.

For this reason, I selected Perfetto, which allowed me to capture targeted Android system traces through ADB without keeping Android Studio open.

Perfetto also provides SQL-based analysis of trace events and CPU scheduling information.

#### Experimental configuration

Two independent Git worktrees were prepared:

| Version | Commit |
|---|---|
| Before | `7339af4` |
| After | `880d219` |

Both versions were compiled with equivalent Debug build settings and identical temporary tracing instrumentation.

The experimental builds used the package identifier `com.sidequests.app.profiling` to avoid replacing the regular application or modifying its existing user data.

The profiling instrumentation was used only for measurement and was not integrated into the production source code.

#### Custom tracing markers

Android's `Trace.beginSection()` and `Trace.endSection()` APIs were used to identify the relevant initialization operations and collector starts.

```kotlin
private inline fun <T> sqTrace(
    name: String,
    block: () -> T
): T {
    android.os.Trace.beginSection(name)
    return try {
        block()
    } finally {
        android.os.Trace.endSection()
    }
}
```

The following markers were used:

| Marker | Purpose |
|---|---|
| `SQ.init.device` | Measure DeviceStatusMonitor initialization. |
| `SQ.init.light` | Measure AmbientLightMonitor initialization. |
| `SQ.collect.status.start` | Count device status collector starts. |
| `SQ.collect.lux.start` | Count ambient light intensity collector starts. |
| `SQ.collect.dark.start` | Count dark environment collector starts. |

For example, the monitor initialization was temporarily instrumented as follows:

```kotlin
deviceStatusMonitor = sqTrace("SQ.init.device") {
    DeviceStatusMonitor(applicationContext)
}

ambientLightMonitor = sqTrace("SQ.init.light") {
    AmbientLightMonitor(applicationContext)
}
```

The collector markers were used to count collector starts. Their durations do not represent the total execution cost of the collectors during the application's lifecycle.

#### Experimental scenario

1. Install the corresponding instrumented APK.
2. Force-stop the experimental application.
3. Start the Perfetto system trace.
4. Launch the application from a cold process state using ADB.
5. Allow the application to initialize without user interaction.
6. Retrieve the generated trace.
7. Analyze the trace using Perfetto SQL.
8. Repeat the procedure for the other version.

Two correctly identified Before/After comparisons were selected:

- A pilot comparison using a 10-second capture configuration.
- A subsequent comparison using a 20-second capture configuration.

Each comparison used equivalent capture settings for its Before and After versions.

```mermaid
flowchart LR
    A["Before commit"] --> C["Instrumented Debug APK"]
    B["After commit"] --> D["Instrumented Debug APK"]

    C --> E["Pixel 7 emulator"]
    D --> E

    E --> F["Perfetto system trace"]
    F --> G["SQL analysis"]
    G --> H["Execution counts"]
    G --> I["Elapsed initialization time"]
    G --> J["CPU scheduling time"]
```

#### SQL query: Execution counts and elapsed time

```sql
SELECT
    name AS event,
    COUNT(*) AS executions,
    ROUND(SUM(dur) / 1000000.0, 3) AS total_ms,
    ROUND(AVG(dur) / 1000000.0, 3) AS average_ms
FROM slice
WHERE name GLOB 'SQ.*'
    AND dur >= 0
GROUP BY name
ORDER BY name;
```

This query identifies the completed custom trace sections, counts their executions, and measures their elapsed duration.

#### SQL query: Effective CPU scheduling time

Elapsed initialization time may include periods during which the executing thread is not scheduled on a CPU.

To distinguish elapsed time from CPU scheduling time, I intersected the initialization trace sections with the corresponding scheduler intervals.

```sql
WITH init AS (
    SELECT
        s.id,
        s.name,
        s.ts,
        s.dur,
        tt.utid
    FROM slice s
    JOIN thread_track tt ON s.track_id = tt.id
    WHERE s.name GLOB 'SQ.init.*'
      AND s.dur > 0
)
SELECT
    i.name AS event,
    COUNT(DISTINCT i.id) AS executions,
    ROUND(
        SUM(
            MIN(i.ts + i.dur, sc.ts + sc.dur)
            - MAX(i.ts, sc.ts)
        ) / 1000000.0,
        3
    ) AS cpu_ms
FROM init i
JOIN sched_slice sc
    ON sc.utid = i.utid
    AND sc.dur > 0
    AND sc.ts < i.ts + i.dur
    AND sc.ts + sc.dur > i.ts
GROUP BY i.name
ORDER BY i.name;
```

The resulting metric represents CPU scheduling time within the instrumented initialization sections. It does not represent the total CPU consumption of Sidequests.

#### Trace integrity verification

```sql
SELECT name, severity, value
FROM stats
WHERE severity = 'data_loss'
AND value != 0;
```

This query returned zero rows for all four selected traces, meaning that no data loss was reported by this particular integrity check.

An additional batch of recordings was excluded after identifying that recordings labelled as Before had been captured with the After APK still installed.

Only correctly identified Before and After recordings were used in the reported comparisons.

---

### 5. Before and after comparison

#### 5.1 Monitor initialization and coroutine collector starts

**Before optimization**

![Before — Perfetto execution counts](https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-sebastian/before_event_counts.png)

*Before: each monitor initialization and collector-start marker was executed twice.*

**After optimization**

![After — Perfetto execution counts](https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-sebastian/after_event_counts.png)

*After: each required initialization and collector-start marker was executed once.*

| Metric | Before | After | Change |
|---|---:|---:|---:|
| DeviceStatusMonitor initializations | 2 | 1 | −50% |
| AmbientLightMonitor initializations | 2 | 1 | −50% |
| Device status collector starts | 2 | 1 | −50% |
| Ambient light collector starts | 2 | 1 | −50% |
| Dark environment collector starts | 2 | 1 | −50% |
| **Total monitor initializations** | **4** | **2** | **−50%** |
| **Total collector starts** | **6** | **3** | **−50%** |
| **Total instrumented executions** | **10** | **5** | **−50%** |

The same execution counts were observed in both selected Before/After comparisons.

#### 5.2 Effective CPU scheduling time

**Before optimization**

![Before — Perfetto CPU scheduling time](https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-sebastian/before_cpu_time.png)

*Before: the instrumented monitor initializations required 5.494 ms of CPU scheduling time in the subsequent comparison.*

**After optimization**

![After — Perfetto CPU scheduling time](https://raw.githubusercontent.com/Moviles-SEC-2-G25/Wiki/main/assets/micro-optimizations-sebastian/after_cpu_time.png)

*After: the same initialization categories required 5.320 ms of CPU scheduling time.*

#### 5.3 CPU scheduling time results

| Component | Pilot Before | Pilot After | Subsequent Before | Subsequent After |
|---|---:|---:|---:|---:|
| DeviceStatusMonitor | 0.920 ms | 1.106 ms | 1.367 ms | 0.911 ms |
| AmbientLightMonitor | 5.506 ms | 4.120 ms | 4.127 ms | 4.409 ms |
| **Total CPU scheduling time** | **6.426 ms** | **5.226 ms** | **5.494 ms** | **5.320 ms** |

| Comparison | Before | After | Observed change |
|---|---:|---:|---:|
| Pilot | 6.426 ms | 5.226 ms | −18.67% |
| Subsequent comparison | 5.494 ms | 5.320 ms | −3.17% |

Both comparisons showed lower aggregate CPU scheduling time after the optimization, although the magnitude of the observed reduction varied.

#### 5.4 Elapsed initialization time

| Component | Pilot Before | Pilot After | Subsequent Before | Subsequent After |
|---|---:|---:|---:|---:|
| DeviceStatusMonitor | 0.920 ms | 1.106 ms | 1.367 ms | 0.911 ms |
| AmbientLightMonitor | 10.975 ms | 8.684 ms | 6.008 ms | 11.925 ms |
| **Total elapsed initialization time** | **11.895 ms** | **9.790 ms** | **7.375 ms** | **12.836 ms** |

| Comparison | Before | After | Observed change |
|---|---:|---:|---:|
| Pilot | 11.895 ms | 9.790 ms | −17.70% |
| Subsequent comparison | 7.375 ms | 12.836 ms | +74.05% |

Unlike the execution counts, elapsed initialization time was not consistently improved.

This variability highlights the importance of distinguishing the elimination of redundant operations from broader performance claims.

#### 5.5 Profiling logs

<details>
<summary>Perfetto query results — Before, subsequent comparison</summary>

```text
event                    executions    total_ms
SQ.collect.dark.start    2             0.032
SQ.collect.lux.start     2             0.029
SQ.collect.status.start  2             0.079
SQ.init.device           2             1.367
SQ.init.light            2             6.008

CPU scheduling time:
SQ.init.device           2             1.367 ms
SQ.init.light            2             4.127 ms

Total initialization CPU scheduling time: 5.494 ms
Trace integrity query: 0 rows returned
```

</details>

<details>
<summary>Perfetto query results — After, subsequent comparison</summary>

```text
event                    executions    total_ms
SQ.collect.dark.start    1             0.015
SQ.collect.lux.start     1             0.012
SQ.collect.status.start  1             0.079
SQ.init.device           1             0.911
SQ.init.light            1            11.925

CPU scheduling time:
SQ.init.device           1             0.911 ms
SQ.init.light            1             4.409 ms

Total initialization CPU scheduling time: 5.320 ms
Trace integrity query: 0 rows returned
```

</details>

<details>
<summary>Perfetto query results — Pilot comparison</summary>

```text
BEFORE
Monitor initializations: 4
Collector starts: 6

SQ.init.device CPU time: 0.920 ms
SQ.init.light CPU time:  5.506 ms
Total CPU time:          6.426 ms

AFTER
Monitor initializations: 2
Collector starts: 3

SQ.init.device CPU time: 1.106 ms
SQ.init.light CPU time:  4.120 ms
Total CPU time:          5.226 ms

Observed aggregate CPU time reduction: 18.67%
```

</details>

---

### 6. Results and analysis

The primary objective of this micro-optimization was achieved.

The profiling evidence confirms that:

- Monitor initializations decreased from four to two.
- Coroutine collector starts decreased from six to three.
- The number of instrumented operations decreased from ten to five.
- The 50% reduction in these operations was reproduced in both Before/After comparisons.
- Aggregate CPU scheduling time within the initialization sections was lower in both comparisons.

The pilot comparison showed an observed CPU scheduling time reduction of 18.67%, while the subsequent comparison showed a reduction of 3.17%.

The difference between these measurements indicates that the exact temporal benefit is sensitive to experimental conditions.

Elapsed initialization time was lower in the pilot comparison but higher in the subsequent comparison. Therefore, the profiling evidence does not establish a consistent reduction in initialization latency.

The strongest result is the reproducible elimination of redundant work, rather than a general claim that the entire application becomes faster.

Additionally, retaining only the required collection block removes duplicated observation logic during the corresponding Activity lifecycle state. The long-term cost of those collectors was not separately measured.

---

### 7. Conclusion

The optimization successfully eliminates redundant initialization and coroutine collection logic in the Kotlin application.

It reduces the number of monitor initializations and collector starts by 50%, while preserving the existing monitoring architecture and intended lifecycle behavior.

Perfetto system traces provide runtime evidence of the reduced operation counts and show lower aggregate CPU scheduling time for the instrumented initialization sections in both selected comparisons.

The optimization is minimal, requires no new dependencies, and has been integrated into the application's main branch.

#### Limitations

- The profiling experiments were performed on a Pixel 7 emulator rather than a physical Android device.
- The host computer experienced memory limitations and occasional Android system responsiveness issues.
- Only two correctly identified Before/After comparisons were analyzed.
- The pilot and subsequent comparisons used different capture durations.
- Debug builds and temporary tracing instrumentation may introduce measurement overhead.
- Elapsed initialization time was inconsistent across comparisons.
- Global CPU usage, memory consumption, and battery or energy consumption were not directly measured.

Consequently, the reported 50% reduction applies to the measured initialization and collector-start counts. It must not be interpreted as a 50% reduction in total application CPU usage, memory consumption, or energy consumption.

The observed CPU scheduling time reductions are preliminary measurements rather than statistically conclusive performance estimates.

---

## Lex Betancourt — Attempt Evidence thumbnail decoding and caching (Kotlin)

### 1. Problem identification

The **Attempt Evidence** screen in Mission History displays a preview of each photo. The baseline decoded the entire JPEG every time the preview was opened. The photo used for profiling was 3000 × 4000 pixels and its decoded bitmap occupied **48,000,000 bytes**, even though the preview displayed it in a smaller area. Reopening it repeated the same decoding and allocation.

---

### 2. Optimization strategy

**Decode at the preview size.** The preview requests a bitmap that fits its display bounds and keeps the original aspect ratio. Decoding fewer pixels lowers the bitmap allocation on the first open. The original JPEG remains available to the full-screen viewer.

**Reuse previews in a byte-bounded LRU cache.** Reopening the same photo at the same size can reuse its decoded bitmap. The cache holds up to **8 MiB** of decoded thumbnails, charges each entry by its actual allocation, and evicts the least recently used entries as needed. It belongs to the account's Mission History route and is released when that route closes.

---

### 3. Implementation

#### Before

`BaselineEvidencePhoto` in `AttemptEvidenceScreen.kt` decoded the original file on `Dispatchers.IO`. Each open ran the decode again.

```kotlin
val bitmap = decodeOriginalEvidence(File(photo.localPath))
```

#### After

`EvidenceThumbnails` checks the cache by image source and requested dimensions. On a miss it decodes on `Dispatchers.IO`, then stores the result. Android 9 and later use `ImageDecoder.setTargetSize`. Older versions sample with `BitmapFactory` and scale to the fitted dimensions if needed.

```kotlin
private val cache = object : LruCache<Key, Bitmap>(8 * 1024 * 1024) {
    override fun sizeOf(key: Key, value: Bitmap): Int = value.allocationByteCount
}
```

```kotlin
return ImageDecoder.decodeBitmap(source) { decoder, info, _ ->
    val (w, h) = fittedSize(info.size.width, info.size.height, width, height)
    decoder.allocator = ImageDecoder.ALLOCATOR_SOFTWARE
    decoder.setTargetSize(w, h)
}
```

[Baseline code](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/blob/02426a0633e6131a086e0e98ba46105c4bec82f0/app/src/main/java/com/sidequests/app/ui/AttemptEvidenceScreen.kt) · [Optimized code](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/blob/0926163aeb3f6f876b2bee50c2bc3ebd68bd7d8a/app/src/main/java/com/sidequests/app/ui/EvidenceThumbnails.kt) · [Integrated Kotlin PR](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/95)

---

### 4. Profiling methodology

- **Device** — Xiaomi 23129RA5FL, Android 13, connected by USB.
- **Profiler** — Android Studio **Track Memory Consumption (Java/Kotlin Allocations)**, Full mode, for process-wide allocation context.
- **Instrumentation** — Logcat tag `SidequestsEvidence` records bitmap dimensions, allocated bytes and decode time. On a cache hit it records lookup time.
- **Scenario** — Open and close the same local photo from **Explore the Botanical Garden** three times per build. The baseline is `02426a0` and the optimized build is `0926163`. Both recordings precede the visual redesign.

---

### 5. Before and after comparison

| Metric | Before (`02426a0`) | After (`0926163`) | Observed change |
|---|---:|---:|---|
| Decoded dimensions | 3000 × 4000 | 743 × 990 | Bitmap fitted to the preview |
| Allocated bytes per decoded bitmap | 48,000,000 | 2,942,280 | **93.87% less** |
| Decode time | 138.86 ms median (3 decodes) | 63.82 ms (1 decode) | **54.04% lower in this trial** |
| Two reopens | 2 further full-size decodes | 2 cache hits | Both reopens reused the thumbnail |

#### Profiler recordings

| Before — full-resolution decoding on each open | After — size-limited decode and cache reuse |
|---|---|
| <img src="https://github.com/user-attachments/assets/e62c99ee-c98c-4640-8025-b144529d88f3" width="360" alt="Android Studio Profiler before thumbnail optimization"> | <img src="https://github.com/user-attachments/assets/60413b54-9169-4634-a9e9-67e3b3468564" width="360" alt="Android Studio Profiler after thumbnail optimization"> |
| [Open original screenshot](https://github.com/user-attachments/assets/e62c99ee-c98c-4640-8025-b144529d88f3) | [Open original screenshot](https://github.com/user-attachments/assets/60413b54-9169-4634-a9e9-67e3b3468564) |

#### Profiling logs (`SidequestsEvidence`)

```text
mode=baseline width=3000 height=4000 bitmapBytes=48000000 decodeMs=116.108646
mode=baseline width=3000 height=4000 bitmapBytes=48000000 decodeMs=138.85599
mode=baseline width=3000 height=4000 bitmapBytes=48000000 decodeMs=165.657031
mode=optimized cacheHit=false width=743 height=990 bitmapBytes=2942280 decodeMs=63.822292
mode=optimized cacheHit=true width=743 height=990 bitmapBytes=2942280 lookupMs=0.126355
mode=optimized cacheHit=true width=743 height=990 bitmapBytes=2942280 lookupMs=0.12651
```

---

### 6. Results and analysis

The resized bitmap occupied about one sixteenth of the original bitmap's memory. That benefit applied on the first open. Both subsequent opens reused the cached bitmap, with lookup times of about 0.13 ms each. The cache-hit timings cover the in-memory lookup only. The allocation comparison comes from Logcat because the Profiler charts include the memory of the whole process and the recordings have different lengths.

---

### 7. Conclusion

Decoding at the preview size lowers the initial allocation, and caching avoids repeating that work when users reopen the same evidence. The change preserves the original stored photo and keeps the cache within a defined memory budget.

**Limitations** — One local photo on one physical device, with one optimized decode. The timing is specific to the measured preview operation. Full-screen rendering, remote downloads and total screen latency were outside the benchmark.

------------------------------------------------------------------

## Carlos Poveda — SQLite telemetry queue: one transaction per event and index-based trim (Kotlin)

### 1. Problem identification

`TelemetryStore` is the SQLite queue behind BQ1 resume/failure telemetry, crash records and the Sprint 4 BQ14 events. Every event is written there first and uploaded later by `TelemetryUploadWorker`. The queue is capped at 500 rows.

Reviewing `TelemetryStore.insert` showed two inefficiencies:

1. The insert and the trim ran as **two statements in two implicit transactions**, so every event paid for two journal commits.
2. The trim sorted the **whole table on every insert**, even when there was nothing to delete:

```sql
DELETE FROM pending_events
WHERE id NOT IN (SELECT id FROM pending_events ORDER BY id DESC LIMIT 500)
```

The cost is highest exactly when the phone has been offline for a long time and the queue is close to its 500-row cap.

---

### 2. Optimization strategy

| Technique | Change |
|---|---|
| Batching writes in one transaction | Insert + trim inside `beginTransactionNonExclusive()` → one commit per event instead of two |
| Index-based range delete | Ids are `AUTOINCREMENT`, so after inserting `newId` every row with `id <= newId - 500` is older than the newest 500. That is a primary-key range lookup instead of a full sort. The rule lives in `TelemetryRetention` and is unit tested. |
| Write-ahead logging | `setWriteAheadLoggingEnabled(true)`: commits append to the WAL, and the upload worker can read while the app writes |

Behaviour is unchanged: at most the 500 newest events stay queued.

---

### 3. Implementation

**Before** (`c0dcafb`):

```kotlin
val id = writableDatabase.insert(TABLE, null, values)
trimTo(MAX_ROWS)   // DELETE ... WHERE id NOT IN (SELECT ... ORDER BY id DESC LIMIT 500)
return id
```

**After** (`2d8ac04`):

```kotlin
val db = writableDatabase
db.beginTransactionNonExclusive()
try {
    val id = db.insert(TABLE, null, values)
    TelemetryRetention.deleteUpToId(id, MAX_ROWS)?.let { maxIdToDelete ->
        db.delete(TABLE, "id <= ?", arrayOf(maxIdToDelete.toString()))
    }
    db.setTransactionSuccessful()
    return id
} finally {
    db.endTransaction()
}
```

```kotlin
object TelemetryRetention {
    fun deleteUpToId(newId: Long, maxRows: Int): Long? {
        require(maxRows > 0)
        if (newId <= 0) return null
        return (newId - maxRows).takeIf { it > 0 }
    }
}
```

[Pull request #100](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/100) · tests: `TelemetryRetentionTest`, `TelemetryStoreBenchmarkTest`.

---

### 4. Profiling methodology

- **Device:** Samsung Galaxy S21 FE (SM-G990E), Android 15, debug build, connected by USB.
- **Tool:** `TelemetryStoreBenchmark` (debug builds only) uses its own database file, so the real queue is never touched. It fills the queue to the 500-row cap, so every measured insert has to trim (the worst realistic case), and then times **200 inserts** with `SystemClock.elapsedRealtimeNanos()`. Results go to Logcat (tag `TelemetryBench`) and to the BQ1 debug card in Profile.
- **Trace sections:** every insert is wrapped in a `TelemetryStore.insert` trace section, visible in Android Studio Profiler → System Trace.
- **Scenario:** the same phone runs the baseline commit `c0dcafb` (measurement only, original code) and the optimized commit `2d8ac04`, **5 runs each**, back to back.

---

### 5. Before and after comparison (mean of 5 runs, 200 inserts each)

| Metric | Before (`c0dcafb`) | After (`2d8ac04`) | Change |
|---|---:|---:|---:|
| Total time for 200 inserts | 196.9 ms | 43.8 ms | **−77.8%** |
| Average insert | 984 µs | 218 µs | **−77.8%** |
| Median insert | 936 µs | 158 µs | **−83.2%** |
| p95 insert | 1,210 µs | 306 µs | **−74.7%** |
| Max insert | 4,609 µs | 4,139 µs | −10.2% (noisy) |
| Rows left in the queue | 500 | 500 | same behaviour |

#### Profiling logs (Logcat, tag `TelemetryBench`)

Before:

```
rows after run=500 · 200 inserts · total 206.2 ms · avg 1031 µs · median 874 µs · p95 1320 µs · max 11896 µs
rows after run=500 · 200 inserts · total 196.5 ms · avg 982 µs · median 935 µs · p95 1183 µs · max 6544 µs
rows after run=500 · 200 inserts · total 183.9 ms · avg 919 µs · median 910 µs · p95 1008 µs · max 1509 µs
rows after run=500 · 200 inserts · total 199.4 ms · avg 996 µs · median 981 µs · p95 1256 µs · max 1627 µs
rows after run=500 · 200 inserts · total 198.7 ms · avg 993 µs · median 979 µs · p95 1282 µs · max 1468 µs
```

After:

```
rows after run=500 · 200 inserts · total 49.7 ms · avg 248 µs · median 189 µs · p95 346 µs · max 3265 µs
rows after run=500 · 200 inserts · total 50.1 ms · avg 250 µs · median 169 µs · p95 370 µs · max 4099 µs
rows after run=500 · 200 inserts · total 50.1 ms · avg 250 µs · median 173 µs · p95 360 µs · max 4872 µs
rows after run=500 · 200 inserts · total 31.8 ms · avg 158 µs · median 131 µs · p95 227 µs · max 888 µs
rows after run=500 · 200 inserts · total 37.3 ms · avg 186 µs · median 126 µs · p95 225 µs · max 7573 µs
```

#### In-app result (Profile → BQ1 debug card → "Run SQLite queue benchmark", same phone)

| Before (`c0dcafb`) | After (`2d8ac04`) |
|---|---|
| <img src="images/carlos-s4/benchmark-before.png" width="360"> | <img src="images/carlos-s4/benchmark-after.png" width="360"> |

---

### 6. Results and analysis

Each event is now about **4.5× cheaper to store** (average 984 → 218 µs). The typical case (median) improves the most because the original trim sorted 500 rows on every call, and the new range delete touches only the primary-key index. The p95 improvement shows that the slow tail is also lower.

The **maximum** barely changes and varies between runs (889 µs to 7.6 ms after the change). Those isolated spikes come from occasional filesystem syncs and WAL checkpoints, which the optimization does not remove, so the max is not used as evidence.

---

### 7. Conclusion

Batching the two statements into one transaction, replacing the sort-based trim with an index range delete, and enabling WAL reduced the cost of storing a telemetry event by about **78% on a physical phone**, without changing what is stored. The gain matters most when the phone has been offline for a long time, which is exactly when the queue is full and events keep arriving.

**Limitations:** single device, debug build, 5 runs per version. The benchmark measures the storage operation in isolation, not total app CPU or battery use.

---

# **Features Implementation**
| ID | Sprint | Short description | Design details |
|---|---|---|---|
| F01 | 2 | Shared Supabase backend with Supabase Auth and remote quest catalogue | A single Supabase project (Postgres, Auth, Storage) serves every client. Shared logic such as the `recommend_quests` RPC runs on the server, so every client applies the same rules. The Repository pattern keeps ViewModels separate from the backend. |
| F02 | 2 | Compass pointing toward the mission (Sensor) | `QuestCompass` uses the user's location and the mission coordinates to compute bearing and distance, then rotates the arrow relative to the phone's compass heading. Shows an activation prompt or fallback message if location or compass data is missing. |
| F03 | 2 | Phone-context banner for offline / low battery (Context-aware) | `ContextStatusViewModel` listens to connectivity and battery (≤20% counts as low). `ContextBanner` in the app shell explains the limitation. The offline message wins when both apply. |
| F04 | 2 | Smart geolocation for mission check-ins (Smart feature) | `LocationCheckInService` adjusts GPS precision and sampling rate to distance and battery. It switches to precise GPS within 300 m and uses a 100 m hysteresis margin so the mode doesn't flip back and forth. |
| F05 | 2 | Change password from Profile (Authentication) | Dialog checks a minimum of 6 characters and a matching confirmation. Flow follows MVVM: `ProfileView` → AuthViewModel → `AuthRepository` → Supabase. Errors appear inside the dialog. |
| F06 | 2 | Mission address via OpenStreetMap Nominatim (External service) | `ReverseGeocodingService` calls Nominatim reverse geocoding in Spanish with an identifying User-Agent. The address is hidden if coordinates are missing or the lookup fails or times out. |
| F07 | 2 | Shake for a Surprise Quest (Sensor) | `ShakeDetector` reads `userAccelerometerEvents` (threshold 15 m/s², 2 s debounce). It picks a random available quest that fits the selected time and opens its detail. |
| F08 | 2 | Instant Plan – "Start now" | Starts a recommended quest from Explore in one tap, with no extra planning steps. Each start is logged as `instant_plan` or `standard`. |
| F09 | 2 | Context-aware Explore for rain / night (Context-aware) | `ContextManager` captures weather and time of day. When it is raining or night, "anywhere" (indoor) quests move to the top without hiding the rest, and a banner explains why. |
| F10 | 2 | "You Might Like" after completing a quest (Smart feature) | `SimilarQuestRecommender` scores quests: +3 same category, +1 per shared tag, +2 similar duration (≤15 min), +1 same difficulty. Completed and in-progress quests are excluded. If the rating is ≤2, same category becomes −3. Shown in `QuestCompletedView` together with the 1–5 star rating. |
| F11 | 2 | Biometric unlock (Authentication) | `BiometricService` wraps `local_auth` and is enabled from Profile. On launch, `AuthGate` shows `BiometricLockView`, with a "Use password" fallback. |
| F12 | 2 | Weather at the quest location with Open-Meteo (External service) | `WeatherService` is an Adapter that turns Open-Meteo data into the `WeatherSnapshot` domain model. In-memory cache keyed by coordinates rounded to 2 decimals, 15-min TTL. 5 s timeout and graceful degradation: it never throws. |
| F13 | 2 | Mission pedometer (Sensor) | Uses `pedometer` with a runtime permission via `permission_handler` while a quest is active. Steps per attempt are saved locally and shown in the Mission tab and in `StatsView`. The app still works without the sensor or the permission. |
| F14 | 2 | "¿Cómo te sientes hoy?" social-level chips | Chips ("Solo yo", "Con alguien", "En grupo") override the profile's social level for the current session only and reload the top 3 recommendations from `recommend_quests`. |
| F15 | 2 | Automatic location check-in (Context-aware) | Verifies a location step automatically within 50 m when GPS accuracy is 75 m or better. Sampling adapts to battery and distance. Steps are verified through the Strategy pattern (`NoVerification`, `LocationVerification`, `PhotoVerification`, `CompositeVerification`). |
| F16 | 2 | "Probability of finishing" label per quest (Smart feature) | Shows High / Medium / Low / "New for you" based on the user's own completion rate in that category (High ≥70%, Medium ≥40%, New for you if fewer than 3 attempts). |
| F17 | 2 | Login with email code / OTP (Authentication) | `signInWithOtp` (does not create new users) followed by `verifyOTP`. `OtpLoginView` has two states, email then 6-digit code, with a 60 s resend cooldown. |
| F18 | 2 | Photo proof uploaded to Supabase Storage (External service) | Camera via `image_picker` (JPEG, max 1600 px, quality 70). Uploads to the private `quest-proofs` bucket and registers the proof in `quest_photo_proofs`. Retry tactic: the local copy is kept for "Reintentar subida". |
| F19 | 2 | Smart Picks personalized recommendations (Smart feature) | Calls the shared `recommend_quests` RPC and shows up to 3 picks that react to the time, interest and location filters. "Not for me" removes a pick and asks for another. Observer pattern with `StateFlow` + Jetpack Compose. |
| F20 | 2 | Context-aware recommendation flow with fallback (Context-aware) | Treats location and weather as optional context: recommendations record time of day, whether context was available, and whether a fallback was used. Graceful degradation keeps Explore working when context or the remote service is unavailable. |
| F21 | 2 | Photo-proof completion policy (Sensor/camera) | Domain rule: a photo-required step cannot be completed until a valid local photo proof exists. |
| F22 | 2 | Camera photo proof (Sensor) | Factory Method: `PhotoProofFileFactory` → `JpegPhotoProofFileFactory`, consumed by `CameraPhotoProofService`. Each capture gets a unique file. The Active Quest screen shows capture and upload states. |
| F23 | 2 | Photo-proof upload to Supabase Storage (External service) | Private bucket plus `quest_photo_proofs` table with owner RLS (migration 009). Reports success only after both operations finish. Local fallback with "Retry upload". |
| F24 | 2 | GPS device location as context source (Sensor) | Location goes through the `LocationProvider` abstraction and is handled by `ContextManager`, so the rest of the app never touches the implementation directly. |
| F25 | 2 | Open-Meteo weather context (External service) | `WeatherProvider` fetches weather for the current coordinates. API details stay behind the provider abstraction. |
| F26 | 2 | Context-aware recommendations using location, time and weather (Context-aware) | Facade pattern: `ContextManager.readContext()` combines `LocationProvider`, `WeatherProvider` and `TimeProvider` into a single `UserContext`. |
| F27 | 2 | Supabase Auth: sign up, sign in, sign out (Authentication) | `AuthRepository` handles registration, login, logout and session state. MVVM + Repository keep the UI independent of the auth service. |
| F28 | 2 (catch-up, delivered in 3) | Automatic theme from the ambient light sensor (Sensor) | `AmbientLightMonitor` reads `TYPE_LIGHT`. Hysteresis (dark below 15 lux, light above 40 lux) and a 2 s hold prevent flicker. The listener is registered only while the Activity is started. Works offline. |
| F29 | 2 (catch-up, delivered in 3) | Smart difficulty suggestions (Smart feature) | `SmartDifficultyAdvisor` suggests an easier level after 2 abandons in a row for time or difficulty, and a harder one after 3 completions in a row. Explorer shows a "Switch / Keep" card. Computed on the device, works offline. |
| F30 | 2 (catch-up, delivered in 3) | Offline banner and battery saver (Context-aware) | `DeviceStatusMonitor` uses `NetworkCallback` and `ACTION_BATTERY_CHANGED`. Offline banner with Retry; data refreshes automatically on reconnection. With battery ≤20% and not charging, GPS and weather are reused for up to 15 min. |
| F31 | 2 (catch-up, delivered in 3) | Smart available time (Smart feature) | `SmartTimeAdvisor` learns which time option the user picks in each part of the day and preselects it after at least 2 choices. Applied once per part of day per session, so it never overrides a choice the user just made. |
| F32 | 2 (catch-up, delivered in 3) | Change password (Authentication) | Supabase `auth.updateUser` with masked fields, minimum length and confirmation. Offline, the dialog explains that internet is required. The credential is never queued. |
| F33 | 2 (catch-up, delivered in 3) | Address with OpenStreetMap Nominatim (External service) | `NominatimAddressProvider` sends an identifying User-Agent and at most 1 request/s (enforced with a `Mutex`). LRU cache of 32 addresses keyed by coordinates rounded to about 100 m. Offline it keeps the last address and retries on reconnection. |
| F34 | 3 | Eventual connectivity strategies ES1–ES5 | ES1: store-and-forward queue for analytics events. ES2: detect reconnection and refresh once. ES3: offline-aware GPS sampling. ES4: addresses saved on the phone and checked first. ES5: mission actions fail fast and clearly while keeping state consistent. |
| F35 | 3 | Network-first quest cache with write-through (Caching) | Repositories read from Supabase first, then write to `LocalDataSource` (Hive `sidequests_cache` + SharedPreferences) and fall back to the cache on failure. Writes update the cache only after the backend confirms. A `fromCache` flag drives the offline banner in Stats. |
| F36 | 3 | Alternatives after abandoning a quest | A port of `QuestAlternativeRecommender` suggests up to 3 quests that avoid the reason given (shorter, cheaper, "anywhere"/closer, or easier), using time of day and weather. Each suggestion explains why it was chosen. Pausing no longer counts as abandoning. Works offline from the saved catalogue. |
| F37 | 3 | Eventual connectivity strategies ES6–ES11 | ES6: shake uses cache only, preferring missions that can be followed offline. ES7: "Empezar ya" works offline through the pending-writes queue. ES8: Explore falls back to the last known weather. ES9: local-first recommendation plus queue & sync for ratings. ES10: biometric unlock is local-only with a safe way out. ES11: weather falls back to a persisted reading. |
| F38 | 3 | Local storage strategy for Explore filters and offline data (Local storage) | SharedPreferences key `explore_filters` (time, location scope, category) belongs to the device and survives sign-out. Hive box stores `pending_writes`, `saved_recommendations` and `weather_snapshots`; this data belongs to the account and is wiped on sign-out. |
| F39 | 3 | Eventual connectivity strategies ES12–ES17 | ES12: offline-first pedometer. ES13: social-level chip choice kept and applied on reconnect. ES14: check-in verified on the phone, step saved on reconnect. ES15: probability labels computed from cached data. ES16: login code fails fast and is never queued. ES17: photo store-and-forward with retry. |
| F40 | 3 | Concurrent I/O + background isolate for CPU work (Multi-threading) | `Future.wait` runs repository reads concurrently in `QuestViewModel.load()`. `ContextManager.snapshot()` checks connectivity in parallel and is single-flight. GPS fix has a time limit. `compute()` runs `summarizeStats` on a background isolate. |
| F41 | 3 | Offline quest catalogue (Eventual connectivity / Local storage / Caching) | Network-first with a persistent fallback: a private JSON snapshot in `LocalQuestCatalogueStore`, written to a temp file before replacing the old one. Bundled sample quests on a first offline launch, plus manual retry. Coroutines (`viewModelScope`, `Dispatchers.IO`) and `StateFlow`. |
| F42 | 3 | Offline quest acceptance and saved Explore preferences (Eventual connectivity / Local storage) | Listed in the Sprint 3 feature list; the wiki has no separate design section for it. |
| F43 | 3 | Sponsor business type in quests | Quests carry the sponsor's business type, in support of the Sponsored Side-Quests revenue model. No separate design section in the wiki. |
| F44 | 3 | Contextual quest alternatives after abandonment | `QuestAlternativeRecommender` suggests up to 3 quests that avoid the abandonment reason (shorter, cheaper, "anywhere"/closer, or easier), taking time of day and weather into account. Each suggestion explains why it was chosen. |
| F45 | 3 | Persistent photo-upload queue with WorkManager (EC / Multi-threading / Local storage) | Photos are captured locally first and placed in a JSON outbox in private files (`LexLocalStore`). A unique WorkManager chain per owner runs only with network and retries with exponential backoff. Mutexes serialize updates. A stable proof id makes retries safe. |
| F46 | 3 | SQLite telemetry queue + WorkManager upload (EC / Local storage / Multi-threading) | Store-and-forward: every telemetry event is queued in `TelemetryStore` (SQLite) first. `TelemetryUploadWorker` sends it to `analytics_events` when internet is available. |
| F47 | 3 | Smart Picks LRU cache with TTL (Caching) | `CachedRecommendationRepository` is a Decorator over the RPC. In-memory LRU of 16 entries keyed by the full request, 10-min TTL, stale-if-error when offline. |
| F48 | 3 | DataStore for theme and smart-feature history (Local storage) | `DataStoreSettingsStore` keeps theme and auto-theme settings per device, and the time and difficulty history per user. On read errors it falls back to defaults and skips corrupted entries. |
| F49 | 3 | Concurrent context retrieval (Multi-threading) | `async` inside `coroutineScope` fetches location and time in parallel. Weather starts only after a valid location. `Dispatchers.IO` for I/O. Structured concurrency propagates cancellation and errors. |
| F50 | 3 | Active quest local progress persistence (Local storage) | Snapshots (userId, questId, attemptId, currentStep, completedSteps, closed) are saved in `LexLocalStore` on accept, step change, save, and abandon or close. They are restored when the account is attached again. |
| F51 | 3 | Open-Meteo weather cache (Caching) | In-memory LRU for 3 locations, keyed by coordinates rounded to 2 decimals. 10-min TTL, stale-if-error fallback, returns `null` if nothing is cached. |
| F52 | 4 | Recover Personal Quest History (Lucas Mejía — Flutter, Sebastián Maldonado — Kotlin). Shows the quests that the user has abandoned, completed or is currently doing. Allows filtering, searching and chronological organization. Implements multithreading, eventual connectivity, local storage and caching. | **Flutter:** Uses a View-ViewModel architecture, an isolate with `compute()` for background processing, and Hive for local storage and offline access. **Kotlin:** Uses `MissionHistoryScreen`, `MissionHistoryController` and `MissionHistoryRepository`. Implements search by title, category and location, status filters and monthly grouping. Uses `Dispatchers.Default` for background computation, `Dispatchers.IO` for network and file operations, account-scoped JSON snapshots for persistent storage, network-first caching with local fallback, and automatic refresh after reconnection. The new view is accessible from Profile. |
| F53 | 4 | Group Challenges (Sebastián Maldonado — Kotlin, Alejandro Pardo — Flutter). Enables users to create shared challenges, join existing challenges, and update their individual progress. Supports BQ2. | **Flutter:** New view `GroupChallengesView` ("Retos en grupo"), opened from Explore → "Descubre más". MVVM + Repository: `GroupChallengesViewModel` → `GroupChallengeRepository` → `SupabaseRemoteDataSource`, calling the shared `group_challenge_list` and `group_challenge_act` RPCs (migration 011). Sections "Mis retos" (progress, next step, "Marcar siguiente paso"), "Retos disponibles" ("Unirme") and "Crear un reto" (group quests not already joined). Each create/join/progress sends a client-generated `request_id`, so retries are idempotent. Both lists load concurrently with `Future.wait`, the last lists and any pending request are kept in Hive, and writes are disabled offline. **Kotlin:** Uses `GroupChallengesScreen`, `GroupChallengeLoader`, and authenticated Supabase RPCs to manage challenge creation, participant membership, and personal progress. Shared challenges remain available for seven days, and participants can view aggregate group statistics while maintaining independent personal progress. Independent challenge lists are retrieved concurrently using structured coroutines and `Dispatchers.IO`. Previously loaded challenges remain visible offline, server-dependent modifications are disabled during disconnection, and lists refresh when connectivity returns. Stable request identifiers support idempotent retries. The redesigned interface includes progress indicators, participant counts, next-step information, and filtering of quest templates already represented in the user's active memberships. |
| F54 | 4 | Attempt Evidence (Lex Betancourt — Kotlin, Alejandro Pardo — Flutter). Users can revisit the photos of a past quest attempt, see which step each one belongs to, and open offline the ones saved on the phone. | **Flutter:** New view `AttemptEvidenceView`, opened from **Profile → Mi bitácora → "Evidencias"** on each attempt. Photos are grouped as "Paso N: …", with a full-screen viewer (`InteractiveViewer`, swipe between photos) and "Guardar todas en el teléfono". Each photo shows its state: saved on the phone, "Disponible al reconectar", "Pendiente de subir" or "Toca para reintentar". Built on the existing `quest_photo_proofs` table and the private `quest-proofs` bucket, with no backend changes. Uses `EvidenceRepository`, `EvidenceStore` (files + Hive index), `ByteLruCache`, `DownloadPool` and `Isolate.run`. **Kotlin:** From **Profile → Mission History → View evidence**. The gallery groups photos by quest step and shows each photo's available upload information. **View photo** opens the full-screen viewer. Private local JPEGs can still be opened offline, and photos stored only in Supabase require a connection. The gallery merges local evidence with authenticated Supabase metadata scoped to the account and attempt and refreshes on reconnect. Coroutines handle local observation, remote refresh and background decoding, and a bounded LRU cache reuses thumbnails. [Kotlin implementation](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/95) |
| F55 | 4 | Social comfort personalization (Carlos Poveda — Kotlin). New **Social comfort** view (Profile → Social comfort, or the label on the Smart Picks card) where the user chooses Low (solo only), Medium (no groups) or High (anything), turns **Adapt my Smart Picks** on or off, and sees what their own history says about solo, social and group quests. Supports BQ14. | `SocialComfortAdvisor` gives every quest a social exposure (0 solo, 1 social, 2 group). With adaptation active, quests above the level are sent as `p_excluded_quest_ids` to `recommend_quests` and to the local fallback, and a final client filter removes them without reordering, so the BQ8 server order is kept. The default of the switch comes from a stable 50/50 arm (FNV-1a hash of the user id); the user's choice always wins. Settings are stored per account in DataStore, history insights are computed on `Dispatchers.Default` and cached in an LRU, and BQ14 events go through the SQLite + WorkManager queue. [Core PR](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/101) · [View PR](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/102) |
| F56 | 4 | Offline Pack (Julian Ramírez — Kotlin, Julián Contreras — Flutter). Users choose quests to keep available without a connection, see whether each one is ready, remove them, and retry the pending ones. Implements multi-threading/concurrency, local storage, caching and eventual connectivity. | **Flutter:** New view `OfflinePackView` ("Paquete offline"), opened from **Profile → ACCESO OFFLINE → "Gestionar paquete offline →"**, plus a second screen "Agregar misiones" with the catalogue quests not yet in the pack. MVVM: `OfflinePackView` → `OfflinePackViewModel` → `OfflinePackManager` → `OfflinePackManifestStore` + `QuestRepository`. States mirror Kotlin: ready ("Lista para usar sin conexión"), pendingDownload ("Esperando conexión"), downloading ("Preparando contenido…") and failed ("Falló la descarga"). A quest is ready only if it is in the saved catalogue and all its steps are cached with title and description (Kotlin's `hasCompleteOfflinePayload`). **Kotlin:** `OfflinePackScreen`, opened from Profile → "Manage Offline Pack", backed by `OfflinePackManager` with the same four states. |

# **Business Questions Implementation**

| ID | Sprint | Type | Owner(s) | Short description | Rationale | Design details |
|---|---|---|---|---|---|---|
| BQ1 | 3 | Type 1 – App Telemetry | Carlos Poveda | Which software module fails most often when the user returns to the app after more than 10 minutes in the background with an active location-based quest. | Coming back to the app after walking to a quest is the main use case and one of the most fragile moments on Android (the process may be killed, GPS and network paused, the session may need a refresh). It tells the team which module to fix first and whether a new release lowered its failure rate. | `ProcessLifecycleOwner` + `ResumeSessionTracker` count a resume after more than 10 min in the background with an active Nearby quest; the background start is persisted so it is detected even if the process was killed. `UncaughtExceptionHandler` + `ModuleClassifier` classify fatal crashes and `FailureReporter` logs non-fatal ones. Events: `bq1_resume_after_background` (denominator) and `module_failure` (numerator, failure within 5 min of the resume). Events are queued in SQLite and uploaded with WorkManager. |
| BQ2 | 4 | Type 1 – App Telemetry | Sebastián Maldonado (backend, analytics, Kotlin), Alejandro Pardo (Flutter) | How many participants successfully join a Group Challenge, and how often does the Group Challenge module fail to create, register, or update participant progress during an active challenge? | Group challenges support the social and collaborative aspects of the Sidequests value proposition. However, unreliable challenge creation, participant registration, or progress updates could prevent users from participating and negatively affect their experience. This BQ allows the team to identify which operations require technical improvements and evaluate the reliability of the module using actual operational data. | An authenticated Supabase backend manages shared challenges, participant memberships, independent progress, and operation outcomes. Both apps invoke the `group_challenge_list` and `group_challenge_act` RPCs using stable request identifiers for safe retries; the server records every received operation (success or failure) in `sidequests_group_private.operations`, so neither client reports server outcomes. When a request gets no answer (network failure or timeout), the client reports `group_challenge_client_unconfirmed` with `{operation, request_id}` and keeps the request pending; retrying resends the same `request_id`. In Flutter this event goes through the analytics store-and-forward queue (EC01), so it is not lost offline. Analytics SQL (`bq2_group_challenges.sql`, job `bq2`) aggregates unique server-received operations, successful and failed requests, participant memberships, and failure rates over the last 30 days. Unconfirmed client requests are reported separately from confirmed server failures (`client_unconfirmed`, `no_server_record`). A Streamlit dashboard provides live read-only visualization of the results. |
| BQ3 | 2, 3 | Type 2 – Direct User Experience Improvement | Lucas Mejía (Sprint 2), Lex Betancourt (Sprint 3) | At which step of the initial preference setup users most often drop off, and how completing each step affects acceptance of their first recommended quest. | Onboarding is the first contact with the app. Knowing where users quit, and whether finishing each step improves the first recommendation, shows which steps to shorten, reorder or remove. | Sprint 2: one event per completed step (order + name); the query dedups per session and computes reach and drop-off between consecutive steps. Sprint 3: four-step setup (interests, difficulty, typical time, budget/social); `OnboardingRecorder` logs step views, completions, skips and the first recommendation shown/accepted. Drop-off includes exits inferred after 24 h of inactivity. `summarize_bq3` stores results in `analytics.bq_results` for the dashboard. |
| BQ4 | 2 | Type 2 – Direct User Experience Improvement | Alejandro Pardo | How much ready-to-execute plans reduce the time and number of interactions needed to start a quest. | The core promise of Sidequests is that trying something new is easier than planning it. This BQ measures whether one-tap plans actually reduce that effort. | "Start now" button in Explore starts a recommended quest in one tap. Each start logs the time and number of interactions, comparing `instant_plan` vs `standard` starts. |
| BQ5 | 2, 3 | Type 2 – Direct User Experience Improvement | Sebastián Maldonado (Sprint 2), Julián Contreras (Sprint 2), Julian Ramírez (Sprint 2), Lucas Mejía (Sprint 3) | Which three available quests are most relevant for the current session given available time, social level, interests and previous interactions. | Reduces the effort of choosing a quest by ranking the most relevant activities for the current session, instead of making the user browse the whole catalogue. | Ranking runs in the shared Supabase RPC `recommend_quests`: +4 fits available time (longer quests excluded), +3 interests, +2 social level, +1 location mode, −1.5 per past abandon, −1 per skip; quests rejected in the session are excluded; returns the top 3. Session social level can come from the "¿Cómo te sientes hoy?" chips. `recommendation_shown` logs `available_minutes`, `social_level`, `social_level_source`, `rank` and `batch_id`. The BQ5 query stores the latest top 3 per user and session. |
| BQ6 | 2, 3 | Type 2 – Direct User Experience Improvement | Lex Betancourt (Sprint 2), Lucas Mejía (Sprint 2), Alejandro Pardo (Sprint 3) | The most frequent reasons for abandoning an active quest, and how they vary with the quest's estimated duration, cost and distance. | Knowing why quests are abandoned, and for which kind of quest, tells the team what to change so users finish more of them (shorter, cheaper or closer quests). The same answer drives alternatives shown right after abandoning. | A reason is required (7 stable codes) and saved in `user_quests.abandon_reason`. `quest_abandoned` carries the reason, attempt id, estimated duration, cost, distance and progress. Saving progress is not counted as abandoning. Sprint 3: one shared event contract for every client, rewritten `BQ6_ABANDONMENT_BASE_SQL` with reason normalization, distance bands and a `platform` column, tested against a real PostgreSQL. |
| BQ7 | 3 | Type 3 – Feature Analysis | Julian Ramírez | How group quests compare with individual quests in adoption, acceptance, completion and abandonment. | Shows whether group challenges are actually used and completed more than solo quests, which decides whether to keep investing in group features. | Uses `quests.is_group` and `user_quests`. `compute_bq7()` computes adoption, acceptance, completion and abandonment for both kinds over the last 30 days. The BQ7 job in `pipeline.py` stores the result in `analytics.bq_results`. |
| BQ8 | 2 | Type 3 – Feature Analysis | Alejandro Pardo | How more diverse recommendations affect acceptance and return rates among users who have already completed several quests. | Novelty is the main value of the app; repetitive recommendations make it lose its appeal. This BQ checks whether diversity keeps returning users engaged without lowering acceptance. | Server-side A/B experiment in `recommend_quests` (migration 008): `control` vs `diverse` (penalty for quests shown in the last 7 days and for repeated categories). Users are assigned by a hash of `auth.uid()`. `variant`, `rank` and `batch_id` are logged. Metrics per week: category diversity, normalized entropy, repeat exposure, with acceptance rate as a guardrail. |
| BQ9 | 2, 3 | Type 3 – Feature Analysis | Julián Contreras (Sprint 2), Sebastián Maldonado (Sprint 3) | The completion rate of each quest category among quests accepted in the last 30 days, and which categories have the lowest rates. | Identifies the categories users accept but don't finish, so the team can fix or rebalance those quests in the catalogue. | Completion rate = completed attempts / accepted attempts × 100 (skips excluded), per category, sorted ascending. Sprint 3: `recommendation_accepted` is logged only when the quest came from Smart Picks, a new attempt was created and Supabase confirmed it; events are delivered through a WorkManager outbox. Results in `analytics.bq_results` and a dashboard chart + table. |
| BQ10 | 2, 3 | Type 3 – Feature Analysis | Julian Ramírez (Sprint 2), Julián Contreras (Sprint 3) | What proportion of sessions use the location-independent filter instead of location-based quests, and how time of day and weather affect it. | Tells the team whether to keep investing in location-independent quests, how many to add to the catalogue, and when to promote them. | Events `location_independent_mode_selected` / `location_based_mode_selected` with `location_mode`, `time_of_day` and `weather_condition`. Every client uses the same WMO weather table and hour ranges. `BQ10_LOCATION_INDEPENDENT_USAGE_SQL` counts each session once over the last 30 days, overall and by time of day × weather. |
| BQ11 | 4 | Type 4 – Benefits from Data | Lex Betancourt (Kotlin), Julián Contreras (Flutter) | Which commercial blocks in Bogotá have users spending more than 20 minutes completing physical Side-Quests on weekends? | Identifies pilot areas for potential sponsored checkpoint quests using observed Sidequests activity among opted-in users. | **Kotlin:** After per-attempt opt-in for an individual GPS quest, the app maps foreground location fixes to one of two pilot blocks in Usaquén and Paloquemao. After confirmed completion, `bq11_commercial_block_completed` sends the block summary with observed time, attempt ID and Bogotá weekend. Raw coordinates stay on the device during calculation. **Analytics:** The last-30-days job requires strictly more than 20 observed minutes in the same block and Bogotá weekend, deduplicates by attempt and block, and publishes qualifying attempts, participant counts and mean observed minutes for blocks with at least five participants. It stores aggregates in `analytics.bq_results`, and Streamlit also supports live read-only refresh. [Kotlin PR](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/pull/98) · [Measurement and validation details](https://github.com/Moviles-SEC-2-G25/Sidequests-Analytics/blob/main/docs/BQ11_WEEKEND_BLOCKS.md) **Flutter:** same contract as Kotlin (`bq11_commercial_block_completed`, `schema_version=1`, `platform=flutter`). After a per-attempt opt-in ("Compartir tiempo en la zona (anónimo)") on an individual GPS quest, while the quest screen is visible on a Bogotá weekend, one fresh high-accuracy fix is read every 15 s and reduced right away to a pilot block id (no coordinates kept). Time counts only between fixes ≤ 25 m accuracy, ≤ 5 s old and ≤ 35 s apart in the same block; hiding the screen cuts the interval. The event is sent only after the completion is confirmed by the server, without location fields. The Analytics query now accepts `platform in ('kotlin', 'flutter')`.|
| BQ12 | 4 | Type 4 – Benefits from Data | Lucas Mejia | Acceptance and completion rate of sponsored quests vs non-sponsored ones, segmented by business category and the user's declared interests. | Sidequests' revenue model is Sponsored Side-Quests: local businesses, organizations and events pay for their activities to appear as quests, always labelled as sponsored and only when they fit the user's context. BQ12 answers "What is the acceptance and completion rate of sponsored Side-Quests compared with non-sponsored ones, segmented by business category and by the user's declared interests?". That answer is the evidence we bring to sponsors and the guardrail that sponsored content does not make the experience worse. | It uses the same definitions as BQ9. Acceptance is accepted unique impressions (one per user, session and quest, accepted within 24 hours in the same session) divided by impressions. Completion is completed divided by accepted attempts, skips excluded. Sponsorship is read from the catalogue, so no client change was needed and both apps' history counts. Non-sponsored quests are reported under the business category none, the baseline, and unclassified sponsored quests under unspecified. Interests are normalized across clients, and users count once per declared interest. A separate dimension says whether the quest matched one of the user's interests. Rates are null without exposure or below 10 impressions / 5 attempts, never 0 %, and each sponsored segment reports its gap in percentage points against non-sponsored quests of the same segment. The comparison is observational. Kotlin logs impressions per visible card and Flutter per loaded list, so absolute rates differ by platform. |
| BQ13 | 2 (catch-up, delivered in 3) | Type 5 – Combined | Carlos Poveda | For users who often skip or abandon quests, how automatically adapting difficulty affects acceptance and completion rates. | Tests whether adjusting quests to the user's own history increases how many recommendations are accepted and finished. | `SmartDifficultyAdvisor` suggests an easier level after 2 abandons in a row for time or difficulty, and a harder one after 3 completions in a row. Explorer shows a "Switch / Keep" card. `smart_difficulty_suggested/accepted/dismissed` events (`bq = BQ13`) compare acceptance and completion with and without adaptation. Computed on the device. |
| BQ14 | 4 | Type 5 – Combined | Carlos Poveda | For users with low willingness to join socially demanding activities, whether adapting recommendations to their preferred social exposure increases completion and return rates. | Some users avoid talking to strangers or joining groups, but Smart Picks treated everyone as equally comfortable with social quests, so these users got picks they skip or abandon. The answer decides whether adaptation stays on by default for low-comfort users and whether group challenges should be promoted to them. | **App (Kotlin):** the Social comfort view (F55) records `bq14_social_comfort_session` (once per sign-in) and `bq14_social_comfort_changed` with `arm`, `comfort`, `low_willingness`, `adaptation_active`, `adaptation_source`, `online`, `app_version` and `account_user_id`, through the durable telemetry queue. **Analytics:** `BQ14_SOCIAL_COMFORT_SQL` keeps users with comfort low or medium in the last 30 days and compares adapted vs not adapted users in two ways: *as treated* (adaptation active in the latest event) and *intent to treat* (hash-assigned arm). Completion = completed / accepted attempts since the first low-comfort exposure (skips excluded, BQ9 definition). 7-day return = app activity on a later day within 7 days, counted only for users exposed 7+ days ago. Events uploaded under another account are ignored, and cohorts under 10 users are flagged as exploratory. `pipeline.py --job bq14` stores `BQ14`; the dashboard shows both rates side by side. [Analytics PR](https://github.com/Moviles-SEC-2-G25/Sidequests-Analytics/pull/21) |

# **Eventual Connectivity Strategies**

| ID | Sprint | Strategy | Where it was applied | Why it made sense |
|---|---|---|---|---|
| EC01 | 3 | Store-and-forward queue for analytics events | Every analytics event that fails to send (e.g. `quest_abandoned`) is saved on the phone exactly as it was built, with an explicit `occurred_at`, and sent later. Max 200 events, deleted at sign-out. | A failed insert used to be dropped silently. The losses happened most where coverage is poor (far-away or outdoor spots), which skewed the data instead of losing it at random. |
| EC02 | 3 | Detect reconnection and refresh once | When the phone goes from offline to online, a green "Conexión restablecida" banner appears and, if the connection is still up 3 s later, the catalogue, the user's missions and pending photo uploads are refreshed once. Recommendations reload only if Explore has none. | Before, the offline banner just disappeared and nothing reloaded, so Explore and the Mission tab kept failed or stale data until the user reloaded by hand. |
| EC03 | 3 | Offline-aware GPS sampling | Mission check-ins: while offline and far from the mission, the app requests real GPS (high accuracy) but keeps the far-away update spacing. | Low/medium accuracy on Android locates the phone by Wi-Fi and cell towers, which needs a network. Without data, updates could stop and the automatic check-in never happened. |
| EC04 | 3 | Addresses saved on the phone, checked first | Mission detail address (Nominatim): each successful lookup is saved, keyed by coordinates rounded to ~1 m, and read from the phone before any request. Failures are never saved; no expiry. | The address was requested every time the screen opened and hidden offline, even though a mission's coordinates never change. Slow networks could also delay it up to 8 s per visit. |
| EC05 | 3 | Fail fast and clearly, keep the state consistent | Accept, abandon, save progress, complete and rate a mission when there is no way to queue them safely. The app checks the connection, shows a clear offline message and keeps the screen usable. | These are server writes that stamp times on the backend; deferring them blindly could stamp wrong times or conflict with later actions. Before, raw network errors left screens stuck on "saving". |
| EC06 | 3 | Cache only, preferring missions that can be followed offline | Shake for a surprise quest: offline, candidates are missions in the current filters whose steps are already saved on the phone. If nothing was ever saved, a message explains why. | Offline the shake could open a mission whose steps were never downloaded, or do nothing at all without explanation. |
| EC07 | 3 | Cache-then-network for recommendations + queue & sync for the acceptance | "Empezar ya": the last non-empty recommendation list is saved (with its `batch_id`) and its steps prefetched; offline it is shown as "Recomendaciones guardadas". An offline acceptance is saved locally and added to a persistent pending-writes queue, using a UUID generated on the phone so retries never duplicate. | Offline there were no recommendation cards (so no button), and a connection drop right at the tap made the start fail, exactly when the user is outside ready to go. |
| EC08 | 3 | Network falling back to the last known weather | Context-aware Explore (rain / night): night uses the phone's clock; rain uses the last saved weather reading if it is less than 3 h old, and the banner says it is based on the last known weather. | Offline the weather was unknown and treated as "no rain", so the adaptation disappeared exactly when the user couldn't check the weather themselves. |
| EC09 | 3 | Local-first recommendation + queue & sync for the rating | "You Might Like" is computed on the phone; the rating is saved on the cached attempt and queued behind its acceptance so the server always receives the attempt before its rating. | Saving the rating is a server write; offline the feedback the feature uses to adapt was lost. |
| EC10 | 3 | Local-only, with a safe way out while offline | Biometric unlock: no network call to lock/unlock; the saved session is restored offline; "Usar contraseña" warns before signing out offline; a forced sign-out clears local data only when online. | Signing out offline left the user stuck at the login screen, and a failed session refresh offline must not be treated as a sign-out. |
| EC11 | 3 | Network falling back to a persisted reading | Weather at the quest location: in-memory reading (<15 min) → network (5 s timeout, result saved on the phone) → last saved reading if less than 6 h old, marked as stale. | The card used only an in-memory cache, so after restarting offline it disappeared without saying why, although an hour-old reading is still useful. |
| EC12 | 3 | Offline-first, everything on the phone | Mission pedometer: the active step session (attempt, baseline, steps) is saved on every change and restored after a restart; the final total is saved when the mission really finishes. | Counting never needs the network, but closing the app mid-mission or failing to complete a step offline could lose steps. |
| EC13 | 3 | Keep the choice, show the saved list, apply it on reconnect | "¿Cómo te sientes hoy?" chips: the chosen level is kept for the session, Explore shows the last saved list with a note, and the reconnection refresh reloads it with the chosen level. | The ranking runs on the server; offline the list on screen was ranked for a different level with nothing telling the user. |
| EC14 | 3 | Verified on the phone, completed on reconnect | Automatic location check-in: if the location is verified but completing the step fails offline, a small record (attempt, step, time) is saved and the step is completed on the next load/reconnection. | Arrival is detected on the phone, but saving it is a server write. The app retried on every GPS update and the arrival was lost if the user walked away. |
| EC15 | 3 | Compute from cached data and say so | "Probability of finishing" labels are computed from the cached catalogue and attempts (including offline acceptances), with a "Según tus datos guardados" note. | Offline the labels could be out of date without the user knowing. |
| EC16 | 3 | Fail fast, re-enable on reconnect, deliberately not queued | Login with email code: offline, Supabase is not called, a clear message is shown and the 60 s resend cooldown is not used up. | Sending and verifying the code are auth calls that only the server can do; a credential flow must never be queued. |
| EC17 | 3 | Store-and-forward with retry | Verification photos are saved on the phone as pending proofs (file + metadata), survive restarts, and are uploaded via "Reintentar subida" or automatically on reconnection. Orphan uploads are cleaned up. | Photos are taken at the mission's location, often with poor coverage; losing one would force the user to go back. |
| EC18 | 3 | Network-first with persistent cache fallback | Quest catalogue: after a successful download the catalogue is saved as a private JSON snapshot; if the request fails, the saved catalogue is restored; on a first offline launch, bundled sample quests are shown and labelled; manual retry. | Previously downloaded quests must stay available without internet and after restarting the app. |
| EC19 | 3 | Store-and-forward with WorkManager for telemetry | Failure and resume telemetry events are saved in a local SQLite queue and uploaded with a network constraint and exponential backoff; crashes are written synchronously before the process dies. | Telemetry would be lost exactly when the app fails, which is the data the team needs most. |
| EC20 | 3 | Stale-if-error for Smart Picks | If the Smart Picks request fails, the last answer for the same request is shown, labelled "saved (offline)". | Avoids showing an error when a recent valid answer exists. |
| EC21 | 3 | Detect and explain + automatic refresh | "You're offline" banner with Retry on every screen; on reconnection, catalogue, Smart Picks, context and address refresh automatically once. Battery saver reuses GPS and weather. | Prevents silent failures, spinners that never end and having to restart the app manually. |
| EC22 | 3 | Keep the last known address, retry on reconnection | Address in Explorer/Profile: offline it keeps the last address, shows "Address unavailable offline" and retries when the connection returns. | Avoids blocking the context card while still respecting Nominatim's usage policy. |
| EC23 | 3 | Detect and explain, never queue credentials | Change password: offline the dialog explains that internet is required and does not send the request. | A credential must never be stored to be sent later. |
| EC24 | 3 | Local-first capture with a persistent outbox and background retry | Camera photo proofs: the photo is kept locally with its owner, attempt and step; the step can continue with local evidence; WorkManager uploads it when the network and the owning account are available. Pending work is never uploaded under another account. | Requiring a successful upload to use an existing capture would block users with poor coverage, and evidence must never be lost or mixed between users. |
| EC25 | 3 | Deferred delivery of onboarding events | Onboarding state and events are saved locally with stable IDs and original timestamps and delivered later; Analytics deduplicates them. | Avoids losing onboarding data or treating delivery time as interaction time. |
| EC26 | 4 | Offline access, search, filtering and automatic refresh for Personal Quest History | **Flutter:** Uses Hive to retain previously retrieved quest history and provide offline search, filtering and connectivity feedback. **Kotlin:** `MissionHistoryController` and `MissionHistoryRepository` preserve the latest valid account-scoped history snapshot. Users can access, search and filter previously downloaded history without connectivity, even after restarting the application. The app displays connectivity status alerts and automatically refreshes the history after a three-second stable reconnection period. | Personal quest history remains useful even when the remote backend is unavailable. This strategy prevents network interruptions from blocking access to previously downloaded information. Connectivity alerts inform users about the application state, while automatic refresh ensures that the history is updated when the connection becomes available again. |
| EC27 | 4 | Offline read-only fallback with automatic refresh and idempotent retry | **Flutter:** `GroupChallengesView` shows the last lists saved in Hive with the team's `OfflineNotice`; create, join and progress are disabled offline (team rule: server writes are not queued). A request with an unknown outcome stays pending, also in Hive, so it survives a restart, and "Reintentar solicitud pendiente" resends its original `request_id`. Lists reload when the connection returns; every call goes through `NetworkGuard` (5 s timeout). **Kotlin:** previously loaded personal and available challenge lists remain visible during temporary disconnection. Challenge creation, joining, and progress updates are disabled while offline. Lists refresh automatically when connectivity returns, and requests with uncertain outcomes can be retried using their original request identifiers while the corresponding screen state is retained. | Shared challenge operations require consistent server-side membership and progress information. Allowing unconfirmed offline writes could create inconsistent or duplicated records. Maintaining read-only access during disconnection preserves useful information while requiring server confirmation for shared-state modifications. |
| EC28 | 4 | Local-first settings, saved history fallback and durable event queue | Kotlin Social comfort (F55): the comfort level and the switch are saved on the phone and applied to Smart Picks immediately, also in airplane mode (the local fallback receives the same exclusions). The history comes from Mission History's `HistorySource`: Supabase when online, the private saved snapshot when offline or when the request fails ("Showing your saved history"), and a clear message plus Retry when nothing was saved yet. The view reloads automatically when connectivity returns and shows how many analytics events are waiting for internet. BQ14 events go through the SQLite + WorkManager queue. | Choosing how social your quests are is a personal preference, so it must never depend on the network. Reusing the Mission History snapshot avoids a second copy of the same data, and the durable queue keeps BQ14 complete even when users change their level offline. |
| EC29 | 4 | Local-first evidence with refresh on reconnection | **Flutter:** offline, the photo list comes from the Hive fallback of `getPhotoProofs`, and images come from memory or disk. Photos not saved show "Disponible al reconectar" immediately (no request, no endless spinner), and photos still waiting to be uploaded are shown from their local file as "Pendiente de subir". "Guardar todas" is disabled and the team's `OfflineNotice` appears. When the connection returns and holds for 3 s, the open view reloads the list and downloads what is missing (max. 3 at a time). Each photo loads separately, so a failure only marks that photo "Toca para reintentar". **Kotlin:** the gallery displays locally saved JPEGs and the latest stored evidence index. When connectivity returns, it refreshes the authenticated Supabase records and merges them with the local evidence. The existing WorkManager queue handles pending uploads. | A temporary outage or process restart leaves locally available evidence usable. The offline notice communicates the network state, and remote-only photos can be opened once connectivity returns. |
| EC30 | 4 | Persist the choice offline, download on reconnect | **Flutter:** Offline Pack (F56). Adding a quest offline saves it in the manifest as "Esperando conexión", with the team's `OfflineNotice` ("Sin conexión: la misión se descargará cuando vuelvas a tener internet."). Removing works offline (only the manifest changes). "Reintentar" is disabled offline with its own notice. When the connection returns and holds for 3 s, `HomeShell` retries the pending and failed quests. On app start the manifest is restored and each quest is checked against what is really cached. Quests marked ready can be opened and followed offline from the cache. A failed download shows "Falló la descarga" with Retry and keeps what was already saved. **Kotlin:** `SidequestsApp` retries the pending downloads when the device comes back online. A failed refresh keeps the previous catalogue snapshot. | The whole point of the pack is to work without a connection, so choosing a quest must never depend on the network. Downloading automatically on reconnect means the user doesn't have to remember to come back, and never marking a quest ready without its steps prevents a "ready" quest that can't be followed offline. |

# **Local Storage Strategies**

| ID | Sprint | Strategy | Where it was applied | Why it made sense |
|---|---|---|---|---|
| LS01 | 2, 3 | Structured key-value storage (Hive box `sidequests_cache`) + SharedPreferences for flags | `LocalDataSource`: Hive keeps profile, preferences, quest catalogue, quest steps, user attempts and photo proofs; SharedPreferences keeps small flags (onboarding completed, dark mode, notifications, biometric unlock). The Hive box is wiped on sign-out. | Structured records are read and written as a whole by the repositories and must be available offline; small standalone flags only need the lightest key-value storage. |
| LS02 | 3 | SharedPreferences, device-scoped JSON | Explore filters (`explore_filters`): available time, location scope and last category, stored together as one JSON value. Survive sign-out. | They describe how this phone is used (like dark mode), are read once at launch, and should reopen Explore the way the user left it, even offline. |
| LS03 | 3 | Hive, account-scoped offline data | `pending_writes` (FIFO queue of offline acceptances, ratings and abandonments), `saved_recommendations` (last list + `batch_id`) and `weather_snapshots` (last reading per ~1 km). Wiped on sign-out. | This data is personal and must not leak to the next account; sending pending writes as another user would be rejected by RLS. |
| LS04 | 3 | Hive analytics queue | Analytics events that could not be sent, with their original time; max 200, deleted at sign-out. | Keeps analytics complete when the connection drops, without letting the queue grow forever. |
| LS05 | 3 | Hive address store without expiry | Resolved mission addresses, keyed by coordinates rounded to 5 decimals. Only successful lookups are saved. | A mission's address never changes, so saving it once avoids repeated Nominatim requests and lets it show offline. |
| LS06 | 3 | Hive session state for sensors and check-ins | Active pedometer session (attempt, baseline, steps) saved on every change; arrival records (attempt, step index, time) for check-ins verified offline. | Lets the app restore the session after a restart and complete an offline arrival later. |
| LS07 | 3 | Real file + Hive metadata for pending photos | Verification photos waiting to be uploaded. | Photo bytes belong in a file; the metadata lets the pending upload survive a restart. |
| LS08 | 3 | Private JSON file storage | Last downloaded quest catalogue (quests and steps) in private app storage, written to a temp file before replacing the old snapshot; malformed JSON is handled without crashing. | The catalogue is a complete snapshot with no relational queries, so a JSON file is enough and avoids an unnecessary database. No tokens, credentials or private progress are stored. |
| LS09 | 3 | SQLite queue (`SQLiteOpenHelper`) | Telemetry events (`pending_events`), bounded to 500 rows, read in ordered batches of 50 and deleted by id after upload. | Events are appended one by one from several threads and deleted individually, row-level operations a JSON file would have to rewrite completely. SQLite directly avoids adding Room's annotation processor for a single table. |
| LS10 | 3 | DataStore (Preferences) | Dark mode and automatic theme (per device); smart available time and smart difficulty history (per user id). | Small key-value data, asynchronous and transactional; per-user keys keep two accounts on the same phone from mixing their histories. |
| LS11 | 3 | Private files + serialized JSON outbox | Captured JPEGs in private files; their metadata, onboarding journeys, pending events and photo upload state in `noBackupFilesDir/lex_outbox_v1.json`, scoped by owner. | Photo bytes stay out of JSON and analytics; the outbox survives restarts and keeps each account's evidence separate. No passwords or tokens are stored. |
| LS12 | 3 | Local progress snapshots in the existing local store | Active quest progress (userId, questId, attemptId, currentStep, completedSteps, closed) saved on accept, step change, save and abandon; restored when the account is attached again. | Lets the user recover an unfinished quest after leaving the screen or recreating the ViewModel, reusing storage that already existed instead of adding a new one. |
| LS13 | 4 | Persistent local storage and synchronization metadata for Personal Quest History | **Flutter:** Uses Hive to persist personal quest history and the timestamp of the latest successful synchronization. **Kotlin:** `MissionHistoryStore` saves account-scoped JSON snapshots inside the application's private `noBackupFilesDir/mission_history` directory. These snapshots contain quest attempts, relevant catalogue information and synchronization metadata. File names are derived from account identifiers, and stored records are validated against the corresponding user account. | Personal quest history must remain accessible after application restarts and connectivity interruptions. JSON snapshots provide a lightweight persistence mechanism without introducing an unnecessary local relational database. Synchronization metadata allows the application to communicate how recent the stored information is, while account isolation prevents different users' histories from being mixed. |
| LS14 | 4 | DataStore (Preferences), account-scoped keys | Kotlin Social comfort (F55): `DataStoreSocialComfortStore` keeps the comfort level and the "Adapt my Smart Picks" choice under keys that include the user id. An unreadable file gives the defaults. Saving starts only after the account's values have been restored. | Two small values read on every sign-in: DataStore is asynchronous and transactional, and per-user keys keep two accounts on the same phone from mixing their settings. |
| LS15 | 4 | Private JPEG files and a persistent per-attempt evidence index | **Flutter:** `EvidenceStore` saves each photo as a JPEG file in the app's private documents folder (`evidence/<attemptId>/<proofId>.jpg`) plus a 320 px thumbnail, with a Hive index (`evidence_index`: relative paths, bytes, `savedAt`, `lastOpenedAt`). 50 MB budget: past it, the least recently opened photos are removed first, never those of the attempt on screen. Atomic writes (`.tmp`, flush, rename); the index entry is written only when both files are complete, and leftovers are cleaned when the store reopens. Paths are relative because iOS moves the app container on updates. Photos viewed online are saved automatically; "Guardar todas" saves the rest. Files and index are deleted on sign-out. **Kotlin:** `AttemptEvidenceRepository` uses the existing private JPEG files and stores the last successful remote photo metadata in `LexLocalStore` (`noBackupFilesDir/lex_outbox_v1.json`), scoped to the account and attempt. | A photo is a blob of hundreds of KB that is always read whole, so it belongs in a file, not in Hive or SQLite; the index answers "is it saved?" and "how much space is used?" without opening files. The gallery can rebuild the last known evidence after a restart, and account-scoped storage keeps evidence tied to its owner and attempt. |
| LS16 | 4 | Private JSON manifest with atomic writes | **Flutter:** Offline Pack (F56). `OfflinePackManifestStore` keeps only the ids of the selected quests in `offline_pack_manifest.json` in the app's documents folder, with the same JSON as Kotlin (`{"selectedQuestIds": [...]}`). Writes are atomic: the whole file is written to a `.tmp`, flushed and renamed over the old one. A missing or damaged file reads as an empty pack. Adding is idempotent; removing never deletes the cached catalogue or steps. Cleared on sign-out. **Kotlin:** `OfflinePackManager` writes the same manifest to a private file through a temporary file and an atomic move. | The manifest is a small list that is always read and written whole, so a plain file is simpler than a database. The quest content already lives in the cache, so storing only the ids avoids a second copy. The atomic write means a crash halfway keeps the previous selection instead of losing it. |
| LS17 | 3 (catch-up, delivered in 4) | Relational database (SQLite, `sqflite`) | **Flutter:** "Tus caminatas" in "Mis estadísticas". Table `step_log` (`attempt_id` primary key, `quest_id`, `category`, `steps`, `outcome`, `finished_at` with an index) gets one row each time a mission with the pedometer is completed or abandoned. The screen queries steps in the last 7 days, steps per category (`GROUP BY`) and the longest walk. A SQLite error never blocks completing or abandoning a mission. Cleared on sign-out. | The walk log grows with every quest and is queried by date and by category. SQL with an index answers that directly; a key-value store would have to load everything into memory and filter it by hand. |

# **Multi-threading strategies**

| ID | Sprint | Strategy | Where it was applied | Why it made sense |
|---|---|---|---|---|
| MT01 | 3 | Concurrent I/O with `Future.wait` | `QuestViewModel.load()`: the two independent repository reads run at the same time. | It runs at app start and on every reconnection; making the two requests one after the other was pure waiting time. |
| MT02 | 3 | Parallel connectivity check + single-flight | `ContextManager.snapshot()`: connectivity is checked in parallel, and concurrent callers share one in-flight context reading. | Every recommendation list fired several GPS requests at once; one shared reading is faster and uses less battery. |
| MT03 | 3 | Time limit on a shared operation | `LocationService.getCurrentPosition()` has a 10 s limit. | A shared GPS reading must never hang every caller waiting on it. |
| MT04 | 3 | Background isolate with `compute()` | `StatsViewModel.load()` runs `summarizeStats` (a pure function) on a separate isolate. | It is the only real CPU work in the app and grows with the user's history; on the main isolate it would block the frame that opens the screen. Network calls, small payload decoding, sensors and storage reads were deliberately left on the event loop because they are I/O or tiny. |
| MT05 | 3 | Coroutines tied to the ViewModel + `Dispatchers.IO` | Catalogue downloads and local file operations use `viewModelScope.launch` + `withContext(Dispatchers.IO)`; `StateFlow` exposes loading, success and error states to the UI. | Network and file work never block the UI thread and are cancelled with the ViewModel. |
| MT06 | 3 | WorkManager for deferrable, guaranteed work | `TelemetryUploadWorker` (`CoroutineWorker`) uploads the telemetry queue with a network constraint, exponential backoff and unique work; runs even if the user leaves the app and survives restarts. | Telemetry does not need to happen now, but it must eventually happen even if the app is closed, which is exactly what WorkManager is for. |
| MT07 | 3 | Supervised IO scope + `Mutex` for shared state | A dedicated `CoroutineScope(SupervisorJob() + Dispatchers.IO)` for telemetry; a `Mutex` in the Smart Picks cache and the Nominatim client; DataStore does its I/O on its own dispatcher. | A failing insert never cancels the others, concurrent coroutines can't corrupt the LRU map, and requests respect Nominatim's 1 request/second policy. |
| MT08 | 3 | Lifecycle-aware collection | Connectivity, battery and light sensor monitors are collected with `repeatOnLifecycle(STARTED)`. | They only run while the screen is visible, saving battery. |
| MT09 | 3 | Serialized local updates + background photo synchronization | Mutexes serialize onboarding changes and photo-progress updates; the local store synchronizes read-modify-write operations; a per-owner mutex serializes photo drains; WorkManager keeps one unique work chain per owner, constrained by network. | Capture callbacks, account restoration and background workers can overlap; synchronization keeps state consistent and avoids duplicate uploads. |
| MT10 | 3 | Parallel execution with structured concurrency | Context retrieval: location and current time run in parallel with `async` inside `coroutineScope`; weather starts only after a valid location; I/O on `Dispatchers.IO`. | Location and time are independent, so running them together reduces the time to get the full context; structured concurrency propagates cancellation and errors. |
| MT11 | 4 | Background processing for Personal Quest History searches, filters and chronological organization | **Flutter:** Uses a separate isolate through the `compute()` function to process searches and filters without blocking the main isolate. **Kotlin:** `MissionHistoryController` uses `Dispatchers.Default` to execute CPU-bound operations such as searching, filtering, sorting and monthly grouping outside the main UI thread. Network and local file operations use `Dispatchers.IO`. Text search implements a 300 ms debounce and cancellation of obsolete computations to prevent unnecessary work and outdated results. | As users accumulate quest attempts, processing their history becomes more computationally demanding. Moving this work away from the main UI thread prevents unnecessary interference with rendering and user interactions. Debouncing and cancellation reduce redundant computation when users rapidly modify their search queries. |
| MT12 | 4 | Concurrent retrieval of independent challenge lists | **Flutter:** `GroupChallengeRepository` loads "Mis retos" and "Retos disponibles" with `Future.wait`; each read catches its own failure, so one failed list never hides the other. **Kotlin:** `GroupChallengeLoader` uses `async` within `coroutineScope` to retrieve the user's joined challenges and other available challenges concurrently using an I/O dispatcher. The independent results are combined after both operations return. | The two challenge lists are independent network requests. Executing them concurrently avoids unnecessary sequential waiting, while independent result handling preserves useful information when one request fails. |
| MT13 | 4 | I/O and CPU work on separate dispatchers | Kotlin Social comfort (F55): `SocialComfortRepository` reads the history on `Dispatchers.IO` and classifies every attempt by social exposure on `Dispatchers.Default`; the ViewModel only receives the finished report through a `StateFlow`. A new request cancels the previous one. | The history grows with every quest the user plays. Keeping file/network reads and the classification off the main thread keeps the view responsive. |
| MT14 | 4 | Concurrent downloads with a limit + thumbnails on a background isolate | **Flutter:** I/O and CPU work use different tools. Downloads go through `DownloadPool`, a Future pool with a semaphore of at most 3 simultaneous downloads, shared by the grid and "Guardar todas"; the rest wait in order and pending work is cancelled when leaving the view. Thumbnails are generated with `Isolate.run` on the top-level `makeEvidenceThumbnail(Uint8List) → Uint8List` (package `image`: decode, EXIF orientation, resize to 320 px, re-encode). Measured with `evidence_measurement_test.dart` (PC, debug/JIT): a 1600×1200 (313 KB) thumbnail blocks the UI thread 326 ms on average when done there; with `Isolate.run` the UI is busy ~1 ms. "Guardar todas" with 9 photos and a simulated 400 ms network: 6650 ms with concurrency 1 vs 2238 ms with concurrency 3 (3.0×). **Kotlin:** Compose `produceState` collects changes from the evidence repository while a separate `LaunchedEffect` refreshes remote metadata online. File and image decoding work runs with `Dispatchers.IO`. | I/O doesn't need a thread (the event loop already overlaps requests); what must be controlled is how many go out at once, so a slow mobile network isn't split across N photos and the 5 s timeout isn't triggered for all of them. Decoding a JPEG is real CPU work, and many independent jobs in parallel fit `Isolate.run`, unlike `compute()` (one job over a copied object graph) or a persistent worker (small repeated jobs). |
| MT15 | 4 | Serialized manifest updates + bounded concurrent downloads without duplicates | **Flutter:** Offline Pack (F56). `OfflinePackManager` uses an async lock so manifest operations run one at a time and in order (Kotlin's `Mutex`), a semaphore that allows at most 3 downloads at once (Kotlin's `Semaphore(3)`), and a map of downloads in flight so asking twice for the same quest joins the running download. Everything is async I/O; no isolate, because validating a quest is checking a few strings per step, cheaper than spawning an isolate and copying the steps. **Kotlin:** `OfflinePackManager` uses `Mutex`, `Semaphore(3)`, `Dispatchers.IO` for the manifest file and `Dispatchers.Default` for validation. | Adding several quests quickly, or a reconnection while a download is running, would otherwise race on the manifest or fire duplicate requests. Limiting downloads to 3 keeps the network and the device responsive when the pack is large. |

# **Caching Strategies**

| ID | Sprint | Strategy | Where it was applied | Why it made sense |
|---|---|---|---|---|
| CA01 | 2, 3 | Network-first with cache fallback + write-through | Repositories: quest catalogue, user attempts, preferences, profile, quest steps and photo proofs are read from Supabase first, saved locally and served from the cache if the request fails. Writes (accept, progress, complete, abandon, rate, upload proof, update preferences/profile) update the cache only after the backend confirms. | The server stays the source of truth, but the app remains usable without a connection. Write-through means, for example, a quest accepted right before losing connection is still there after an offline restart. |
| CA02 | 2, 3 | In-memory cache-aside with TTL + persisted stale-if-error | Weather at the quest location: cache keyed by coordinates rounded to ~1 km with a 15-min TTL; since Sprint 3, the last reading is also persisted and used up to 6 h if the request fails. | Context snapshots run on every analytics event; without a cache each event would trigger a request. Weather changes fast, so it expires quickly. |
| CA03 | 3 | Cache-then-network for recommendations | Last non-empty recommendation list saved with its `batch_id`; shown offline as "Recomendaciones guardadas", filtering quests already skipped, started or completed. | Recommendations depend on the moment, so they are not cached for normal use, but offline the last list is better than nothing for "Empezar ya". |
| CA04 | 3 | Cache-first without expiry | Mission addresses from Nominatim, stored on the phone and checked before any request. | An address for fixed coordinates never changes, and Nominatim allows at most 1 request/second. |
| CA05 | 2 (catch-up, delivered in 3) | In-memory LRU cache | Nominatim addresses: 32 entries keyed by coordinates rounded to ~100 m. | Avoids repeated lookups for nearby positions and respects Nominatim's usage policy. |
| CA06 | 3 | Network-first with persistent snapshot | Quest catalogue saved as a private JSON snapshot after each successful download and replaced on the next one; manual refresh. | Keeps previously downloaded quests available offline and after restarts. |
| CA07 | 3 | Cache-first within a TTL, LRU eviction, stale-if-error | Smart Picks: a Decorator over the recommendation RPC caches the answer (quest ids and scores) keyed by all the request parameters; 16 entries, 10-min TTL, in memory only. | Repeated identical requests are served without a network call, while picks still expire quickly because they change with time and with what the user did. Not persisted, so a restart never shows outdated picks. |
| CA08 | 3 | In-memory LRU with TTL and stale-if-error | Open-Meteo weather context: up to 3 locations, coordinates rounded to 2 decimals, 10-min TTL; the last value is returned if the request fails. | Reduces repeated requests for the same location while keeping weather reasonably fresh. |
| CA09 | 4 | Personal Quest History caching and reuse of previously retrieved information | **Flutter:** Reuses cached personal quest history information during search and filter operations. **Kotlin:** `MissionHistoryRepository` implements a network-first strategy with persistent JSON snapshot fallback. Successful remote requests replace the previously stored snapshot, while failed requests or offline conditions reuse the latest valid saved information. `MissionHistoryController` retains the loaded snapshot in memory, allowing subsequent searches, filters and chronological organization without performing additional backend requests for each interaction. | Personal quest history should remain accessible during connectivity interruptions or backend failures. Reusing previously retrieved information avoids unnecessary network requests during search and filtering. The network-first strategy maintains Supabase as the primary source of truth while persistent and in-memory caching preserve availability and reduce redundant data retrieval. |
| CA10 | 4 | In-memory LRU keyed by a content fingerprint | Kotlin Social comfort (F55): `SocialComfortInsightsCache` keeps up to 8 computed insights, protected by a `Mutex`. The key is a fingerprint of the account, every attempt's id and status, and the exposure of every quest. | Opening the view again, or returning to it after a reconnection with the same history, skips the classification. Because the key changes whenever the history or the catalogue changes, a cache hit can never be stale. |
| CA11 | 4 | Three-level lookup with a byte-bounded in-memory LRU | **Flutter:** each thumbnail and photo is looked up in memory → disk (`EvidenceStore`) → network (private `quest-proofs` bucket through `NetworkGuard`), and what comes from a lower level is copied to the upper ones. `ByteLruCache` is bounded by bytes, not by count: 15 MB for thumbnails and 10 MB for full photos. It has no TTL because evidence is immutable (unique path, the bucket has no UPDATE policy), so entries are evicted only for space. Images are decoded with `cacheWidth` (`ResizeImage`) at cell size. Cleared on sign-out; debug counters per level (memory · disk · network · unavailable). **Kotlin:** `EvidenceThumbnails` keys each cached bitmap by image source and requested dimensions, counts decoded allocation bytes, and caps the cache at 8 MiB. | A thumbnail weighs ~25 KB and a photo uploaded from Kotlin can weigh several MB, so counting entries says nothing about memory used. Reopened previews reuse what is already in memory, and LRU eviction by bytes bounds the total memory. |
| CA12 | 4 | Prefetching (cache warming) into the existing cache | **Flutter:** Offline Pack (F56). When a quest is added, or pending quests are retried, its steps are fetched ahead of time with `QuestRepository.getSteps`, which stores them in the existing Hive + in-memory cache. No new cache and no second copy of the catalogue. A failed download never deletes what was already cached. **Kotlin:** `repository.refresh()` fetches the catalogue and steps together into the existing catalogue snapshot. | The other caches are filled when the user reads something. Here the user says in advance what they will need offline, so the content is loaded before the connection is lost. |
| CA13 | 3 (catch-up, delivered in 4) | Single-entry memoization of pure computations, invalidated by input | **Flutter:** "Probabilidad de que la termines" (`completionLikelihoodByCategory`) is recomputed only when the catalogue or attempts lists are replaced (identity key). "Mis estadísticas" keeps the last `StatsSummary` for the session, keyed by a fingerprint of attempts, catalogue and step totals; if it hasn't changed, `compute()` is not called. Both cleared on sign-out. | These results come from pure functions, so they can't go stale while the key is the same: no TTL is needed. Explore rebuilds often and no longer walks the whole history each time, and reopening the stats screen doesn't spawn an isolate when nothing changed. |


___________________________
## Julián Alemán

## Micro-optimization: Eliminating redundant manifest reads in the Offline Pack Manager

| | |
|---|---|
| **Component** | Offline Pack Management (F56) |
| **File changed** | `OfflinePackManager.kt` |
| **Method** | `readManifest()` |
| **Technique** | Elimination of redundant local storage reads |
| **Profiling tool** | Android Studio CPU Profiler |
| **Platform** | Kotlin / Android |
| **Headline result** | Recorded method calls: 8 to 6 (25% reduction) |
| **Related strategies** | LS16, MT15, CA12 |

---

### 1. Problem identification

During the development of the Offline Pack feature, I identified an opportunity to reduce unnecessary local storage operations within `OfflinePackManager.kt`.

The Offline Pack Manager uses a JSON manifest to maintain the identifiers of the quests selected by the user. This manifest is stored in the application's private storage, allowing the offline pack selection to remain available across application sessions.

The `readManifest()` method is responsible for retrieving this information.

During the initial profiling session, I observed multiple executions of this method. Some operations retrieved manifest information that had already been obtained during the same execution flow.

Before the optimization, an operation could read the manifest, process its contents, and subsequently invoke `readManifest()` again to retrieve information that was already available.

Depending on the execution path, retrieving the manifest can involve:

- Accessing the application's private storage.
- Reading the JSON file.
- Deserializing its contents.
- Creating an in-memory representation of the stored information.

Although the manifest is relatively small, these repeated operations introduce unnecessary work when the previously retrieved information remains valid.

The initial Android Studio CPU Profiler recording showed eight executions of `readManifest()`.

Based on this observation, I selected redundant manifest retrieval as the target of my micro-optimization.

---

### 2. Optimization strategy

#### Technique: Reuse of previously retrieved manifest information

The selected strategy consists of retrieving the manifest when necessary and reusing its information throughout the corresponding operation.

Before the optimization, different parts of an execution flow could independently invoke `readManifest()`.

After the optimization, subsequent processing can reuse the previously retrieved manifest instead of requesting the same information again, provided that it remains valid.

The optimization does not introduce a permanent global cache or replace the existing persistence mechanism. The JSON manifest remains the persistent representation of the offline pack selection.

#### Why I selected this strategy

- It directly addresses redundant operations identified during profiling.
- It avoids retrieving information that is already available.
- It reduces potential unnecessary storage access and JSON processing.
- It preserves the existing Offline Pack Manager architecture.
- It does not require additional dependencies.
- It avoids introducing a separate cache invalidation mechanism.
- Its effect can be evaluated through method execution counts.

The optimization is intentionally limited in scope. It does not modify the feature's user interface, the manifest format, or the existing responsibilities of the repository.

---

### 3. Implementation

The optimization was implemented in `OfflinePackManager.kt`.

#### Before

The original execution pattern could retrieve the manifest multiple times during related operations.

The following simplified example illustrates the original execution pattern:

```kotlin
val manifest = readManifest()

processManifest(manifest)

val currentManifest = readManifest()

processAdditionalInformation(currentManifest)
```

The first call retrieves the manifest and makes its information available to the operation.

The second call retrieves the information again, even when the existing representation remains valid.

#### After

The optimized execution pattern reuses the previously retrieved manifest:

```kotlin
val manifest = readManifest()

processManifest(manifest)

processAdditionalInformation(manifest)
```

Instead of invoking `readManifest()` again, the subsequent operation receives the information that has already been retrieved.

These fragments illustrate the optimization strategy rather than reproducing the exact production implementation.

#### Preservation of data consistency

The manifest represents mutable persistent information.

Adding or removing a quest modifies the offline pack selection. Reusing an outdated manifest after such a modification could introduce inconsistencies.

For this reason, the optimization focuses on reusing information within an execution flow where it remains valid.

The existing synchronization mechanism continues to coordinate protected manifest operations. When updated information is required, the application must use the corresponding updated representation.

The optimization therefore targets unnecessary reads while preserving the intended consistency guarantees of the feature.

#### Implementation references

- [Kotlin repository](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin)
- [Offline Pack feature branch](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin/tree/feature/offline-pack-manager)

---

### 4. Profiling methodology

#### Profiling tool

I used Android Studio CPU Profiler to analyze method execution within the Kotlin application.

The profiler provides information about executed methods, their invocation counts, and their associated execution times.

The analysis focused specifically on `readManifest()` because this method is directly related to the redundant operations targeted by the optimization.

#### Experimental recordings

Two profiling recordings were obtained:

| Version | Trace file |
|---|---|
| Before optimization | `cpu-art-20261127T184102.trace` |
| After optimization | `cpu-art-20261127T185508.trace` |

The first recording corresponds to the original implementation.

After identifying the repeated manifest retrieval pattern, I modified the implementation to reuse previously retrieved information.

The second recording corresponds to the implementation after introducing the optimization.

#### Evaluation process

1. Execute the original implementation.
2. Record method execution using Android Studio CPU Profiler.
3. Identify the repeated executions of `readManifest()`.
4. Modify the implementation to reuse previously retrieved information.
5. Execute the optimized implementation.
6. Obtain a second profiling recording.
7. Compare the recorded method invocation counts and execution times.

#### Evaluation metrics

| Metric | Purpose |
|---|---|
| Method invocation count | Determine whether fewer calls to `readManifest()` were recorded after the optimization. |
| Recorded execution time | Evaluate whether the reduction in calls was accompanied by a measurable temporal improvement. |

The method invocation count is the primary metric because the optimization specifically targets unnecessary repeated executions.

Execution time is a complementary metric that can be influenced by the experimental environment.

Equivalent workloads and recording conditions have not been established for both sessions. Therefore, the measurements are presented as an initial comparison.

---

### 5. Before and after comparison

#### 5.1 Method execution count

Before introducing the optimization, Android Studio CPU Profiler recorded eight calls to `readManifest()`.

After introducing the optimization, the second profiling session recorded six calls to the same method.

The difference between both recordings corresponds to two fewer method executions.

| Metric | Before | After | Observed change |
|---|---:|---:|---:|
| `readManifest()` calls | 8 | 6 | **-25%** |
| Relative invocation count | 100% | 75% | -25% |

The percentage reduction was calculated as follows:

```text
Reduction = ((Before - After) / Before) * 100

Reduction = ((8 - 6) / 8) * 100

Reduction = 25%
```

The second profiling recording therefore contained 25% fewer executions of `readManifest()`.

#### 5.2 Recorded execution time

The initial recording reported an execution time of 9.117 milliseconds associated with `readManifest()`.

The second recording reported an execution time of 13.754 milliseconds.

| Metric | Before | After | Observed change |
|---|---:|---:|---:|
| Recorded execution time | 9.117 ms | 13.754 ms | +50.86% |
| Absolute time difference | | | +4.637 ms |

The recorded execution time increased even though the number of method invocations decreased.

Consequently, the available profiling evidence does not demonstrate an improvement in execution latency.

#### 5.3 Profiling evidence

The following summaries describe the relevant information obtained from the profiling recordings.

**Before optimization**

```text
Trace: cpu-art-20261127T184102.trace

Component: OfflinePackManager
Method: readManifest()
Recorded calls: 8
Recorded execution time: 9.117 ms
```

**After optimization**

```text
Trace: cpu-art-20261127T185508.trace

Component: OfflinePackManager
Method: readManifest()
Recorded calls: 6
Recorded execution time: 13.754 ms
```

**Comparison**

```text
Recorded method calls: 8 -> 6
Absolute reduction: 2 calls
Relative reduction: 25%

Recorded execution time: 9.117 -> 13.754 ms
Absolute difference: +4.637 ms
Relative difference: +50.86%
```

These values summarize the relevant profiling measurements rather than representing complete raw profiler exports.

---

### 6. Results and analysis

The profiling comparison recorded fewer executions of `readManifest()` after introducing the optimization.

The main observations were:

- The original recording contained eight method invocations.
- The optimized recording contained six method invocations.
- The observed invocation count decreased by 25%.
- The recorded execution time increased by approximately 50.86%.

The reduction in recorded calls is consistent with the intended optimization strategy, which focuses on avoiding unnecessary manifest retrieval.

However, the increase in recorded execution time prevents concluding that the optimized implementation executes faster based on these recordings alone.

Possible sources of variability include operating system thread scheduling, background processes, differences in application state, differences in user interactions, local storage access conditions, and profiling overhead.

These factors were not independently measured during the experiment.

#### Practical meaning

The offline pack manifest is intentionally lightweight. Consequently, the cost of retrieving it once may be relatively small.

Nevertheless, repeatedly retrieving information that is already available introduces unnecessary work.

The optimization addresses this issue by allowing operations to reuse valid manifest information rather than independently requesting it again.

The expected technical benefits include fewer redundant method executions, reduced potential local storage access, and reduced repeated JSON processing.

These benefits are relevant in mobile applications, where storage operations and computational resources should be managed efficiently.

The profiling results provide preliminary evidence consistent with reduced redundant work. They do not establish a reduction in total application CPU usage, memory consumption, or energy consumption.

---

### 7. Conclusion

The micro-optimization targets redundant manifest retrieval within the Offline Pack Manager.

By reusing previously retrieved information when it remains valid, the implementation avoids unnecessary repeated calls to `readManifest()` while maintaining the existing persistence and synchronization architecture.

The profiling comparison recorded a reduction from eight to six method invocations, representing a **25% reduction in observed method calls**.

However, the recorded execution time increased from 9.117 ms to 13.754 ms.

Therefore, the strongest available result is the reduction in observed method executions rather than a demonstrated improvement in execution latency.

#### Limitations

- Only one before-and-after comparison is currently reported.
- Equivalent workloads have not been established for both recordings.
- Recorded execution time did not improve.
- Physical disk access operations were not independently counted.
- Memory consumption was not directly measured.
- Battery and energy consumption were not evaluated.
- Total application CPU usage was not independently measured.

Further profiling should repeat the same sequence of interactions using equivalent application states, build configurations, devices, and recording durations.

Multiple recordings would allow the team to determine whether eliminating redundant manifest retrieval produces a consistent performance improvement.

The reported 25% reduction applies exclusively to the observed method invocation count and must not be interpreted as a 25% improvement in overall application performance.

---

## New Feature: Offline Quest Pack Management (F56)

| | |
|---|---|
| **Feature ID** | F56 |
| **Platform** | Kotlin / Android |
| **Main component** | `OfflinePackManager.kt` |
| **New view** | Offline Pack Management |
| **Local storage strategy** | LS16 - Private JSON manifest with atomic writes |
| **Multithreading strategy** | MT15 - Serialized manifest updates and bounded concurrent downloads |
| **Caching strategy** | CA12 - Prefetching into the existing cache |

### 1. Feature description

During Sprint 4, I worked on the Kotlin implementation of the Offline Quest Pack Management feature.

The feature allows users to select quests and prepare their associated information before entering situations where internet connectivity may be limited or unavailable.

The implementation combines persistent local storage, caching, asynchronous execution, and concurrency management.

A dedicated Offline Pack Management screen was introduced to allow users to interact with the feature directly from the application.

The feature was designed following shared functional requirements between the Kotlin and Flutter applications. My individual responsibility focused on the Kotlin implementation.

---

### 2. Problem and motivation

Sidequests encourages university students to discover activities outside their usual routines.

Some activities may require users to visit locations where mobile connectivity is unstable or unavailable.

If the application depends exclusively on remote services, users may encounter difficulties accessing quest descriptions, instructions, or other relevant information after losing connectivity.

The Offline Pack feature addresses this problem by allowing users to prepare selected quests in advance.

Instead of requiring users to retrieve all the necessary information when they arrive at a particular location, the application can reuse information that was previously downloaded and stored locally.

This reduces connectivity-related friction and supports the original value proposition of making activities easier to discover and execute.

---

### 3. Software architecture

The implementation separates the user's offline pack selection from the actual cached quest information.

The `OfflinePackManager` coordinates the operations associated with the offline pack.

The dedicated screen provides the interface through which users interact with the feature, while the ViewModel connects user interactions with the application state and business logic.

When a user selects a quest, the corresponding identifier is maintained in the local manifest.

The repository is responsible for retrieving quest information and associated steps from the backend. This information is maintained through the existing catalogue cache.

The Offline Pack Manager can subsequently validate whether the required information is available.

| Component | Responsibility |
|---|---|
| Offline Pack Management screen | Provides the interface for managing selected quests. |
| ViewModel | Connects user interactions with application state and business logic. |
| `OfflinePackManager` | Coordinates manifest operations, content preparation, and validation. |
| JSON manifest | Persists the identifiers of selected quests. |
| Repository | Retrieves quest information and associated steps. |
| Catalogue cache | Maintains previously retrieved quest content. |
| Supabase | Provides remote quest information. |

This separation avoids maintaining an additional independent copy of the complete quest catalogue.

---

### 4. Local storage strategy - LS16

#### Private JSON manifest with atomic writes

The Offline Pack feature uses a lightweight JSON manifest stored in the application's private local storage.

The manifest contains the identifiers of the quests selected by the user.

The following example illustrates the information represented by the manifest:

```json
{
  "selectedQuestIds": [
    "quest-1",
    "quest-2",
    "quest-3"
  ]
}
```

The identifiers in this example are illustrative.

The manifest does not contain the complete quest descriptions, steps, or other catalogue information. This information is already maintained through the existing catalogue cache.

#### Why JSON was selected

The offline pack selection consists of a relatively small collection of identifiers.

A JSON file is appropriate for this use case because the selection can be represented as a lightweight structure that is normally retrieved and updated as a complete unit.

Introducing an additional relational database would increase implementation complexity without providing a clear benefit for this particular data structure.

#### Atomic writes

The Kotlin implementation uses a temporary file followed by an atomic move to persist manifest updates.

When the offline pack selection changes, the updated information is serialized into JSON and written to a temporary file.

After the temporary file has been written, it replaces the existing manifest through an atomic move.

This strategy reduces the risk of leaving a partially written manifest if the application is interrupted during a storage operation.

The existing manifest remains the persistent representation until the replacement operation takes place.

#### Benefits

- The offline pack selection remains available across application sessions.
- The manifest can be accessed without an internet connection.
- Quest content is not unnecessarily duplicated.
- Atomic replacement reduces the risk of partially written information.
- Kotlin and Flutter can maintain equivalent data representations.

---

### 5. Multithreading strategy - MT15

#### Serialized manifest updates and bounded concurrent downloads

The Offline Pack Manager performs operations that may involve local storage access, network communication, and computational validation.

Executing all these operations on the main thread could affect application responsiveness.

Additionally, multiple offline pack operations may overlap, creating potential consistency problems when they access or modify the same manifest.

The Kotlin implementation uses coroutine-based concurrency mechanisms to address these requirements.

| Mechanism | Purpose |
|---|---|
| `Mutex` | Serializes protected manifest operations. |
| `Semaphore(3)` | Limits concurrent download operations to three. |
| `Dispatchers.IO` | Executes manifest file operations outside the main thread. |
| `Dispatchers.Default` | Executes computational validation outside the main thread. |

#### Mutex

A coroutine `Mutex` is used to coordinate protected operations involving manifest information.

Consider a scenario where two operations attempt to modify the offline pack selection concurrently.

Without synchronization, both operations could retrieve the same initial manifest, apply different modifications, and subsequently overwrite each other's changes.

For example, one operation could add a quest while another operation removes a different quest. If both operations independently persist their results using the same initial state, one modification could be lost.

The mutex prevents protected operations from executing their critical sections simultaneously.

When an operation acquires the mutex, it can perform the corresponding protected manifest processing. Other operations requiring the same mutex must wait until it becomes available.

This reduces the risk of inconsistent updates and lost modifications.

#### Semaphore

The implementation uses `Semaphore(3)` to control the number of concurrent download operations.

A semaphore provides a limited number of permits that concurrent operations must acquire before proceeding.

In this implementation, up to three download operations can execute concurrently.

If additional operations are requested while all three permits are occupied, those operations must wait until a permit becomes available.

For example, if a user requests the preparation of five quests, three download operations can proceed concurrently while the remaining two wait.

As an active operation finishes and releases its permit, another waiting operation can begin.

This strategy avoids unrestricted concurrency while still allowing independent operations to overlap.

#### Dispatchers.IO

Manifest file operations are executed using `Dispatchers.IO`.

Reading and writing persistent files may require waiting for the operating system and storage subsystem.

Moving these operations away from the main thread reduces the risk of blocking the user interface.

The following simplified example illustrates the dispatcher strategy:

```kotlin
withContext(Dispatchers.IO) {
    // Read or write the offline pack manifest
}
```

#### Dispatchers.Default

Computational validation is performed using `Dispatchers.Default`.

Unlike file access, validation primarily involves processing information and determining whether the required quest content is available.

Using `Dispatchers.Default` separates this computational work from the main UI thread.

```kotlin
withContext(Dispatchers.Default) {
    // Validate the available quest content
}
```

These examples illustrate the dispatcher responsibilities rather than reproducing the complete production methods.

#### Why this strategy was selected

The combination of mutex-based synchronization, bounded concurrency, and appropriate coroutine dispatchers addresses different requirements of the feature.

The mutex protects shared persistent information.

The semaphore limits the number of simultaneous download operations.

The dispatchers separate storage and computational operations from the main UI thread.

Together, these mechanisms support application responsiveness, controlled resource usage, and consistent manifest management.

---

### 6. Caching strategy - CA12

#### Prefetching into the existing catalogue cache

The Offline Pack feature uses a prefetching strategy, also known as cache warming.

Prefetching consists of retrieving information before the user needs to access it.

This differs from a reactive caching strategy, where information is initially retrieved in response to a direct request and is subsequently cached for future use.

In the Offline Pack feature, the user explicitly selects quests that may be required later.

The application can prepare the corresponding information while internet connectivity is available.

#### Implementation

The Kotlin implementation uses `repository.refresh()` to retrieve catalogue information and quest steps through the existing repository infrastructure.

The retrieved information is maintained in the existing catalogue snapshot.

The Offline Pack Manager does not introduce a separate cache containing complete copies of the selected quests.

Instead, it maintains the selected quest identifiers through the manifest and relies on the existing catalogue cache for the actual quest content.

The preparation process works as follows:

1. The user selects a quest through the Offline Pack Management screen.
2. The Offline Pack Manager coordinates the corresponding operation.
3. The repository refreshes the catalogue information and quest steps.
4. The retrieved information is maintained through the existing catalogue snapshot.
5. The Offline Pack Manager validates whether the required information is available.
6. Previously prepared content can subsequently be reused when connectivity is unavailable.

#### Separation between selection and cached content

| Component | Information maintained |
|---|---|
| Offline pack manifest | Identifiers of the quests selected by the user. |
| Catalogue snapshot | Quest information and associated steps. |

The separation is important because the manifest and catalogue cache have different responsibilities.

The manifest identifies the user's selected offline pack.

The catalogue cache maintains the actual information required by different application functionalities.

Removing a quest from the offline pack selection should not require removing its information from the shared catalogue cache, since other components may still depend on that information.

#### Why this strategy was selected

- Users can prepare content before losing connectivity.
- The existing catalogue cache can be reused.
- The implementation avoids unnecessary data duplication.
- Previously retrieved information can remain available locally.
- The strategy complements the existing eventual connectivity architecture.

---

### 7. New view - Offline Pack Management

A dedicated Offline Pack Management screen was introduced as part of the feature.

The screen is accessible from the Profile section of the application.

Instead of placing all offline pack management functionality directly within the Profile screen, the implementation provides a separate view dedicated to this responsibility.

#### User interaction flow

The user first navigates to the Profile section and selects the option associated with offline pack management.

The application opens the dedicated Offline Pack Management screen, where the user can manage the quests included in the offline pack.

When a quest is selected, the corresponding operation is coordinated by the ViewModel and the Offline Pack Manager.

The manager maintains the selection and coordinates the preparation of the required quest information.

The interface communicates the corresponding application state so that the user can understand whether the content is available or requires additional preparation.

When the user removes a quest, the selection is updated through the manifest management logic.

The dedicated screen therefore provides a centralized interface for managing offline content without introducing additional complexity into the Profile screen.

#### Functional responsibilities

- Provide access to offline pack management.
- Allow users to manage their selected quests.
- Display information associated with the offline pack state.
- Communicate the state of content preparation.
- Connect user interactions with the corresponding application logic.

The screen follows the shared functional requirements established for the Kotlin and Flutter implementations.

---

### 8. Eventual connectivity management

The Offline Pack feature reduces the application's dependency on continuous internet connectivity.

When connectivity is available, the repository can retrieve the information required by selected quests.

The corresponding information is maintained through the existing catalogue cache.

If connectivity becomes unavailable, the application can reuse previously prepared content instead of requiring another remote request.

The manifest remains accessible through persistent local storage independently of the current network connection.

However, selecting a quest does not automatically guarantee that every piece of required information is available offline. Content must be successfully prepared and validated.

| Scenario | Expected behavior |
|---|---|
| User selects a quest while online | The selection is persisted and the required information can be prepared. |
| Connectivity becomes unavailable | Previously prepared information can remain accessible. |
| Application is restarted | The persistent offline pack selection can be restored. |
| Required content is not available locally | The quest requires additional preparation before it can be considered available offline. |
| Connectivity becomes available again | Required remote information can be retrieved when the corresponding operation is executed. |
| A quest is removed from the offline pack | The manifest is updated without unnecessarily duplicating or deleting shared catalogue information. |

This strategy improves content availability without claiming that every functionality of Sidequests operates completely offline.

---

### 9. Cross-platform implementation

The Offline Pack feature was designed to maintain functional consistency between the Kotlin and Flutter applications.

Both implementations follow equivalent functional requirements and maintain a separation between offline pack selection and cached quest content.

Although Kotlin and Flutter use different programming models and concurrency mechanisms, the expected user experience remains consistent.

My individual contribution focused on the Kotlin implementation, including local storage, concurrency management, caching integration, application state, and the dedicated view.

---

### 10. Functional validation

The following scenarios define the validation criteria for the Offline Pack feature.

| Scenario | Expected result |
|---|---|
| Open the feature from Profile | The dedicated Offline Pack Management screen is displayed. |
| Select a quest | The corresponding identifier is maintained in the manifest. |
| Remove a quest | The persistent selection is updated. |
| Restart the application | The previously persisted selection can be restored. |
| Prepare content while online | Required quest information is retrieved through the repository. |
| Access prepared content without connectivity | Previously stored information can be reused. |
| Execute overlapping manifest operations | Protected updates are serialized. |
| Request multiple downloads | No more than three download operations execute concurrently. |
| Execute manifest file operations | File access is performed using `Dispatchers.IO`. |
| Validate available quest information | Computational validation is performed using `Dispatchers.Default`. |
| Execute the optimized manifest operation | Previously retrieved information is reused when it remains valid. |

These scenarios represent expected functional behavior and validation criteria rather than a report of independently verified successful test executions.

---

### 11. Relationship with the value proposition

The Offline Pack feature strengthens the original value proposition of Sidequests by reducing connectivity-related friction.

University students can prepare activities before visiting locations where mobile connectivity may be unreliable.

This complements the recommendation system by improving the availability of information required to execute selected activities.

The feature also supports efficient resource management through the reuse of existing cached information, lightweight persistent storage, controlled concurrency, and the elimination of redundant manifest operations.

Additional user studies would be required to determine whether these technical improvements lead to higher quest completion rates or sustained engagement.

---

## Business Question 8 - Recommendation Diversity

| | |
|---|---|
| **Business Question** | BQ8 |
| **Type** | Type 3 - Feature Analysis |
| **Component** | Recommendation system and analytics |
| **Objective** | Evaluate the relationship between recommendation diversity and continued user engagement |
| **Analytics identifier** | `BQ8_EXPERIENCED` |

### 1. Problem and motivation

One of the main objectives of Sidequests is to encourage university students to discover activities outside their usual routines.

The recommendation system supports this objective by providing activities adapted to user preferences and contextual information.

However, personalization may also introduce repetitive recommendation patterns if the system continuously prioritizes similar categories or activities.

A recommendation system that provides relevant but highly repetitive content could limit the opportunities users have to discover different experiences.

BQ8 focuses on evaluating whether recommendation diversity is associated with continued user engagement.

The objective is to provide information that can help the development team understand whether the recommendation strategy supports both personalization and exploration.

---

### 2. Business value

The results of BQ8 can support decisions regarding the recommendation algorithm.

If users exposed to more diverse recommendations demonstrate higher continued engagement, the team could investigate whether increasing recommendation diversity would improve the discovery experience.

If no clear relationship is observed, the team could investigate other factors, including activity relevance, difficulty, availability, and user preferences.

The business question supports the following decisions:

- Evaluate whether recommendation patterns are excessively repetitive.
- Identify opportunities to improve recommendation diversity.
- Analyze the relationship between recommendation diversity and continued engagement.
- Maintain an appropriate balance between personalization and exploration.
- Support future modifications to the recommendation algorithm.

---

### 3. Technical approach

BQ8 uses the existing Sidequests analytics infrastructure.

Relevant application information is maintained in the backend and processed through the analytics pipeline.

The processing workflow begins with the information associated with the recommendation system and user activity.

This information is maintained in the Supabase PostgreSQL database.

The corresponding BQ8 analytics query processes the available information according to the business question's analysis criteria.

The analytics pipeline coordinates the execution of the query and makes the calculated results available for interpretation through the analytics dashboard.

This approach separates business analytics processing from the mobile application interface.

| Component | Responsibility |
|---|---|
| Kotlin application | Provides the user-facing recommendation functionality. |
| Supabase PostgreSQL | Maintains relevant application information. |
| BQ8 analytics query | Processes the information according to the business question logic. |
| Analytics pipeline | Coordinates business question execution. |
| Analytics dashboard | Provides access to the calculated results. |

#### Implementation references

- [Kotlin repository](https://github.com/Moviles-SEC-2-G25/Sidequests-Kotlin)
- [Analytics repository](https://github.com/Moviles-SEC-2-G25/Sidequests-Analytics)

---

### 4. Results and interpretation

The interpretation of BQ8 depends on the amount of available information and the number of users who satisfy the corresponding analysis criteria.

A limited number of eligible users may prevent identifying representative patterns.

Additionally, an observed relationship between recommendation diversity and continued engagement should not automatically be interpreted as evidence of causation.

Other factors, including user preferences, previous application usage, quest availability, and contextual information, may influence engagement.

No quantitative BQ8 result is reported in this section because the corresponding numerical output has not been verified.

The business question provides a mechanism for evaluating recommendation diversity as more application information becomes available.

---

### 5. Relationship with the value proposition

BQ8 is directly related to the original objective of helping university students break out of repetitive routines.

Providing diverse and relevant recommendations may encourage users to discover activities outside their familiar categories.

The analysis can help the team understand whether the recommendation system maintains an appropriate balance between relevance and exploration.

This supports future data-driven decisions regarding the application's recommendation strategy.

---

## Individual contribution summary

During Sprint 4, my contribution focused on the Kotlin implementation of Offline Quest Pack Management, the analysis of recommendation diversity through BQ8, and a micro-optimization targeting redundant manifest reads.

The Offline Pack feature introduces a dedicated management screen and combines three mobile development strategies:

| Strategy | Implementation |
|---|---|
| Local storage - LS16 | Private JSON manifest with atomic writes. |
| Multithreading - MT15 | Mutex-based synchronization, bounded concurrency using `Semaphore(3)`, and coroutine dispatchers. |
| Caching - CA12 | Prefetching into the existing catalogue snapshot. |

The implementation separates offline pack selection from cached quest content, allowing the application to reuse its existing repository and catalogue infrastructure.

The feature also contributes to eventual connectivity management by allowing previously prepared information to remain accessible under limited connectivity conditions.

The micro-optimization focuses on reusing previously retrieved manifest information to avoid unnecessary repeated calls to `readManifest()`.

Android Studio CPU Profiler recordings showed a reduction from eight to six method invocations, representing a 25% reduction in observed calls.

The recorded execution time increased, so an improvement in execution latency has not been demonstrated.

Finally, BQ8 provides an analytics mechanism for evaluating the relationship between recommendation diversity and continued engagement.

Together, these contributions address content availability, application resource management, and data-driven evaluation of the recommendation system while supporting the original value proposition of Sidequests.
_____
# ethics video
https://www.youtube.com/watch?v=oXaCINTfyNE
____
