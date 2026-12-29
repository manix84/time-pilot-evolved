# 🕹️ Time Pilot Evolved

**Time Pilot Evolved** is an expanded, modern interpretation of the classic Time Pilot arcade experience, built with React, TypeScript, Vite, and the open-source Arcade-Engine canvas package.

Evolved builds upon the original Time Pilot project, preserving its fast-paced, era-spanning aerial combat while introducing a platform for new gameplay mechanics, expanded combat, multiplayer arenas, cooperative play, optional PvP, power-ups, additional enemies, and new challenges.

The project is designed to remain lightweight, accessible, installable, and playable across desktop, mobile, and gamepad-enabled devices, without requiring an account or a permanent connection to a server for single-player gameplay.

## 🎯 Project Philosophy

Time Pilot Evolved is not intended to be a strict recreation of the original arcade game. Instead, it explores what Time Pilot could become if its core gameplay continued to evolve.

The project follows several core principles:

- **Preserve the arcade experience** — fast, responsive gameplay that is easy to learn but difficult to master.
- **Evolve rather than replace** — build upon the existing mechanics instead of abandoning what makes Time Pilot enjoyable.
- **Single-player first** — multiplayer should enhance the game, not become a requirement.
- **Play anywhere** — support desktop, mobile, keyboard, touch, and gamepad controls.
- **Offline by design** — single-player gameplay should remain available without an internet connection.
- **Multiplayer without barriers** — no mandatory accounts, complicated matchmaking, or unnecessary setup.
- **Privacy by design** — avoid persistent multiplayer data storage and unnecessary collection of player information.
- **Extensible architecture** — make it straightforward to introduce new eras, enemies, weapons, power-ups, and game modes.
- **No pay-to-win mechanics** — gameplay progression and advantages should be earned through playing.

## 🕰️ Project History

The original Time Pilot started as a browser-game experiment on **September 13, 2012**.

Development paused on **November 3, 2013**, leaving the prototype unfinished for more than a decade.

On **May 11, 2026**, development resumed with the goal of completing the game properly while preserving its original canvas-era feel. The project was modernized using React, TypeScript, Vite, and a reusable canvas engine that eventually became the standalone Arcade-Engine npm package.

On **December 29, 2026**, Time Pilot Evolved was established as a separate project, allowing development to move beyond the traditional Time Pilot experience without compromising the original game's identity.

| Project | Purpose |
| --- | --- |
| Time Pilot | A modernized interpretation of the traditional arcade experience. |
| Time Pilot Evolved | An expanded arcade experience with new mechanics, multiplayer, and experimental gameplay. |
| Arcade-Engine | The reusable canvas game engine powering both projects. |

## ✨ Existing Features

Time Pilot Evolved inherits the foundation established by the original Time Pilot project.

### 🎮 Gameplay

- Canvas-based, era-spanning arcade combat.
- Era-specific enemies, bosses, projectiles, and environmental objects.
- Score-based extra lives and continues.
- Shootable enemy rockets, bombs, and plasma projectiles.
- Homing enemy rockets and era-specific projectile behaviour.
- Animated time-warp transitions between eras.
- Parachute rescue bonuses.
- Achievement tracking, progress counters, and unlock notifications.
- Local-first high scores with optional remote synchronization.
- Detailed gameplay statistics, including accuracy, enemies defeated, loops, near misses, bonuses, and survival time.
- Watchable attract-mode gameplay demonstrations.
- Interrupted single-player session restoration.

### 🎛️ Controls and Accessibility

- Directional keyboard controls using arrow keys or WASD.
- Traditional rotational keyboard controls.
- Gamepad support through the browser Gamepad API.
- Touch-based steering and firing.
- Configurable touch steering guide.
- Custom keyboard bindings.
- Independent UI and gameplay zoom.
- Automatic viewport scaling.
- Fullscreen gameplay.
- Localized menus, era descriptions, and showcase labels.
- Configurable music and sound-effect volume.

### 🎨 Presentation

