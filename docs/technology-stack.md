# Technology stack and design decisions

## Observed technologies

| Layer | Technology | Purpose |
| --- | --- | --- |
| Game engine | Unity 6 | 3D game development and mobile builds. |
| Gameplay | C# | Vehicle, arena, AI and match systems. |
| Rendering | Universal Render Pipeline (URP) | Mobile-oriented 3D presentation and visual effects. |
| Input | Unity Input System | Touch-oriented and development input handling. |
| Multiplayer | Local network communication | Named sessions and synchronized gameplay on shared Wi-Fi. |
| Target platform | Android | Landscape mobile game development. |
| Development validation | Unity editor tests, simulations and profiling | Iteration on gameplay behavior, rendering and performance. |
| Version control | Git | Private source history and development continuity. |

No package identifiers, build commands, exact dependencies, private paths or infrastructure configuration are included.

## Architectural choices and trade-offs

These are high-level interpretations of the reviewed implementation, not private decision records.

| Design choice | Benefit | Development consideration |
| --- | --- | --- |
| Procedural 3D environments and vehicle presentation | Supports iteration on arenas, visual roles and effects. | Requires careful rendering and collision verification. |
| Distinct tank roles | Encourages varied team play and player choice. | Requires play-testing and balance refinement. |
| Host-coordinated local matches | Supports play on a shared local network without describing a public matchmaking service. | Device compatibility and network conditions need validation. |
| AI participants | Supports local practice and team play with fewer humans. | AI behavior and fairness need testing. |
| Reusable effects and optimized rendering | Helps prioritize mobile responsiveness. | Results depend on the device and test conditions. |
| Development capture workflow | Enables visual feedback before committing to a design. | Editor previews do not replace device acceptance. |

No performance guarantee or cross-platform release is claimed.
