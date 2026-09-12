## **1. Value Proposition**

Sidequests helps university students break out of repetitive routines by transforming their available free time into small, personalized and easy-to-start activities.
The application reduces the effort normally required to discover, compare and organize something new by recommending a small set of Side-Quests according to factors such as the user's available time, interests, location, budget, preferred difficulty, social interaction preferences and previous interactions.
> **For university students who want more variety in their free time but are held back by planning effort, choice overload, limited time, or social friction, Sidequests transforms available moments into small personalized challenges adapted to the user's interests and current context, making trying something new easier than planning it independently.**

### What makes Sidequests different?

Unlike alternatives such as social media, Google, maps, event platforms or asking friends, Sidequests is not primarily designed for users to search through many possible activities. Instead, it reduces planning and decision-making effort by proactively presenting a small number of relevant and actionable Side-Quests.
Its main differentiators are:
- Context-aware recommendations based on the user's current situation.
- A reduced number of recommendations to avoid choice overload.
- Low planning effort and easy-to-start activities.
- Personalization based on previous accepted, skipped and completed quests.
- Recommendations designed around short and unpredictable periods of free time.

## **2.  UI/UX design**
### **2.1. Colour Palette**

The Sidequests color palette combines indigo, amber and teal to communicate exploration, spontaneity and discovery. Indigo acts as the primary brand color because it balances the imaginative and adventurous identity associated with the concept of a “side quest” with the trust required from a frequently used mobile application. Amber is used selectively to highlight spontaneous actions, recommendations and rewarding interactions, while teal supports activity categories and discovery-related functionality. Neutral backgrounds and dark typography maintain visual clarity and prevent the interface from becoming overly game-like, allowing the experience to remain modern, accessible and easy to navigate.

<table>
  <tr>
    <th>Color</th>
    <th>Preview</th>
    <th>HEX</th>
    <th>Suggested Role</th>
  </tr>
  <tr>
    <td><b>Explorer Indigo</b></td>
    <td><img width="197" height="110" alt="image" src="https://github.com/user-attachments/assets/ea933977-36db-4448-9471-e3728985b65c" /></td>
    <td><code>#5B4BDB</code></td>
    <td>Primary actions, navigation, and brand identity</td>
  </tr>
  <tr>
    <td><b>Quest Amber</b></td>
    <td><img width="160" height="92" alt="image" src="https://github.com/user-attachments/assets/6a0c5bfb-fe26-467c-8808-85e6c0de38df" /></td>
    <td><code>#FFB347</code></td>
    <td>Highlights, rewards, and recommendations</td>
  </tr>
  <tr>
    <td><b>Discovery Teal</b></td>
    <td><img width="146" height="85" alt="image" src="https://github.com/user-attachments/assets/aa95e14d-b185-4f47-a75d-cbbb8e3a1810" /></td>
    <td><code>#2AB7A9</code></td>
    <td>Categories, filters, and secondary actions</td>
  </tr>
</table>


### **2.2. Fonts**
For a 'sidequests'mobile app targeting young people and focused on minimizing cognitive load, the typography must balance a modern, engaging personality with extreme legibility. A dual-font strategy works best: a character-rich font for headings to sell the "quest" vibe, and a highly legible workhorse font for the UI body components.
| Style | Heading Font (Personality) | Body Font (Usability) | Vibe & UI Impact |
|---|---|---|---|
| **Friendly & Approachable** | Outfit | DM Sans | Outfit is geometric and round, making the app feel like a friendly companion rather than a demanding task manager. DM Sans is warm yet highly scannable. |

#### **UI/UX Design Reasoning**

* **Mitigating Choice Overload (Cognitive Load):** The app's core value is reducing the effort of planning. Complex or decorative fonts require more cognitive processing to read. Workhorse sans-serifs DM Sans have tall x-heights and open counters, making them instantly scannable when users are quickly glancing at their phone between classes.

* **Appealing to Gen Z:** Traditional serifs can feel academic, formal, or like a textbook, which exactly what young people are trying to escape during their free time. Modern geometric sans-serifs feel fresh, dynamic, and align with the design language of different tools.

