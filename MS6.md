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
### **2.4. UI Prototype**

<img width="920" height="1600" alt="WhatsApp Image 2026-09-14 at 10 05 15 PM" src="https://github.com/user-attachments/assets/f66c63e0-ff9e-4470-83fb-0ac099b065fd" />
<img width="880" height="1600" alt="WhatsApp Image 2026-09-13 at 10 05 15 PM" src="https://github.com/user-attachments/assets/5615c9e5-31b8-4701-a71f-291105844938" />
<img width="903" height="1600" alt="WhatsApp Image 2026-09-12 at 10 05 14 PM" src="https://github.com/user-attachments/assets/0cb6216b-75c5-4c2a-bfec-62e400b29368" />
<img width="688" height="1499" alt="WhatsApp Image 2026-09-11 at 10 05 14 PM" src="https://github.com/user-attachments/assets/c3d57dc1-65d8-4264-805e-19d3ab90360d" />

https://beaver-undo-90237796.figma.site/
### **2.5. Navigational Patterns**

We chose a **persistent bottom tab bar** as the primary navigational pattern, consisting of three core destinations: **Explore, Quest, and Profile**.

This decision reflects the app’s central user journey. **Explore** helps users discover activities that match their available time, location, and interests; **Quest** provides immediate access to the activity currently in progress; and **Profile** brings together personal preferences, achievements, completed quests, and settings. Since these are the three main reasons for opening the app, keeping them permanently visible avoids hiding essential functions inside a hamburger menu or navigation drawer.

The bottom tab bar also follows familiar mobile conventions on both iOS and Android, making the interface immediately understandable without additional onboarding. Each destination combines a recognizable icon with a short uppercase label, while a coloured indicator identifies the active section. This constant feedback helps users understand where they are and move between the app’s main areas in **one tap**.

The overall navigation is intentionally **flat and shallow**, while still supporting contextual drill-down where necessary. From **Explore**, users can filter recommendations by time, location, or interest; these controls refine the current content rather than acting as separate navigation destinations. Selecting a quest card opens its detail view, where users can review its duration, estimated cost, location, difficulty, and required steps before accepting it. A back arrow returns them to discovery, while the bottom tab bar remains available throughout the flow.

After a quest is accepted, navigation becomes **task-focused and progressive**. The Quest screen presents the activity as a sequence of numbered steps, highlights the current step, and displays progress at the top. A prominent **“Complete This Step”** button guides users forward, while **Back** and **Exit** provide clear escape routes. This reduces cognitive load by showing only the information needed at each stage.

The prototype also uses a short, linear onboarding flow before the main navigation appears. Users move through four preference-setting steps using **Continue**, with the option to **skip setup** and explore freely. This pattern gathers information for personalised recommendations without preventing users from reaching the main experience.

Overall, the navigational structure maps directly to the user’s journey: **discover an activity (Explore), complete it step by step (Quest), and review or manage personal progress (Profile)**. This one-to-one relationship between user intent and navigation destination keeps the app predictable, efficient, and easy to learn.