- Animated startup preroll.
- Canvas-rendered menus, dialogues, HUD, and achievement notifications.
- Animated enemy, boss, and bonus previews.
- Era-specific music with faded transitions.
- Spatial sound panning where supported.
- Optional CRT and VHS visual filters.
- Configurable visual filter settings.
- Pixelated gameplay scaling independent of UI scaling.

### 📱 Platform Support

- Desktop and mobile browser support.
- Installable Progressive Web App.
- Offline single-player gameplay.
- Standalone fullscreen gameplay.
- Optional screen wake lock.
- Safe application updates from the root menu.
- Public showcase and about pages.

### 🛠️ Development

- React and TypeScript application architecture.
- Vite development and production builds.
- Component-scoped SCSS modules.
- Published Arcade-Engine npm dependency.
- Explicit, typed game context injection.
- Fixed-step gameplay simulation.
- Independent rendering ticker.
- Vitest and browser-backed Storybook tests.
- Production Storybook reference and sprite gallery.
- Runtime logging and debugging tools.
- Automated GitHub Pages deployment.
- Automated GitHub Releases.
- Local pre-commit version bumping.
- CI checks for tests, linting, and type checking.

## 🚧 Development Roadmap

The following features represent the planned direction of Time Pilot Evolved. They are not necessarily available in the current release.

### 🌐 Multiplayer

Multiplayer will allow players to share the same Time Pilot arena while retaining the fast-paced arcade gameplay of the original game.

The initial implementation will focus on lightweight, low-latency multiplayer without mandatory accounts or persistent multiplayer storage.

#### Public Arenas

Players will be able to join public multiplayer arenas and encounter other players progressing through the same era.

- Automatic arena selection based on the player's current era.
- Shared gameplay spaces.
- Visible remote player aircraft.
- Real-time player movement and combat events.
- Drop-in and drop-out gameplay.
- Cooperative combat against AI-controlled enemies.
- Automatic arena transitions as players progress through time.
- Graceful handling of disconnected players.
- Configurable multiplayer participation.

Players progressing into another era will transition into the corresponding multiplayer arena.

#### Private Rooms

Players will be able to create private multiplayer rooms for friends and family.

Planned features include:

- Automatically generated room codes.
- Human-readable, shareable room phrases.
- Shareable invitation URLs.
- QR code generation.
- Direct room joining from the multiplayer menu.
- Configurable room settings.
- Private cooperative gameplay.
- Optional private PvP matches.
- No mandatory player registration.

Private rooms should remain isolated from public arenas while allowing players to progress through different eras together or independently.

#### Cooperative PvE

Player-versus-environment gameplay will be the default multiplayer experience.

Players will be able to:

- Fight alongside other players.
- Engage shared enemy formations.
- Cooperate against bosses.
- Rescue parachutists and collect bonuses.
- Support other players during combat.
- Participate in shared gameplay events.

Friendly fire will be disabled by default.

#### Optional PvP

Player-versus-player combat will be an optional multiplayer mode.

Potential features include:

- Dedicated PvP arenas.
- Optional PvP in private rooms.
- Free-for-all combat.
- Team-based combat.
- PvP-specific scoring.
- Configurable friendly fire.
- Respawn protection.
- PvP-specific achievements and challenges.

PvP participation must be explicitly enabled. Players who only want cooperative gameplay should not be forced into competitive combat.

### ⚡ Power-ups and Bonuses

Evolved will introduce additional collectible power-ups and bonuses that expand combat without removing the simplicity of the original controls.

Potential power-ups include:

| Power-up | Effect |
| --- | --- |
| Rapid Fire | Temporarily increases weapon firing speed. |
| Spread Shot | Fires additional projectiles at different angles. |
| Double Shot | Fires parallel projectiles. |
| Homing Missiles | Launches projectiles that track enemies. |
| Rear Gunner | Enables rear-facing weapon fire. |
| Shield | Absorbs incoming damage. |
| Invulnerability | Provides temporary immunity to damage. |
| Speed Boost | Temporarily increases movement speed. |
| Time Slow | Temporarily slows enemy movement and projectiles in supported modes. |
| Score Multiplier | Increases points earned during its active period. |
| Extra Life | Awards an additional player life. |
| Smart Bomb | Damages or destroys nearby hostile entities. |
| Repair | Restores aircraft health in modes that support damage-based survival. |
| Wingman | Temporarily provides an AI-controlled allied aircraft. |
| Mystery Bonus | Grants a randomly selected bonus. |