* **Designing for Short Bursts:** Because users are interacting with Sidequests during "short and unpredictable periods," the typographic hierarchy must be aggressive. Using a bolder, slightly wider font for headings (like a quest title: "Explore the Botanical Garden") instantly separates the actionable core from the metadata (time, distance, budget) set in a neutral body font.

* **Accessibility in Changing Contexts:** Students will use the app outdoors in bright sunlight or at night in a dorm room. High-legibility UI fonts ensure the text remains readable across different screen brightness levels, contrast states (Dark Mode vs. Light Mode), and physical environments.


### **2.3. Icons and Images**
#### **Icon System**

Sidequests uses **Lucide** as its single icon library, applied in outline style with a
uniform 2px stroke. Using one library across the whole product guarantees consistent
weight, corner radius and optical size, which supports Nielsen's heuristic of
*consistency and standards*. Emoji were deliberately avoided: they are rendered by the
operating system and therefore change appearance between Android, iOS and web, which
would break visual consistency across the fragmented mobile ecosystem.

| Property | Specification |
|---|---|
| Library | Lucide (ISC License) |
| Style | Outline, 2px stroke, rounded caps |
| Sizes | 24px (bottom navigation, primary actions) · 20px (inline actions, category tags) · 16px (metadata such as time, distance, budget) |
| Default colour | Neutral grey `#8A8AA3` |
| Active / selected | Explorer Indigo `#5B4BDB` |
| Category icons | Discovery Teal `#2AB7A9` |
| Reward & highlight icons | Quest Amber `#FFB347` |
| Minimum touch target | 48 × 48 dp |

#### **Navigation Icons**

| Icon | Lucide name | Destination | Meaning |
|---|---|---|---|
| Compass | `compass` | Explore | Discovery and orientation — finding something new |
| Lightning bolt | `zap` | Quest | Immediate, energetic action in progress |
| Person | `user-round` | Profile | Personal space, preferences and progress |

Each destination pairs the icon with an uppercase text label and a coloured dot
indicator for the active tab. Icons are never used alone in navigation: the label
supports *recognition rather than recall* and removes any ambiguity about what each
section contains.

#### **Action Icons**

| Icon | Lucide name | Where it is used | Meaning |
|---|---|---|---|
| Left arrow | `arrow-left` | Quest detail, active quest | Return to the previous screen |
| Right arrow | `arrow-right` | Continue, Accept Quest, Complete This Step | Move forward in a linear flow |
| Cross | `x` | Exit button on the active quest | Abandon the quest (escape route) |
| Check | `check` | Completed steps, completed quests | Task successfully finished |
| Pencil | `square-pen` | Preferences section | Edit saved preferences |
| Sliders | `sliders-horizontal` | Explore | Refine recommendations by time, place or interest |
| Sparkle | `sparkles` | Quest cards | Marks a newly recommended quest |

#### **Quest Metadata Icons**

These 16px icons appear next to the information a user needs before accepting a quest.
They reduce the amount of text in each card, which is essential because the app is used
in short, unpredictable moments.

| Icon | Lucide name | Represents |
|---|---|---|
| Clock | `clock` | Estimated duration |
| Map pin | `map-pin` | Location or distance |
| Wallet | `wallet` | Estimated cost |
| Gauge | `gauge` | Difficulty level |
| Users | `users` | Level of social interaction |

#### **Category Icons**

The seven interest categories defined in the Profile each have a dedicated icon in
Discovery Teal. The same icon is reused in the onboarding preference selector, in the
filter chips and in the quest cards, so that users learn each symbol once and recognise
it everywhere.

| Category | Lucide name |
|---|---|
| Outdoors | `trees` |
| Food | `utensils` |
| Art | `palette` |
| Learning | `book-open` |
| Social | `users` |
| Movement | `footprints` |
| Mindfulness | `leaf` |

#### **Reward Icons**

Badges use Quest Amber to signal achievement. Unlocked badges are shown in full colour
with a check mark; locked badges are displayed at reduced opacity with a `lock` icon,
so progress remains visible without being confused with an available reward.

| Badge | Lucide name |
|---|---|
| First Quest | `zap` |
| Explorer | `compass` |
| Foodie | `utensils` |
| Art Lover | `palette` |
| 7-Day Streak | `flame` |
| Bookworm | `book-open` |

