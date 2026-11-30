# Mis Mangas

> Final project of the **Swift Developer Program 2026** (Apple Coding Academy), Premium level. Graded **9.0 / 10** (Sobresaliente).

A universal app to browse a catalog of more than 64,000 manga, search and filter it, and keep your own collection (volumes owned, volume you're reading, completed series) with cloud sync, a companion Apple Watch app and a reading widget.

| Platform | Minimum version | What it does |
|---|---|---|
| iOS / iPadOS | 27.0 | Catalog, search and filters, detail, local and cloud collection, account, Spanish and English |
| watchOS | 27.0 | Reading list with covers; move the current volume up or down; synced with the iPhone |
| Widget (iOS) | 27.0 | Manga you're reading and your progress in five families (Home Screen and Lock Screen); tapping opens the detail |

Swift 6 (strict concurrency), SwiftUI, SwiftData, `URLSession`, WidgetKit, WatchConnectivity and Swift Testing. **No third-party libraries.**

## Delivery documents

Both documents are in Spanish.

| Document | What's in it |
|---|---|
| [User manual](Entrega/Manual%20de%20usuario%20-%20Mis%20Mangas.pdf) | Step-by-step guide to using and reviewing the app (13 pages): catalog and filters, search by title, author and criteria, detail and first collection entry, collection, volumes and progress, offline use, account and sync, Apple Watch, widgets, and help and review |
| [Project map](Entrega/Mapa%20del%20proyecto%20-%20Mis%20Mangas.pdf) | High-level decision diagram with the three flows: sign-in and navigation, local save and sync, watch and widget |

Architecture, decisions and how to build and test are further down in this README.

## Video: the app on an iPhone Duo

A minute and a half on a real **iPhone Duo** (iOS 27), the newly announced model: catalog as grid and list, the All / Top picker, the detail column in landscape, and My Collection. It's the same binary that runs on every other device, with no screen-specific tweaks: the interface adapts through `NavigationSplitView` and `TabView` with `.sidebarAdaptable`.

[![Mis Mangas on an iPhone Duo](Screenshots/iphone-duo-poster.png)](Screenshots/iphone-duo.mp4)

▶ [Watch the video (MP4, 1280×720, 54 MB)](Screenshots/iphone-duo.mp4)

## Screenshots

| iPhone · Catalog | iPhone · Detail | iPhone · My Collection | iPhone · Spanish |
|---|---|---|---|
| ![Catalog](Screenshots/iphone-catalog.png) | ![Detail](Screenshots/iphone-detail.png) | ![My Collection](Screenshots/iphone-collection.png) | ![Catalog in Spanish](Screenshots/iphone-spanish.png) |

| iPhone · Genre filter | iPhone · Collection editor | iPhone · Profile |
|---|---|---|
| ![Action filter](Screenshots/iphone-filter.png) | ![Editor](Screenshots/iphone-editor.png) | ![Profile](Screenshots/iphone-profile.png) |

| iPad · Sidebar and list | iPad · List and detail | iPad · My Collection |
|---|---|---|
| ![iPad catalog](Screenshots/ipad-sidebar.png) | ![iPad detail](Screenshots/ipad-detail.png) | ![iPad collection](Screenshots/ipad-collection.png) |

| Apple Watch · Reading list | Apple Watch · Detail | Widget · Home (medium and large) | Widget · Small | Widget · Lock Screen |
|---|---|---|---|---|
| ![Watch list](Screenshots/watch-list.png) | ![Watch detail](Screenshots/watch-detail.png) | ![Widgets](Screenshots/widget-home.png) | ![Small widget](Screenshots/widget-small.png) | ![Lock Screen](Screenshots/widget-lockscreen.png) |

## Requirements

- **Xcode 27** (Swift 6.2 toolchain) with the iOS 27 and watchOS 27 simulators.
- Access to the course API (`https://mymanga-acacademy-5607149ebe3d.herokuapp.com`). Only user sign-up needs the academy's `App-Token`; catalog, search and sign-in don't.
- A local `Secrets.xcconfig` file (not in git), explained below.

## Getting started

1. Clone the repository and open `Mis Mangas.xcodeproj`.
2. Create the secrets file from the template:

   ```bash
   cp "Mis Mangas/Config/Secrets.example.xcconfig" "Mis Mangas/Config/Secrets.xcconfig"
   ```

   Edit `Mis Mangas/Config/Secrets.xcconfig` and set `APP_TOKEN` to the API token. The build exposes it to the app through the `AppToken` key in `Info.plist`; it's never written in code or logs. Without it the app still works (catalog, search, local collection, sign-in), but creating new accounts fails.
3. Pick a scheme and run (⌘R):

   | Scheme | Destination | What it launches |
   |---|---|---|
   | `Mis Mangas` | iPhone or iPad | The app (with the watch app and the widget embedded) |
   | `Mis Mangas Watch App` | Apple Watch paired with an iPhone | The watch app |
   | `Mis Mangas WidgetExtension` | iPhone | The widget in the gallery |

4. Tests (⌘U with the `Mis Mangas` scheme): the `Mis Mangas.xctestplan` plan runs the app suite with coverage on; the watch scheme runs its own. Tests don't touch the network: the transport is replaced by a `URLProtocol` serving responses captured from the API.

The cloud collection needs an account: create one from the welcome screen (email and a password of at least 8 characters) or sign in with an existing one. You can also continue without an account: the collection is saved on the device and uploaded when you sign in.

## Features by assignment level

| Level | What it includes |
|---|---|
| **Basic** | Paginated catalog (list and grid) with cover, title, author and score; All / Top picker; detail with cover, alternative titles, status, years, volumes, chapters, authors, genres, themes, demographic and synopsis; local collection (volumes owned, volume being read, complete collection); iPhone and iPad |
| **Intermediate** | Filters by genre, theme, demographic and author; text search with suggestions; combined advanced search (title, author, genres, themes, demographics); tappable tags in the detail |
| **Advanced** | Real sign-up and sign-in; 24 h JWT in the Keychain with proactive refresh; collection synced to the cloud through a pending-operations queue (outbox) and deterministic reconciliation; guest mode that merges on sign-in |
| **Deluxe** | Apple Watch app (reading list, move volume up or down, two-way sync over WatchConnectivity); reading widget in five families with a deep link to the detail |
| **Premium** | Spanish and English (plus Latin American Spanish); WCAG 2.2 AA accessibility (VoiceOver, Dynamic Type up to AX5, measured contrast, Reduce Motion); icon made with Icon Composer and a launch screen; 0 warnings; 779 tests with per-layer coverage above the thresholds |

## Architecture

```mermaid
flowchart LR
    API["REST API"] <--> NET["Networking · @APIActor<br/>NetworkInteractor · MangaRepository<br/>CollectionRepository · Security (JWT, Keychain)"]
    NET --> SVC["Services<br/>MangaSyncService · SyncCoordinator<br/>WatchSyncService · ReadingWidgetService"]
    SVC --> ACT["MangaSyncActor (@ModelActor)<br/>single write point"]
    ACT --> DB[("SwiftData · App Group<br/>Manga · Author · CatalogEntry<br/>UserCollectionEntry · PendingOperation")]
    DB --> UI["SwiftUI · @MainActor<br/>@Query in views<br/>ViewModels hold control state only"]
    UI --> SVC
    DB -.-> WIDGET["Widget<br/>FetchDescriptor · no network"]
    SVC <-->|WatchConnectivity| WATCH["Apple Watch<br/>own store"]
```

| Layer | Main types | Isolation |
|---|---|---|
| Network | `NetworkInteractor`, `MangaRepository`, `CollectionRepository`, `SecurityData` / `Security`, `SecKeyStore` | `@APIActor` (Keychain: `Sendable`) |
| Orchestration | `MangaSyncService`, `SyncCoordinator`, `TaxonomyCacheActor`, `WatchSyncService`, `ReadingWidgetService`, `CoverCacheService` | stateless `struct` / `actor` |
| Persistence | `MangaSyncActor`, `PersistenceController`, `MangaSchemaV1`, five `@Model` types | `@ModelActor` |
| Presentation | `SessionViewModel`, `CatalogViewModel`, `CollectionViewModel`, `MangaDetailViewModel`; views per screen in `Features/` | `@MainActor` |
| Bridges | `WatchSessionBridge` (`WCSession`), `ReadingTimelineProvider` (WidgetKit) | Set by Apple |

The ideas behind it:

- **SwiftData is the UI's source of truth.** Each catalog page is persisted and indexed by query mode (`CatalogEntry(modeKey, ordinal)`), so views read with `@Query` in server order and a catalog you've already visited works offline. The detail is cached for 24 h.
- **A single write point.** Only `MangaSyncActor` writes to the store; each method is one transaction with one `save()`. A collection edit saves the entry and its pending operation in the same transaction.
- **The outbox is the only channel to the server.** Sync drains pending operations in order (three retries on network failures or 5xx, then blocked) and then applies the remote snapshot, respecting whatever is still pending. Each operation remembers the account that made it: guest operations are adopted on sign-in.
- **24 h JWT with proactive refresh.** The token lives in the Keychain (`AfterFirstUnlockThisDeviceOnly`); before each authenticated call, `exp` is checked locally and the token is refreshed if it has less than 23 h left. Nothing is retried after a 401.
- **The watch has its own store.** watchOS doesn't share containers with the iPhone: the watch receives a snapshot of the reading list through `applicationContext` and sends each change back with `sendMessage` and `transferUserInfo`.
- **Widget without network.** It reads the same store through the App Group with `FetchDescriptor` and `fetchLimit`; covers are written to a shared file cache after each sync pass, and the widget reloads then.
- **Strict Swift 6.** `async/await` and actors; no GCD, no Combine, no `@unchecked Sendable`. Explicit dependencies through `AppDependencies`.

### The four flows, briefly

- **Sign-in and refresh.** `Security.login` calls `POST /users/jwt/login` with Basic auth, checks the `exp` of the JWT it gets back and stores token and email in the Keychain (`SecKeyStore`). Before each call to `/collection`, `validToken()` reads the token: with less than 23 h left it calls `POST /users/jwt/refresh` and stores the new one; if it's expired or unreadable, it's deleted and the app returns to the welcome screen. At launch, `SessionViewModel.restoreSession()` tries that refresh; a network failure keeps the session, a server rejection expires it.
- **Collection and reconciliation.** Saving in the editor calls `MangaSyncActor.saveCollectionEntry`, which writes the entry and a `PendingOperation` in the same transaction. `SyncCoordinator` serializes the passes of `MangaSyncService.synchronizeCollection()`: it drains the active account's pending operations in order (`POST` or `DELETE /collection/manga`), retries network failures or 5xx three times and then blocks, drops and reports 4xx, and expires the session on 401/403; then `GET /collection/manga` and `applyRemoteSnapshot`, which respects manga with a pending operation. Operations made as a guest are adopted on sign-in and sent first.
- **Apple Watch.** `WatchSyncService` publishes a `ReadingSnapshot` (up to 50 manga being read) through `updateApplicationContext` when the session activates, when the watch becomes reachable again and after each sync pass. The watch applies it to its own store entry by entry and sends each change back as a `ReadingUpdate` with `sendMessage` and `transferUserInfo`; the iPhone applies it only if it's newer than the last edit, and queues a sync.
- **Widget.** After each pass, `ReadingWidgetService` reads the six most recent manga being read, writes their covers as JPEG to the App Group cache (`CoverCacheService`) and calls `WidgetCenter.reloadTimelines`. `ReadingTimelineProvider` opens the same container and queries with `FetchDescriptor` and `fetchLimit`; it has no network. Tapping the widget opens `mismangas://manga/{id}`, which `MangaDeepLink` validates and `MyCollectionView` resolves.

### What's not here, and why

| Missing | Reason |
|---|---|
| Abstract HTTP client, `Endpoint`, interceptors | `URLSession` plus a three-method protocol covers everything; an interceptor that reacts to 401 isn't needed when the client reads `exp` and refreshes ahead of time |
| `UseCases`, `Stores`, parallel entities | The `@Model` types are the domain; services exist only where network and persistence have to be orchestrated together |
| Combine, GCD, completion handlers | Strict Swift 6 with `async/await`; the two exceptions (`WCSessionDelegate`, `TimelineProvider`) are imposed by Apple |
| `ObservableObject`, `NavigationView`, custom routers, device detection | `@Observable`, `NavigationStack`, adaptive `NavigationSplitView` and `TabView` with `.sidebarAdaptable` |
| App Group or Keychain shared with the watch | watchOS doesn't share containers with the iPhone |
| CloudKit, third-party libraries | The cloud is the course API; Apple frameworks only |
| XCTest, UI tests | Swift Testing; the interface is checked with `#Preview` and in the simulator |

## Architecture decisions (summary)

| Topic | Decision |
|---|---|
| Stack | Strict Swift 6, SwiftUI, SwiftData, Swift Testing, no third parties |
| Identifiers | bundle `cloud.manuelalvarez.Mis-Mangas`, App Group for app + widget only, no Keychain Sharing |
| Network layer | `@APIActor` + `NetworkInteractor` + `URLRequest.request(token:)`; no abstract HTTP client |
| Persistence | `ModelContainer` boots with a `Result`, no `fatalError`; in-memory container for previews and tests |
| Collection | Reconciliation: the outbox is the only channel, atomic actor writes, operations with an owner |
| Apple Watch | WatchConnectivity + its own store |
| Previews | Sample data in `PreviewContainer`, with the real network for covers |
| Widget | cover cache in the App Group, reload per pass, deep link `mismangas://manga/{id}` |
| Catalog | Persisted with an index per mode; views receive only `Manga` |
| Visual system | ten color tokens across four appearances, grid with a score badge |
| Navigation | adaptive `NavigationSplitView` for list/detail; the list owns the selection; forms as sheets with `NavigationStack` |
| Authentication | 24 h JWT from `/users/jwt/*` in the Keychain with proactive refresh (the collection rejects the session token) |

## Language

The app, the watch app and the widget are in **English and Spanish** (with an `es-419` variant) and follow the system language. To use another language only in Mis Mangas: Settings → Apps → Mis Mangas → Language; the app has no picker of its own. Data from the API (titles, synopses, authors, genres, themes and demographics) is shown as delivered, in English, in both languages.

Strings are written as English literals in code, and the build extracts them to `Localizable.xcstrings`; translations are added in Xcode's editor.

## Accessibility

Audited screen by screen against WCAG 2.2 AA:

- Labels and hints on every control; list rows combined into a single element; decorative images hidden; header and selected traits on chips and headers.
- Dynamic Type checked up to AX5 in catalog, detail, editor and collection (the volume grid recomputes its height when the size changes).
- Contrast ≥ 4.5:1 measured per pixel for every color token in light, dark and increased contrast; form headers and footers with their own color.
- VoiceOver announcements on save, delete and failed sign-up; Reduce Motion swaps the zoom for a fade; Reduce Transparency makes loading layers opaque.

## Performance

Instrumented with `OSSignposter` (intervals `app.launch`, `catalog.page`, `detail.open`, `sync.collection`, `widget.timeline`). Measured: syncing 50 entries in 0.025 s and 500 in 0.396 s (performance test with a simulated transport); the widget with six covers uses 3 MiB persistent. Covers go through a 50 MB in-memory cache with deduplicated downloads that are cancelled when the cell disappears. The detail is served from the store when the cache is less than 24 h old. Cold launch, scrolling and opening the detail weren't measured with Instruments for this delivery; the intervals are ready for it.

## Tests

- **Swift Testing** (`@Test`, `#expect`, `#require`): 735 tests in the app and 44 in the watch app, all green, with no XCTest and no UI tests.
- **No real network.** `URLSessionMockInterface` (`URLProtocol`) responds with JSON fixtures captured from the API; test tokens are generated in the test. The full pipeline runs (request → decoding → mapping → persistence) over a simulated transport.
- **Real persistence in memory.** Actor and service tests use the production `MangaSyncActor` on an in-memory container and check the result with a fresh read of the store.
- **Coverage by folder** (project thresholds in parentheses): Networking 91% (85), Repositories 99% (85), Services 95% (80), Persistence 87% (80), ViewModels 95% (75). Excluded because they depend on frameworks that can't be simulated: `SecKeyStore`, `WatchSessionBridge`, `ReadingTimelineProvider`.

## Repository layout

```
Mis Mangas/                 iOS/iPadOS app: App/ · Domain/ · Networking/ · Repositories/ · Persistence/ · Services/ · ViewModels/ · Features/ · Components/ · WatchConnectivity/ · WidgetSupport/ · Diagnostics/ · Preview/ · Resources/ · Config/
Mis MangasTests/            app suite (Swift Testing), fixtures in Resources/, test doubles in Support/
Mis Mangas Watch App/       watchOS app (shares domain, schema, actor and bridge through target membership)
Mis Mangas Watch AppTests/  watch suite
Mis Mangas Widget/          Widget Extension (`Mis Mangas WidgetExtension`)
Screenshots/                iPhone, iPad, Apple Watch and widget screenshots used by this README, and the iPhone Duo video
Entrega/                    user manual and project map (PDF, in Spanish)
```

## Credits

- API and assignment: **Apple Coding Academy** (Swift Developer Program 2026).
- Author: Manuel Alvarez.
