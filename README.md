# Tikker Tank

**An Android-first 3D arcade tank game in active development.**

Tikker Tank combines approachable mobile controls, distinct vehicle roles, team-based battles and local cooperative play. Its stylized arenas and expressive mechanical vehicles are designed to make tactical play readable on a small screen.

![In-engine practice arena development capture](screenshots/01-practice-arena.png)

*An in-engine development capture of the practice environment. This is a project preview, not a recorded match from a released build.*

## Gameplay

- **Four tank roles:** Light, Medium, Tech Tank and Heavy offer distinct approaches to movement, offense, support and durability.
- **Team skirmishes:** Compete in tropical arenas with team-aware AI participants and match results.
- **Snow Fortress:** Contest a central objective in a snowy team-battle arena with control feedback and voice announcements.
- **Co-op survival:** Work together against computer-controlled enemies with in-match progression.
- **Local multiplayer:** Host and discover named games for players on a shared local Wi-Fi network.
- **Practice and progression:** Explore controls, class skills, loadout choices and progression in the developing game.
- **Mobile presentation:** Landscape touch controls, visual skill feedback and a tactical interface.

## Featured map: Snow Fortress

![Snow Fortress in-engine combat and HUD capture](screenshots/09-snow-fortress-hud-capture.jpg)

*In-engine development capture showing the Snow Fortress central objective, Ghost Glass touch-control HUD, and Heavy protective shield effects. This is a staged development capture, not a recorded live match from a released build.*

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/10-snow-fortress-objective.jpg" alt="Snow Fortress arena overview" width="100%" /><br />
      <sub><strong>Snow Fortress</strong> — Central objective & opposing teams</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/11-tech-swarm-protocol.jpg" alt="Tech Tank Swarm Protocol" width="100%" /><br />
      <sub><strong>Swarm Protocol</strong> — Tech Tank interceptor jets</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/12-heavy-overdrive-fortress.jpg" alt="Heavy Overdrive Fortress" width="100%" /><br />
      <sub><strong>Overdrive Fortress</strong> — Heavy transformation preview</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/13-heavy-juggernaut-rage.jpg" alt="Heavy Juggernaut Rage" width="100%" /><br />
      <sub><strong>Juggernaut Rage</strong> — Heavy full-stack visual effects</sub>
    </td>
  </tr>
</table>

*All four images above are in-engine development captures illustrating vehicles, abilities, and arena visuals.*

[Explore in-game details, classes, skills and maps](docs/gameplay.md).

## Development status

Development snapshot: **December 25, 2026 — v0.15.54**. The `v0.15.54` development APK has been built, verified, and installed on a development Android device; live gameplay and two-device local Wi-Fi acceptance testing are still pending. Installation does not establish play-testing. This is not a store release.

| Capability | Reviewed implementation |
| --- | --- |
| Tank movement, aiming, combat and feedback | Present |
| Four-class roster and in-match progression | Present |
| Team battle and AI opponents | Present |
| Snow Fortress objective control and announcements | Present |
| Co-op survival and enemy progression | Present; refinement ongoing |
| Shared-Wi-Fi hosting and game discovery | Present; latest-build multiplayer acceptance pending |
| Dedicated practice environment | Present |
| Android build and development validation tooling | v0.15.54 APK built, verified and installed; live play-testing pending |

**Present** means the capability exists in the reviewed source or is supported by the development record. It is not a guarantee of final balance, production readiness or successful operation on every device.

## Product previews

![Mobile control layout study](screenshots/02-mobile-control-layout-study.png)

*Illustrative control-layout study from development, not a live screenshot or a representation of final balancing values.*

- [In-game details](docs/gameplay.md)
- [Preview gallery](docs/screenshots.md)
- [Illustrative product demonstration](docs/demo-walkthrough.md)

## Behind the game

- [High-level architecture](docs/architecture.md)
- [Technology stack and architectural decisions](docs/technology-stack.md)
- [Security, reliability and backup principles](docs/security-reliability-backup.md)
- [Development methodology and lessons](docs/development-methodology.md)
- [Milestones and proposed next steps](docs/milestones-roadmap.md)

## Showcase scope

This is a documentation-only product showcase. It contains selected development captures, a historical control-layout study, a Heavy armor study, an in-game map-selection preview, and newly authored high-level descriptions. It is not a game download, SDK, asset kit, public source distribution or release announcement. The application, assets, detailed balancing rules, builds, configurations and internal development records are maintained separately.

No application code, standalone third-party media files, downloadable builds, credentials, real player information or private operational material is distributed here. The selected map-selection preview is included for product display only; no reusable production asset bundle is supplied. Screens and visual studies contain illustrative development scenes.