#### **Images**

| Image type | Format | Usage |
|---|---|---|
| Quest cover | 16:9, rounded corners 16px | Header of the quest detail screen |
| Category thumbnail | 1:1, 48px | Quest cards in Explore |
| User avatar | 1:1, circular, 56px | Profile header |
| Badge illustration | 1:1, 40px inside a card | Achievements grid |
| Empty state illustration | Flat vector, single accent colour | No quests available, no connection |

When a quest has no associated photograph, the card falls back to a solid placeholder
built from the category colour and its icon. This keeps the layout stable and avoids
broken or inconsistent visuals, which is especially relevant for content that may be
loaded over a slow mobile connection.

#### **Design Rationale**

* **Consistency and standards.** A single icon library with fixed sizes and stroke
  weight prevents the visual noise that appears when symbols come from different
  sources.
* **Familiar real-world mapping.** Every symbol reuses an established convention — a
  clock for time, a pin for place, a wallet for cost — so its meaning is understood
  without explanation.
* **Recognition rather than recall.** Categories and badges always use the same icon in
  every screen, so users identify them at a glance instead of reading labels again.
* **Aesthetic and minimalist design.** Icons replace repeated text labels in dense
  areas such as quest metadata, keeping cards scannable and reducing cognitive load,
  which is the core promise of the product.
* **Accessibility.** All icons meet a minimum 4.5:1 contrast ratio against their
  background, have a 48 × 48 dp touch target, and expose a text description to screen
  readers. Critical actions always combine icon and text label.

> Icons: Lucide (https://lucide.dev), ISC License.



### **2.4. UI Prototype**
<img src="https://github.com/user-attachments/assets/f66c63e0-ff9e-4470-83fb-0ac099b065fd" width="180">
  <img src="https://github.com/user-attachments/assets/5615c9e5-31b8-4701-a71f-291105844938" width="180">
  <img src="https://github.com/user-attachments/assets/0cb6216b-75c5-4c2a-bfec-62e400b29368" width="180">
  <img src="https://github.com/user-attachments/assets/c3d57dc1-65d8-4264-805e-19d3ab90360d" width="180">

https://beaver-undo-90237796.figma.site/
### **2.5. Navigational Patterns**

We chose a **persistent bottom tab bar** as the primary navigational pattern, consisting of three core destinations: **Explore, Quest, and Profile**.

This decision reflects the app’s central user journey. **Explore** helps users discover activities that match their available time, location, and interests; **Quest** provides immediate access to the activity currently in progress; and **Profile** brings together personal preferences, achievements, completed quests, and settings. Since these are the three main reasons for opening the app, keeping them permanently visible avoids hiding essential functions inside a hamburger menu or navigation drawer.

The bottom tab bar also follows familiar mobile conventions on both iOS and Android, making the interface immediately understandable without additional onboarding. Each destination combines a recognizable icon with a short uppercase label, while a coloured indicator identifies the active section. This constant feedback helps users understand where they are and move between the app’s main areas in **one tap**.

The overall navigation is intentionally **flat and shallow**, while still supporting contextual drill-down where necessary. From **Explore**, users can filter recommendations by time, location, or interest; these controls refine the current content rather than acting as separate navigation destinations. Selecting a quest card opens its detail view, where users can review its duration, estimated cost, location, difficulty, and required steps before accepting it. A back arrow returns them to discovery, while the bottom tab bar remains available throughout the flow.

After a quest is accepted, navigation becomes **task-focused and progressive**. The Quest screen presents the activity as a sequence of numbered steps, highlights the current step, and displays progress at the top. A prominent **“Complete This Step”** button guides users forward, while **Back** and **Exit** provide clear escape routes. This reduces cognitive load by showing only the information needed at each stage.

The prototype also uses a short, linear onboarding flow before the main navigation appears. Users move through four preference-setting steps using **Continue**, with the option to **skip setup** and explore freely. This pattern gathers information for personalised recommendations without preventing users from reaching the main experience.

Overall, the navigational structure maps directly to the user’s journey: **discover an activity (Explore), complete it step by step (Quest), and review or manage personal progress (Profile)**. This one-to-one relationship between user intent and navigation destination keeps the app predictable, efficient, and easy to learn.