Power-ups should support configurable durations, rarity, stacking rules, era restrictions, visual effects, sound effects, and multiplayer compatibility.

Not every power-up needs to be available in every era or game mode.

### ✈️ Expanded Aircraft and Combat

The original aircraft and combat mechanics will remain the foundation of the game, with additional variety introduced over time.

Potential additions include:

- Unlockable aircraft.
- Alternative aircraft appearances.
- Aircraft-specific movement characteristics.
- Different weapon configurations.
- Secondary weapons.
- Aircraft damage and repair mechanics.
- Defensive abilities.
- Additional projectile types.
- Advanced enemy behaviours.
- Enemy formations and coordinated attacks.
- Multi-stage boss encounters.
- Environmental hazards.
- Friendly AI aircraft.
- Larger and more varied combat encounters.

Aircraft unlocks and upgrades should be balanced to preserve the accessibility and skill-based nature of arcade gameplay.

### 🕰️ Additional Eras

The game will retain its existing era-based progression while providing an extensible foundation for additional time periods.

Potential era concepts include:

- Early aviation.
- First World War.
- Second World War.
- Cold War.
- Modern aerial warfare.
- Near-future warfare.
- Deep-space combat.
- Far-future civilizations.
- Alternate timelines.
- Prehistoric or experimental time periods.

Each era may introduce its own aircraft, enemies, bosses, environmental hazards, weapons, bonuses, music, and visual identity.

Era progression should be data-driven wherever practical, allowing additional eras to be introduced without rewriting the core game systems.

### 🎯 Additional Game Modes

The existing arcade experience will remain available alongside potential new game modes.

| Game Mode | Description |
| --- | --- |
| Classic | Traditional Time Pilot-inspired arcade gameplay. |
| Evolved | Expanded gameplay featuring additional enemies, weapons, and power-ups. |
| Endless | Survive increasingly difficult waves of enemies. |
| Survival | Survive for as long as possible with limited resources. |
| Boss Rush | Fight successive bosses across multiple eras. |
| Time Attack | Earn as many points as possible within a time limit. |
| Cooperative | Play alongside other players against AI-controlled enemies. |
| PvP | Compete against other players in dedicated or explicitly enabled arenas. |
| Custom | Configure gameplay rules, difficulty, eras, and available mechanics. |

### 🏆 Progression and Challenges

Potential additions to the existing achievement and scoring systems include:

- Expanded achievement categories.
- Era-specific challenges.
- Game-mode-specific achievements.
- Multiplayer achievements.
- Cooperative milestones.
- Aircraft unlocks.
- Cosmetic unlocks.
- Player statistics.
- Personal records.
- Separate leaderboards for different game modes.
- Optional daily and weekly challenges.
- Deterministic challenge seeds.
- Local player profiles.

Progression should remain local-first wherever possible, with optional online functionality.

## 🗺️ Implementation Plan

Development will be divided into incremental phases so that the game remains playable throughout the evolution process.

| Phase | Focus | Status |
| --- | --- | --- |
| 0 | Establish Time Pilot Evolved as an independent project | In progress |
| 1 | Refactor gameplay systems for extensibility | Planned |
| 2 | Introduce multiplayer networking and remote player rendering | Planned |
| 3 | Public arenas and private room invitations | Planned |
| 4 | Shared cooperative PvE gameplay | Planned |
| 5 | Expanded power-ups and bonus systems | Planned |
| 6 | Optional PvP gameplay | Planned |
| 7 | Additional aircraft, enemies, and eras | Planned |
| 8 | Expanded game modes, progression, and challenges | Planned |
| 9 | Multiplayer optimization, balancing, and accessibility improvements | Planned |

