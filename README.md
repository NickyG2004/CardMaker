# CardMaker: Data-Driven Framework & Editor Tool

**Portfolio Page:** https://sites.google.com/view/nicholasgrossportfoliopage/developer-bio/card-maker

---

## Demo Overview
CardMaker is a technical framework built in Unity designed to streamline the creation, management, and interaction of digital trading cards. By separating card data from visual logic, this system empowers designers to iterate on unique card types—such as Monsters or Modifiers—without requiring additional programming.

## Tools & Technologies
| Category | Technology |
| :--- | :--- |
| **Engine** | Unity 2021.3.3f1 |
| **Architecture** | Model-View-Controller (MVC) |
| **Data Management** | ScriptableObjects |
| **Spatial Logic** | Raycasting & Quaternion Math |

## Project Architecture
The project implements a **Model-View-Controller (MVC)** pattern to ensure the framework is extensible, maintainable, and highly performant.

### Core Components
* **CardData.cs (The Model):** A ScriptableObject-driven backend that centralizes stats, VFX, SFX, and textures. It serves as the single source of truth for all card variants.
* **Card.cs (The View):** Manages the physical 3D representation and renderer updates. It handles localized "Game Feel" interactions, such as smooth card flipping and state-based visual updates.
* **CardReader.cs (The Controller):** A decoupled interaction zone that uses trigger-based proxy logic to identify cards and update contextual UI displays dynamically.
* **DragableObject.cs:** Handles world-space math, converting 2D mouse input into 3D movement via Raycasting and Z-depth calculation for intuitive card manipulation.

## Developer Tooling
* **CardDataEditor.cs:** A Unity Editor script that provides a designer-centric interface. It includes data validation, randomized stat generators, and conditional inspector fields to streamline the card creation workflow.
* **SeparatorAttribute.cs:** A property attribute used to organize data structures in the Inspector, improving readability and "Developer Experience" (DX).

## Key Technical Highlights

### Live-Syncing Editor Workflow
One of the project's primary features is the synchronization between the Unity Editor and the runtime environment. Utilizing Unity's internal validation callbacks, any change made to a CardData asset instantly triggers a visual update across all active card instances in the Scene view, allowing for real-time visual debugging.

### Automated Resource Management
To prevent missing reference errors and accelerate the design process, the system utilizes automated resource loading. Upon initialization, it checks for missing assets and populates fields with calibrated default textures and effects from the Resources folder.

### 3D Spatial Math & Rotation
To avoid the common pitfall of Gimbal Lock, the card-flipping mechanic was implemented using Quaternions rather than standard Euler angles. This ensures smooth, frame-rate independent rotation and reliable orientation regardless of the card's position in 3D space.

## Learning Outcomes: Tool Development
The development of CardMaker emphasized the importance of Extensibility. By building a live-syncing system and custom editor tools, I learned how to create frameworks that empower a development team to iterate faster and with fewer errors, shifting the focus from "hard-coding features" to "building production-ready tools."
