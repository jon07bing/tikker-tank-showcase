# In-game details

Tikker Tank is an Android-first, landscape-oriented 3D arcade tank game. This overview describes the reviewed development source (v0.15.54), not a released or newly play-tested build. Illustrations may predate this snapshot.

## Choose a tank

Each tank has a distinct tactical role and its own abilities. These are selected examples rather than an exhaustive ability list. Detailed statistics, cooldowns, damage values and balance rules are intentionally omitted.

| Class | Play style | Example abilities |
| --- | --- | --- |
| Light | Fast flanker; mobility and close-range bursts | Twin Gatling, Ramp Jump, Recoil Shotgun |
| Medium | Precision and ranged combat; offensive and defensive options | Counterfire, Smoke Screen, Incendiary Shell |
| Tech Tank | Team support, disruption and area protection | EMP Blast, Nano-Repair Beacon, Electron Wall |
| Heavy | Durable frontline; engagement and team defense | Comet Cannon, Hull-Ram Slam, War Cry |

![Light tank firing effect](../screenshots/03-light-tank-render.png)

*Light-class development effect preview.*

![Medium tank effects in a snowy arena](../screenshots/04-medium-tank-effects.png)

*Medium-class in-engine effect preview.*

![Tech Tank support effect](../screenshots/05-tech-support-render.png)

*Tech Tank support-effect development capture.*

![Heavy armor visual study](../screenshots/08-heavy-armor-study.png)

*Heavy-class historical armor study. It is not a current-build gameplay capture.*

## Arenas and game modes

| Arena | Play experience |
| --- | --- |
| Grand Isle | Tropical team skirmish |
| Twin Lagoon Isle | Tropical team skirmish |
| Snow Fortress | Snow-themed central-objective team battle |
| City Ruins | Cooperative survival against AI enemies |
| Practice training ground | Dedicated solo environment for exploring controls and skills |

### Snow Fortress

![Snow Fortress in-game map selection preview](../screenshots/07-snow-fortress-map-preview.png)

*Existing static map-selection preview.*

Two teams compete to control the arena's center. Mobile tanks can move around contested areas, while frontline and support tanks can protect allies and influence the objective. Visual control indicators and spoken match cues help communicate progress. The objective-control and announcement systems are present in the development source; latest-version device testing remains pending.

## Controls and interface

![Historical mobile control layout study](../screenshots/02-mobile-control-layout-study.png)

*Illustrative mobile touch-control study from development. Displayed HUD values are examples, not current match statistics or balance specifications.*

- Landscape view with left-side movement and right-side aiming, attack and skill controls.
- Team colors, health and match-state feedback communicate what is happening in the arena.
- Tank-specific abilities and progression choices encourage different play styles.
- Match results help summarize the outcome.
- Named shared-Wi-Fi sessions support local multiplayer. Solo practice and AI participants provide ways to explore play without a full group.

## Development status

The four tank roles, the listed play experiences and the selected examples are supported by the reviewed source. Version 0.15.54 has documented editor checks but no recorded APK build, installation or live gameplay test. Prior build v0.15.53 is recorded as built, verified and installed; installation is not evidence of gameplay acceptance. Further device and local multiplayer play-testing, balance refinement and distribution readiness are future work.

Explore the [visual gallery](screenshots.md) and [illustrative demonstration](demo-walkthrough.md) for more context.