The order and scope of these phases may change as features are developed and tested.

## 📸 Screenshots

The following screenshots demonstrate the gameplay foundation inherited from the original Time Pilot project. Updated screenshots will be added as Evolved-specific features become available.

| Preroll flyby | Achievement unlock | Root menu |
| :---: | :---: | :---: |
| [<img src="public/screenshots/time-pilot-preroll-flyby.png" alt="Time Pilot preroll flyby" width="260" />](public/screenshots/time-pilot-preroll-flyby.png) | [<img src="public/screenshots/time-pilot-gameplay-achievement.png" alt="Time Pilot gameplay with achievement popup" width="260" />](public/screenshots/time-pilot-gameplay-achievement.png) | [<img src="public/screenshots/time-pilot-root-menu.png" alt="Time Pilot root menu over attract demo" width="260" />](public/screenshots/time-pilot-root-menu.png) |
| Animated startup sequence. | Arcade gameplay and achievement notifications. | Canvas-rendered menu over the attract demo. |

## 🚀 Quick Start

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

Run the optional high-score API:

```bash
npm run api
```

During local development, Vite proxies `/api/*` to `http://localhost:8787` by default.

If the default API port is busy, `npm run api` automatically attempts to use the next available port and writes the URL for Vite to use.

Set `HIGH_SCORE_API_URL` before running the development server if the API is hosted elsewhere.

Set `VITE_API_MODE=offline` when building a static, local-only release that should not contact backend APIs.

The production build also publishes the Storybook reference site to `dist/stories`, exposing it under `/stories/` relative to the deployment base path.

Multiplayer development and deployment commands will be documented when the multiplayer relay is implemented.

## 📦 Arcade-Engine

Time Pilot Evolved uses the reusable canvas engine provided by the public npm package [`arcade-engine`](https://www.npmjs.com/package/arcade-engine).

Arcade-Engine provides the underlying canvas arena, animation tickers, sound wrappers, geometry and collision helpers, viewport helpers, and debug-vector rendering.

```ts
import { GameArena, Sound, Ticker, helpers } from "arcade-engine";
```

This repository is responsible for game-specific functionality, including:

- Game orchestration.
- Entities and factories.
- Controllers.
- Menus and HUD.
- Combat and collision systems.
- Eras and game modes.
- Power-ups and bonuses.
- Achievements and scoring.
- Multiplayer networking.
- Game assets.
- React integration.

Reusable engine functionality should be developed in the standalone Arcade-Engine package and consumed through normal dependency updates.

Game-specific multiplayer rules and gameplay mechanics should remain within Time Pilot Evolved unless they provide a clear benefit to other Arcade-Engine consumers.

## 🧠 Architecture

The architecture deliberately keeps React out of the game loop.

- React handles application lifecycle, layout, and composition.
- `useTimePilot` creates and destroys the game instance.
- `TimePilot` owns the game context and wires systems together.
- Entities, factories, controllers, HUD, and systems use explicit typed contracts.
- Entities and factories receive their context rather than reading a global singleton.
- Simulation uses Arcade-Engine's fixed-step 50Hz ticker.
- Rendering uses a separate FPS-capped animation-frame ticker.
- Gameplay simulation remains independent of rendering performance.
- Game rendering applies pixelated POV scaling separately from HUD and menu scaling.
- Canvas rendering provides predictable paint ordering.
- Multiplayer networking will operate independently of the rendering and simulation tickers.

### Planned Architecture Extensions

Evolved will progressively introduce dedicated systems for:

- Game mode definitions and rules.
- Era definitions and configuration.
- Weapon definitions.
- Power-up definitions and lifecycle management.
- Aircraft capabilities.
- Player progression.
- Multiplayer connections.
- Remote player entities.
- Network event serialization.
- Shared entity ownership.
- Multiplayer synchronization.
- Network-aware collision handling.

Where practical, these systems should be configuration-driven rather than dependent on large conditional blocks or hard-coded era-specific behaviour.

## 🌐 Multiplayer Architecture

The proposed multiplayer architecture uses a lightweight WebSocket relay hosted on Cloudflare Workers, with Durable Objects providing isolated room coordination where required.

```mermaid
flowchart TD
    A[Player A] <-->|WebSocket| R[Cloudflare Worker]
    B[Player B] <-->|WebSocket| R
    C[Player C] <-->|WebSocket| R

    R <--> P[Public Arena]
    R <--> Q[Private Room]

    P --> E[Era-based room routing]
    Q --> F[Invitation-based room routing]
```

### Relay Responsibilities

The multiplayer relay should:

- Accept WebSocket connections.
- Route players into public or private rooms.
- Maintain temporary connection membership.
- Receive player updates and gameplay events.
- Validate message structure and size.
- Apply reasonable message rate limits.
- Broadcast relevant messages to other connected players.
- Remove disconnected players from active rooms.
- Prevent communication between unrelated rooms.

The relay should not be responsible for running the complete game simulation during the initial implementation.

### Ephemeral Networking

The multiplayer system is intended to operate without persistent player or gameplay storage.

The relay should receive information and forward it to the appropriate connected players without permanently retaining it.

The initial implementation should not require:

- A multiplayer database.
- Persistent player accounts.
- Stored player movement history.
- Stored combat history.
- Persistent room records.
- Persistent multiplayer session snapshots.
- Cloudflare KV or R2 for multiplayer state.

Temporary connection metadata and room membership may exist in memory or WebSocket session metadata for the lifetime of a connection.

Durable Objects may be used for connection coordination without using their persistent storage APIs for gameplay data.

When a room becomes empty, its active gameplay session ends.

### Client Responsibilities

Each game client remains responsible for:

- Local player input.
- Local movement and simulation.
- Rendering.
- Local audio.
- Remote player interpolation.
- Gameplay event processing.
- Local preferences and achievements.
- Network connection lifecycle.
- Graceful offline fallback.

Network updates should be transmitted at a configurable rate independently of the local 50Hz simulation.

Remote movement should use interpolation and, where appropriate, limited extrapolation to provide smooth movement despite variable network latency.

### Shared Gameplay Synchronization

Displaying remote aircraft is only the first stage of multiplayer development.

Cooperative gameplay will additionally require agreement between connected clients about:

- Enemy identities and positions.
- Enemy spawning.
- Boss state.
- Projectile ownership.
- Damage events.
- Enemy destruction.
- Bonus availability and collection.
- Score attribution.
- Player deaths.
- Era transitions.

The initial approach will investigate temporary room-host authority or distributed entity ownership, allowing clients to synchronize shared gameplay without requiring a permanently running authoritative game server.

A newly joined client may request the current arena snapshot from another connected client rather than retrieving it from persistent server storage.

Host migration and ownership transfer should be considered when players disconnect.

### Multiplayer Limitations

A lightweight relay architecture reduces infrastructure complexity and operating costs, but it does not provide the same cheat resistance as a fully authoritative multiplayer server.

The initial multiplayer implementation will prioritize casual cooperative gameplay.

Competitive PvP, trusted multiplayer leaderboards, and stronger anti-cheat protection may require additional server-side validation or authoritative simulation in the future.

Any such changes should be evaluated against the project's privacy, infrastructure, and accessibility goals.

### Connection Loss

Multiplayer connectivity should never unnecessarily prevent single-player gameplay.

When a connection is lost, the game should:

- Clearly indicate the connection state.
- Attempt to reconnect where appropriate.
- Remove or expire disconnected remote entities.
- Avoid duplicating enemies, projectiles, or bonuses.
- Provide a safe return to single-player gameplay where supported.
- Allow the player to leave the multiplayer session manually.

The exact fallback behaviour may differ between cooperative, competitive, and private game modes.

## 🏅 High Score Storage

High scores remain local-first.

The game immediately saves submitted scores to `localStorage`, allowing score entry and leaderboard access without an internet connection.

When the optional high-score API is available, eligible scores can be synchronized to the remote leaderboard and merged into the local score table.

If the API is unavailable, blocked, or offline, the game falls back to local scores and periodically checks whether the API has become available again.

The high-score API is independent of the multiplayer relay.

### PostgreSQL Configuration

The inherited API supports PostgreSQL when `DATABASE_URL` is configured.

```bash
DATABASE_URL=postgres://user:password@localhost:5432/time_pilot_evolved \
HIGH_SCORE_SECRET=replace-with-a-long-secret \
npm run api
```

A typical local configuration is:

```dotenv
DATABASE_URL=postgres://time_pilot_evolved:time_pilot_evolved@localhost:5432/time_pilot_evolved
HIGH_SCORE_SECRET=replace-with-a-long-random-secret
# DATABASE_SSL=true
```

The API loads `.env.local` and `.env` without overwriting variables already supplied by the shell or hosting platform.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | For PostgreSQL | PostgreSQL connection string. |
| `HIGH_SCORE_SECRET` | For remote score integrity | Stable secret used to sign run receipts. |
| `CORS_ORIGIN` | Recommended | Allowed game website origin. |
| `PORT` | Optional | API listening port. |
| `DATABASE_SSL` | If required | Database TLS configuration. |
| `HIGH_SCORE_API_URL` | Optional | Development API proxy destination. |
| `VITE_API_MODE` | Optional | Set to `offline` for local-only builds. |

If the database connection URL already contains SSL configuration, that configuration takes precedence over `DATABASE_SSL`.

If PostgreSQL is not configured or is unavailable, the inherited API can fall back to `data/high-scores.json`.

JSON storage is intended for local development and small self-hosted installations. Production deployments should use PostgreSQL and a stable signing secret.

### Score Integrity

The inherited high-score implementation includes:

- Single-use signed run receipts.
- Receipt expiration.
- Basic score and statistics plausibility checks.
- Pending submission integrity envelopes.
- Local-only handling of offline runs.
- Local-only handling of debug-enabled runs.

These mechanisms provide best-effort protection against casual manipulation, rather than a guarantee of cheat-proof scores.

### Evolved Leaderboards

As new game modes are introduced, leaderboards should distinguish between different gameplay rules.

Potential leaderboard categories include:

- Classic single-player.
- Evolved single-player.
- Endless mode.
- Survival mode.
- Boss Rush.
- Cooperative multiplayer.
- Competitive multiplayer.
- Custom game modes.

Scores from substantially different gameplay configurations should not be combined into the same competitive leaderboard.

Evolved should use its own leaderboard and local storage namespaces to avoid conflicts with the original Time Pilot project.

See [PRIVACY.md](PRIVACY.md) for information about backend data storage.

## 📱 Installable PWA

Time Pilot Evolved inherits the Progressive Web App implementation from Time Pilot.

The production build includes a web app manifest and service worker.

Installed launches use the dedicated `/pwa/` route, rendering the game without the surrounding showcase interface.

The PWA supports:

- Standalone display mode.
- Landscape orientation.
- Fullscreen gameplay where supported.
- Cached game assets.
- Offline single-player gameplay.
- Safe service worker updates.
- Screen wake lock.
- Platform back-navigation integration.
- Single-player session restoration.
- Application exit handling.

Updates wait in the background and are applied from the non-playing root menu, preventing updates from interrupting active gameplay.

Interrupted single-player runs are saved during appropriate page lifecycle events and restored into a paused Continue menu on the next launch.

Multiplayer sessions are not intended to be persistently restored. Players may reconnect to an existing room if it remains active.

The PWA manifest identity, service worker cache names, installation identity, and local storage keys should be isolated from the original Time Pilot application so both games can coexist on the same device.

## ⚛️ React Usage

Use the inherited game component as a regular React component:

```tsx
import TimePilotGame from "./components/TimePilotGame";

function App() {
  return <TimePilotGame debug />;
}
```

The component delegates engine lifecycle management to the game hook:

```ts
const { setContainerElement, pause, resume, restart, destroy } =
  useTimePilot({ debug: true });
```

React owns mounting and cleanup.

The game owns simulation, rendering, input, timing, and gameplay state.

Existing internal component and hook names may be retained for compatibility while the project evolves.

## 🎛️ Controls

| Input | Action |
| --- | --- |
| Arrow keys / WASD | Directional movement or configured steering. |
| `P` | Pause single-player gameplay. |
| `Escape` | Open the root menu, return, or resume gameplay. |
| `Backspace` | Return to the previous menu. |
| `M` | Open the root menu. |
| `+` / `=` | Increase UI zoom. |
| `-` | Decrease UI zoom. |
| `0` | Reset UI zoom. |
| Gamepad | Movement, firing, menu navigation, and configured actions. |
| Touch and drag | Steer and fire. |
| Two-finger tap | Open the menu. |
| Three-finger tap | Request restart. |
| Pinch | Adjust UI and gameplay zoom. |

UI and gameplay zoom default to 100% and support values between 25% and 250% in 5% increments.

Additional controls may be introduced for secondary weapons, abilities, multiplayer interactions, and new gameplay mechanics.

Opening a menu during multiplayer should not pause the shared arena for other players.

## 🧪 Quality Checks

Run the existing development and CI checks:

```bash
npm test
npm run lint
npm run typecheck
npm run build
```

The test suite uses Vitest, jsdom, and browser-backed Storybook tests.

Existing coverage includes:

- Arcade-Engine integration.
- Canvas arena lifecycle.
- Animation tickers.
- Sound and viewport helpers.
- Keyboard, gamepad, mouse, and touch controllers.
- Menu definitions and state callbacks.
- Game entities and factories.
- HUD wiring.
- Game orchestration.
- React integration.

Planned additional coverage includes:

- Power-up activation, expiration, and stacking.
- Game mode rule enforcement.
- Era configuration.
- Weapon behaviour.
- Multiplayer message validation.
- Room isolation.
- Public and private room joining.
- Remote player interpolation.
- Connection loss and reconnection.
- Duplicate and out-of-order network events.
- Shared enemy synchronization.
- Entity ownership transfer.
- PvP opt-in enforcement.
- Offline fallback.
- Multiplayer relay load and rate-limit testing.
- Compatibility with the original Time Pilot installation.

## 🛠️ Debugging and Development Tools

The inherited debug menu provides:

- Era selection.
- Animated enemy, boss, and bonus previews.
- Hitbox rendering.
- Heading and steering vectors.
- Optional turn-arc visualization.
- Startup preroll replay.
- Runtime logging controls.
- Stored preference resets.
- Achievement resets.
- High-score resets.

Runtime logging is disabled by default and supports the following thresholds:

- `debug`
- `info`
- `warning`
- `error`
- `fatal`

Planned Evolved debugging tools include:

- Power-up spawning.
- Weapon selection.
- Enemy spawning.
- Boss encounter selection.
- Game mode selection.
- Network latency simulation.
- Packet loss simulation.
- Multiplayer connection inspection.
- Remote player state inspection.
- Entity ownership visualization.
- Network message statistics.
- Room membership inspection.

Debug-enabled runs should remain ineligible for trusted competitive leaderboard submissions.

## 🧭 Project Structure

The following represents the proposed project structure as Evolved develops. Some directories and modules are inherited, while others will be introduced during implementation.

```text
src/
  components/
    TimePilotGame.tsx
  game/
    index.ts
    use-time-pilot.ts
    types.ts
    constants.ts
    game-timing.ts
    logger.ts
    achievements.ts
    achievement-notifications.ts
    preroll.ts
    screen-wake-lock.ts
    storage-reset.ts
    ui-scale.ts
    time-warp.ts

    controller/
    menus/
    systems/

    entities/              # Planned expanded entity modules
    aircraft/              # Planned aircraft definitions
    weapons/               # Planned weapon definitions
    power-ups/             # Planned power-up definitions
    eras/                  # Planned era configurations
    modes/                 # Planned game mode definitions
    progression/           # Planned progression systems

    multiplayer/           # Planned multiplayer client
      protocol/
      connection/
      rooms/
      synchronization/
      entities/

    __tests__/

  test/
    setup.ts

workers/
  multiplayer/             # Planned Cloudflare Worker relay
    src/
    wrangler.jsonc

shared/
  multiplayer/             # Planned shared network contracts

public/
  screenshots/

.github/
  workflows/
```

The final structure may change as existing modules are refactored and new functionality is introduced.

Shared multiplayer contracts should be usable by both the browser client and relay without introducing browser-specific or server-specific dependencies.

## ☁️ Hosting and Deployment

Time Pilot Evolved is intended to support lightweight, inexpensive hosting.

### Proposed Infrastructure

| Component | Platform |
| --- | --- |
| Game website | GitHub Pages |
| Installable PWA | GitHub Pages |
| Storybook reference | GitHub Pages |
| Source code | GitHub |
| CI and release automation | GitHub Actions |
| Multiplayer relay | Cloudflare Workers |
| Multiplayer room coordination | Cloudflare Durable Objects |
| Local preferences and progression | Browser storage |
| Local high scores | Browser storage |
| Optional online high scores | Existing Node.js API and PostgreSQL |

The game client should remain independently deployable from the multiplayer relay.

If the multiplayer service becomes unavailable, the website, installed PWA, and single-player gameplay should continue to function.

### Optional Self-Hosting

The inherited application supports serving the built game and high-score API from the same Node.js process.

```bash
npm run build
npm start
```

This allows the game and optional high-score API to be deployed together on a compatible Node.js hosting platform.

The multiplayer relay will be independently deployable, with self-hosted alternatives considered where practical.

## 🔒 Privacy

Time Pilot Evolved follows a local-first, privacy-conscious design.

Single-player gameplay should not require:

- An account.
- A multiplayer connection.
- A remote database.
- Persistent server-side player profiles.
- Advertising or tracking services.

Preferences, achievements, session snapshots, and local scores are stored on the player's device.

Multiplayer will transmit the temporary gameplay information necessary to synchronize connected players. It is not intended to persist player movement, combat history, or room activity.

Hosting providers may process connection metadata and operational logs. The multiplayer implementation should minimize application-level logging of gameplay messages and player information.

Optional online leaderboards are a separate feature and may persist submitted scores and associated statistics.

See [PRIVACY.md](PRIVACY.md) for the project's privacy policy and data-storage breakdown.

## 🤝 Contributing

Contributions, ideas, bug reports, and gameplay suggestions are welcome.

Potential contribution areas include:

- New aircraft and enemies.
- Additional eras.
- Power-up ideas.
- Gameplay balancing.
- Multiplayer networking.
- Accessibility improvements.
- Controller support.
- Translations.
- Sprite artwork and animations.
- Sound effects and music.
- Performance improvements.
- Automated testing.
- Documentation.

Changes should preserve the existing arcade experience, maintain TypeScript type safety, and include appropriate test coverage.

Reusable engine improvements should be contributed to Arcade-Engine where appropriate.

All contributed assets must have appropriate licensing and attribution.

## 🔗 Related Projects

- [Arcade-Engine on npm](https://www.npmjs.com/package/arcade-engine) — the reusable canvas game engine.
- Time Pilot — the original project from which Time Pilot Evolved was derived.
- Time Pilot Evolved — the expanded, experimental continuation of the original project.

## ⚖️ Disclaimer

Time Pilot Evolved is an independent, unofficial project inspired by the classic Time Pilot arcade game.

It is not affiliated with, endorsed by, or sponsored by Konami or the original game's rights holders.

All third-party trademarks, artwork, music, and other assets remain the property of their respective owners and are subject to their applicable licences.

## 🚀 The Future of Time Pilot

Time Pilot began as an unfinished browser-game experiment in 2012.

Time Pilot Evolved is the next chapter: an opportunity to take that original idea beyond its traditional arcade roots, introduce new mechanics, bring players together, and explore entirely new eras.

**Same arcade spirit. New possibilities. Evolved.**
