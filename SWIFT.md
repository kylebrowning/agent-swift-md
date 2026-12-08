---
version: 1.0
name: SWIFT.md
description: Architecture rules for Swift and SwiftUI apps and their Swift servers. Clear boundaries, simple SwiftUI, and tests at every layer.
source: https://kylebrowning.com/posts
platform:
  ios: "27.0"
  swiftTools: "6.4"
  languageMode: 6
  strictConcurrency: complete
# Ask the user for each "ask" value one time. Record the answers as section 0 says.
choices:
  backend: ask      # vapor | hummingbird | existing | none
  uiTesting: ask    # grantiva | maestro | both
fixed:
  unitTests: swift-testing
  release: asc
  dependencies: closure-structs
  state: observable-stores
  navigation: screen-enum
  previewApps: required
forbidden:
  - view-models
  - mvvm
  - tca
  - coordinators
  - di-frameworks
  - protocols-for-dependencies
  - singletons
  - shared-instances
  - gcd
  - xctest-for-unit-tests
---

# SWIFT.md

This file tells an AI coding agent how to build Swift apps in this style. Read all of it before you write code. Every rule is a hard rule. If a rule and a request do not agree, stop and ask the user.

Each rule has an ID, for example `S3`. Use the ID when you explain a change or a review comment.

## 0. Before you start

Ask the user these questions one time for each project. Record the answers in one of these places:

- If this file is a copy in the project, write the answers in the `choices` block above.
- If you read this file from a URL, write the answers in the project's `AGENTS.md` or `CLAUDE.md`, under the heading `SWIFT.md choices`. Read that heading first in later sessions, and do not ask again.

1. **Backend.** "Does the app talk to a server? If it does, is it a new Swift server in Vapor, a new Swift server in Hummingbird, or an existing server?" A backend is not required. Use the answer to select the sections:

   | Answer | `choices.backend` | Models | Server rules |
   | --- | --- | --- | --- |
   | New Vapor server | `vapor` | Section 4, case A | Section 11 and 11A |
   | New Hummingbird server | `hummingbird` | Section 4, case A | Section 11 and 11B |
   | Existing server in any language | `existing` | Section 4, case B | Section 11C only |
   | No server | `none` | Section 4, case C | None |

2. **UI tests.** "Which UI test mode do you want: Grantiva with injected stateful mocks, Maestro against a real backend, or both?" The answer selects section 10A, section 10B, or both. If `choices.backend` is `none`, do not ask. Use 10A.

Do not ask about other tools. Section 13 gives examples only.

## 1. Overview

The app is a set of small modules with one direction of dependency. Each module has one job.

- **Services** are structs of `@Sendable` closures. A service is the only thing that changes app state.
- **Stores** are `@MainActor @Observable` classes. A service owns its store. Views read the store.
- **Views** read state and call service closures. Views contain no business logic.
- **The environment** carries services. Every service has a `.live`, `.mock`, `.preview` and `.unimplemented` value.
- **Navigation** is data. One `Screen` enum names every screen.
- **Tests** replace closures. Tests do not need protocols, frameworks, or a server.

**Key characteristics:**

- There are no view models. The store is the view model.
- There are no protocols for dependencies. A struct with different closures is a different implementation.
- There are no singletons and no `.shared` instances.
- The compiler enforces the boundaries. A feature cannot import a module that it does not declare.
- Each feature runs alone in its own preview app.

The data flow is one direction:

```
User action → service closure → store update → @Observable → SwiftUI renders again
```

## 2. Platform and language

- **P1.** Set the deployment target to iOS 27. Do not add availability checks for older systems.
- **P2.** Use Swift tools version 6.4 and the Swift 6 language mode in every target.
- **P3.** Set strict concurrency to complete everywhere.
- **P4.** Do not use `@unchecked Sendable` or `nonisolated(unsafe)` unless a comment on the same declaration says why it is safe.
- **P5.** Use `async`/`await`. Do not use GCD, `DispatchQueue`, or completion handlers in new code.
- **P6.** `@State` is a macro in SDK 27. If `init` sets a `@State` property, do not also give the property an initial value at its declaration.

## 3. Module layout

The app is one or more local Swift packages. The app target only puts the modules together.

```
Common   (Env, Logger, Toolkit, DesignSystem, Strings)   depends on no app module
   ↑
Api      (<Domain>Api: API models and endpoints)         depends on Common
   ↑
Domain   (<Domain>Domain: models, services, stores, mocks) depends on Api and Common
   ↑
Feature  (<Domain>Feature: SwiftUI views)                depends on Domain and Common
   ↑
App      (AppFeature and the app target)                 depends on Features and Domains
```

- **M1.** Make each layer a separate SPM target. Dependencies go up only.
- **M2.** A Feature module imports Domain and Common. It never imports an Api module.
- **M3.** A Feature module never imports another Feature module. The App layer connects features.
- **M4.** A Domain module can import another Domain module. A Feature module cannot import another Feature module.
- **M5.** If two or more packages use a type, put it in Common. If one package uses it, keep it in that package.
- **M6.** Give every feature module an executable preview app target (section 9).
- **M7.** Put each third-party SDK in its own `<Name>Live` target. Only the app target links it. Widgets and extensions never link it.
- **M8.** Use `Target.Dependency` constants in `Package.swift`. Do not repeat raw strings.
- **M9.** Start with one package. Split into more packages only when one manifest is hard to read, or when two teams own different features.

```swift
// swift-tools-version: 6.4
import PackageDescription

let package = Package(
    name: "LandmarksPackage",
    platforms: [.iOS(.v27)],
    products: [
        .library(name: "LandmarksDomain", targets: ["LandmarksDomain"]),
        .library(name: "LandmarksFeature", targets: ["LandmarksFeature"]),
    ],
    dependencies: [.package(path: "../CommonPackage")],
    targets: [
        .target(name: "LandmarksApi", dependencies: [.toolkit]),
        .target(name: "LandmarksDomain", dependencies: [.landmarksApi, .toolkit, .env]),
        .target(name: "LandmarksFeature", dependencies: [.landmarksDomain, .designSystem, .strings]),
        .executableTarget(name: "LandmarksPreviewApp", dependencies: [.landmarksFeature, .landmarksDomain]),
        .testTarget(name: "LandmarksDomainTests", dependencies: [.landmarksDomain]),
    ]
)

extension Target.Dependency {
    static let env = Self.product(name: "Env", package: "CommonPackage")
    static let toolkit = Self.product(name: "Toolkit", package: "CommonPackage")
    static let designSystem = Self.product(name: "DesignSystem", package: "CommonPackage")
    static let strings = Self.product(name: "Strings", package: "CommonPackage")
    static let landmarksApi: Self = "LandmarksApi"
    static let landmarksDomain: Self = "LandmarksDomain"
    static let landmarksFeature: Self = "LandmarksFeature"
}
```

## 4. Models

There are two cases. Select the case from the source of the API.

**Case A: you own a Swift backend.** A `Shared` package holds the API contract. The server and the app both import it.

- **D1.** Put each request and response type in `Shared` one time. To change the contract, change it there. Never add a parallel type on the client or the server.
- **D2.** Make each shared type a `public struct` that is `Codable, Sendable, Equatable`, with an explicit `public init`. `Shared` imports Foundation only.
- **D3.** Use one encoder and one decoder for both sides. Define them in `Shared`. Use ISO 8601 dates and `.sortedKeys`.
- **D4.** Decode an unknown enum value to `.unknown(String)`. Never throw for an unknown value.
- **D5.** Put validation in `Shared` (for example `SiteConfig.validate()`), so that the app and the server use the same rules.
- **D6.** In this case, features can use the shared types directly. Do not make a domain copy of a shared type.

**Case B: the app uses an existing server that is not in this repo, or that is not in Swift.** Make two model layers and a mapping between them.

- **D7.** An API model matches the server exactly. Its properties are optional. Its enums have an `unknown` case. Its name ends in `ApiModel`.
- **D8.** A domain model has the types that the app needs: `UUID` and not `String`, real enums, and no optionals unless the value is optional in the domain.
- **D9.** Put the mapping in an extension on the API model in the Domain module: `var domainModel: Landmark?`. Return `nil` for a record that is not valid.
- **D10.** Map lists with `compactMap(\.domainModel)`. A bad record never gets to a view.
- **D11.** For writes, make a `Create<X>Request` or `Update<X>Request` type. Never send an API response model back to the server.

```swift
public protocol ApiModel: Codable, Hashable, Sendable {}
public protocol DomainModel: Hashable, Sendable {}

public struct LandmarkApiModel: ApiModel {
    public let id: String
    public let name: String?
    public let category: CategoryApiModel?
}

extension LandmarkApiModel {
    /// Returns nil when a required field is missing. The list then skips this record.
    public var domainModel: Landmark? {
        guard let id = UUID(uuidString: id),
              let name = name?.trimmingCharacters(in: .whitespaces), !name.isEmpty,
              let category = category?.domainModel
        else { return nil }
        return Landmark(id: id, name: name, category: category)
    }
}
```

**Case C: there is no server.** The app has no Api module. Domain models are the only models.

- **D14.** The `.live` value of a service wraps local storage or a system framework, for example the file system, HealthKit or CloudKit. Never call these frameworks from a view.
- **D15.** Keep `.mock`, `.preview` and `.unimplemented` for every service. Tests and UI flows use them the same way as in the other cases.
- **D16.** If a server becomes necessary later, add an Api module under Domain. Views and stores do not change.

**All cases:**

- **D12.** Put business logic in computed properties on the model, for example `displayTitle`. Do not put it in a view.
- **D13.** Server row types (database records) stay on the server. A route never returns a row type.

## 5. Services and stores

A service is a struct of closures. It owns a store. The closures do the work and update the store. Views read the store.

- **S1.** Make every dependency a `public struct ...: Sendable` with `@Sendable` closure properties. Never make a protocol for a dependency.
- **S2.** Give each service a `let store`. The store is a `@MainActor @Observable public final class`.
- **S3.** Make every stored property of a store `public private(set)`. Only the store's `set...` methods change state. Only service closures call those methods.
- **S4.** Give each store a `nonisolated public init()`. This lets `static let unimplemented` compile.
- **S5.** Keep async state in `LoadingState<T>`. Primary content in a view must switch on it.
- **S6.** Make service closures `async throws`. If a closure fails, the service records the error in the store and then throws it again. A view can then use `try?`, because the store already shows the error.
- **S7.** A store never replaces data that is on screen with a loading state or an error state. If data is loaded, put a new error in `lastError` and keep the data.
- **S8.** If a load is cancelled, restore the state from before the load. A cancellation is not an error.
- **S9.** Every load closure takes a `CachePolicy`. Use `.cacheElseFetch` from `.task`. Use `.networkOnly` for pull to refresh.
- **S10.** A mutation writes its result to the cache. It also removes the cache keys that it makes stale.
- **S11.** Write the store and cache logic one time, in a private `init` that takes raw fetch closures. Then `.live` and `.mock` are different only in how they fetch.
- **S12.** Give every service these four static values:
  - `.live(...)`: the real implementation.
  - `.mock(backend:)`: stateful, with simulated latency. It uses a shared `MockBackend` actor.
  - `.preview(_ scenario:)`: `@MainActor`, no latency, with the store seeded immediately.
  - `.unimplemented`: every closure calls `fatalError("unimplemented: <Service>.<closure>")`.
- **S13.** A service does not import or call another service. If service A must react to service B, give `.live` and `.mock` a callback parameter, for example `onChange`.
- **S14.** Never call `Date()` in logic or in views. Use `ClockService.now()`.
- **S15.** Use these verbs in closure names: `load` reads through the cache, `fetch` always calls the network, `get` reads memory only.

```swift
public enum LoadingState<Value: Sendable>: Sendable {
    case idle
    case loading
    case loaded(Value)
    case failed(AppError)

    public var value: Value? { if case .loaded(let value) = self { value } else { nil } }
    public var isLoading: Bool { if case .loading = self { true } else { false } }
}

public enum CachePolicy: Sendable, Equatable {
    case cacheThenFetch     // Show the cache now, then fetch.
    case cacheElseFetch     // Use the cache if it is not expired. Otherwise fetch.
    case networkOnly        // Always fetch. Use for pull to refresh and after mutations.
    case cacheOnly          // Never fetch.
    case networkElseCache   // Fetch. If the fetch fails, use the cache, also if it is expired.
}
```

```swift
@MainActor
@Observable
public final class LandmarkStore {
    public private(set) var landmarks: LoadingState<[Landmark]> = .idle
    public private(set) var lastError: AppError?

    nonisolated public init() {}

    public var featured: [Landmark] { landmarks.value?.filter(\.isFeatured) ?? [] }

    func setLoading() {
        // Keep data that is on screen (S7).
        if landmarks.value == nil { landmarks = .loading }
    }
    func setLandmarks(_ value: [Landmark]) { landmarks = .loaded(value); lastError = nil }
    func setError(_ error: AppError) {
        if landmarks.value == nil { landmarks = .failed(error) } else { lastError = error }
    }
    func restore(_ state: LoadingState<[Landmark]>) { landmarks = state }
}
```

```swift
public struct LandmarkService: Sendable {
    public let store: LandmarkStore
    public var load: @Sendable (_ policy: CachePolicy) async throws -> Void
    public var toggleFavorite: @Sendable (_ id: Landmark.ID) async throws -> Void
}

extension LandmarkService {
    /// Builds the closures that update the store and the cache (S11).
    init(
        cache: CacheService,
        fetchAll: @escaping @Sendable () async throws -> [Landmark],
        sendToggle: @escaping @Sendable (Landmark.ID) async throws -> Landmark
    ) {
        let store = LandmarkStore()
        self.init(
            store: store,
            load: { policy in
                let before = await store.landmarks
                await store.setLoading()
                do {
                    try await cache.load(Keys.all, ttl: .seconds(300), policy: policy, fetch: fetchAll) {
                        await store.setLandmarks($0)
                    }
                } catch is CancellationError {
                    await store.restore(before)
                    throw CancellationError()
                } catch {
                    await store.setError(AppError(error))
                    throw error
                }
            },
            toggleFavorite: { id in
                _ = try await sendToggle(id)
                await cache.remove(Keys.all)
                let all = try await fetchAll()
                await cache.store(all, for: Keys.all, ttl: .seconds(300))
                await store.setLandmarks(all)
            }
        )
    }

    public static func live(client: APIClient, cache: CacheService) -> Self {
        Self(
            cache: cache,
            fetchAll: { try await client.send(LandmarkEndpoints.list()).compactMap(\.domainModel) },
            sendToggle: { id in
                guard let landmark = try await client.send(LandmarkEndpoints.toggleFavorite(id)).domainModel
                else { throw AppError.invalidData }
                return landmark
            }
        )
    }

    /// Stateful. A change on one screen shows on every screen that uses the same backend.
    public static func mock(backend: MockBackend, cache: CacheService) -> Self {
        Self(
            cache: cache,
            fetchAll: { try await backend.delay(); return await backend.landmarks() },
            sendToggle: { id in try await backend.delay(); return try await backend.toggleFavorite(id) }
        )
    }

    @MainActor
    public static func preview(_ scenario: MockScenario = .standard) -> Self {
        let service = mock(backend: MockBackend(scenario, latency: .zero), cache: .memory())
        service.store.setLandmarks(scenario.landmarks)
        return service
    }

    public static let unimplemented = Self(
        store: LandmarkStore(),
        load: { _ in fatalError("unimplemented: LandmarkService.load") },
        toggleFavorite: { _ in fatalError("unimplemented: LandmarkService.toggleFavorite") }
    )
}
```

### Errors

- **E1.** Use one `AppError: Error, Sendable, Equatable`. It has a `message` for logs and a `displayMessage: LocalizedStringResource` for views.
- **E1a.** If `error` is already an `AppError`, `AppError(error)` returns it with no change. Do not wrap an `AppError` in another `AppError`.
- **E2.** Views show `displayMessage`. Views never show `localizedDescription` or a raw server message.
- **E3.** If a mutation fails, record the error by item ID in the store, for example `actionErrors[id]`. Do not put it in the `LoadingState` of the screen.

## 6. Environment

- **V1.** Give each service its own `@Entry` key. The default value is `.unimplemented`. A missing injection then stops the app immediately with a clear message.
- **V2.** Never use `nil` as a default for a service key.
- **V3.** Collect all services in a `Services` struct with the same four static values.
- **V4.** Inject services one time, at the root, with `.services(_:)`. Previews and preview apps use the same modifier.
- **V5.** If you add a service, do these four steps in the same change:
  1. Add an `@Entry` key.
  2. Add a property to `Services`.
  3. Add the service to `.live`, `.mock`, `.preview` and `.unimplemented` of `Services`.
  4. Add a line to the `.services(_:)` modifier.

```swift
extension EnvironmentValues {
    @Entry public var landmarkService: LandmarkService = .unimplemented
    @Entry public var reservationService: ReservationService = .unimplemented
}

public struct Services: Sendable {
    public var landmarks: LandmarkService
    public var reservations: ReservationService
}

extension View {
    public func services(_ services: Services) -> some View {
        environment(\.landmarkService, services.landmarks)
            .environment(\.reservationService, services.reservations)
    }
}
```

```swift
@main
struct LandmarksApp: App {
    let services: Services

    init() {
        #if UI_TESTING
        services = .mock(scenario: .fromLaunchArguments())
        #else
        services = .live(baseURL: AppConfig.apiBaseURL)
        #endif
    }

    var body: some Scene {
        WindowGroup {
            RootView()
                .services(services)
        }
    }
}
```

## 7. Views

- **W1.** Never make a view model. A view reads its store from the service in the environment.
- **W2.** A view does three things: it reads state, it shows UI, and it calls service closures for user actions.
- **W3.** Load data in `.task` with `.cacheElseFetch`. Refresh with `.refreshable` and `.networkOnly`.
- **W4.** Switch on `LoadingState` for primary content. Show `ContentUnavailableView` for an empty state and for an error state.
- **W5.** Make a subview a separate `struct`. Do not make it a computed property that returns `some View`.
- **W6.** Give a subview only the values that it needs. Do not give it a whole store or a whole service.
- **W7.** Give every interactive element an `accessibilityIdentifier` in lowerCamelCase, for example `reserveVisit`. If the element repeats, add the value: `favorite-\(landmark.id)`.
- **W8.** Put every user-facing string in the String Catalog. Use `LocalizedStringResource` in APIs that take text. Do not put text literals in views.
- **W9.** Do not use controls that do nothing. Do not show hardcoded values as if they are real data.
- **W10.** Give every view a `#Preview` that uses `.services(.preview(...))`. Add a preview for the empty state and for the error state.

```swift
public struct LandmarkListView: View {
    @Environment(\.landmarkService) private var service
    let onOpen: (Landmark.ID) -> Void

    public init(onOpen: @escaping (Landmark.ID) -> Void) {
        self.onOpen = onOpen
    }

    public var body: some View {
        Group {
            switch service.store.landmarks {
            case .idle, .loading:
                ProgressView()
                    .accessibilityIdentifier("landmarksLoading")
            case .failed(let error):
                ContentUnavailableView("Unable to Load", systemImage: "exclamationmark.triangle",
                                       description: Text(error.displayMessage))
            case .loaded(let landmarks):
                LandmarkList(landmarks: landmarks, onOpen: onOpen)
            }
        }
        .task { try? await service.load(.cacheElseFetch) }
        .refreshable { try? await service.load(.networkOnly) }
    }
}

#Preview("Loaded") { LandmarkListView(onOpen: { _ in }).services(.preview(.standard)) }
#Preview("Empty") { LandmarkListView(onOpen: { _ in }).services(.preview(.empty)) }
#Preview("Error") { LandmarkListView(onOpen: { _ in }).services(.preview(.offline)) }
```

## 8. Navigation

- **N1.** Put one `Screen` enum in `AppFeature`. It has one case for each feature and a nested enum for the screens of that feature.
- **N2.** Make `Screen` `Hashable, Codable, Sendable`. Associated values are IDs or small value types.
- **N3.** Map screens to views in one place: `DestinationContent`. Register it one time for each stack with `.screenDestination(navigator:)`.
- **N4.** A feature view does not know about `Screen`. It takes closures such as `onOpen`. `DestinationContent` gives it closures that change the path.
- **N5.** A feature view never makes its own `NavigationStack`. Only the App layer makes stacks.
- **N6.** Keep navigation state in a `@MainActor @Observable final class Navigator`: the selected tab, one path for each tab, and the sheet. Never use a global navigator.
- **N7.** To go back to the root, set the path to `[]`. To open a deep link, convert the URL to `[Screen]` and set the path.
- **N8.** If navigation goes back to a screen, the screen must not fetch again or show a spinner. `.cacheElseFetch` does this.
- **N9.** Do not use TCA or coordinators.

```swift
public enum Screen: Hashable, Codable, Sendable {
    case landmarks(LandmarksScreen)
    case reservations(ReservationsScreen)

    public enum LandmarksScreen: Hashable, Codable, Sendable {
        case detail(Landmark.ID)
        case category(Category)
    }
    public enum ReservationsScreen: Hashable, Codable, Sendable {
        case detail(Reservation.ID)
        case confirmation(Reservation.ID)
    }
}

@MainActor
@Observable
final class Navigator {
    var tab: Tab = .landmarks
    private(set) var paths: [Tab: [Screen]] = [:]
    var sheet: Screen?

    func path(for tab: Tab) -> Binding<[Screen]> {
        Binding(get: { self.paths[tab, default: []] }, set: { self.paths[tab] = $0 })
    }
    func push(_ screen: Screen) { paths[tab, default: []].append(screen) }
    func popToRoot() { paths[tab] = [] }
}

struct DestinationContent: View {
    let screen: Screen
    let navigator: Navigator

    var body: some View {
        switch screen {
        case .landmarks(.detail(let id)):
            LandmarkDetailView(id: id, onReserve: { navigator.push(.reservations(.confirmation($0))) })
        case .landmarks(.category(let category)):
            CategoryView(category: category, onOpen: { navigator.push(.landmarks(.detail($0))) })
        case .reservations(.detail(let id)):
            ReservationDetailView(id: id)
        case .reservations(.confirmation(let id)):
            ConfirmationView(id: id, onDone: { navigator.popToRoot() })
        }
    }
}

extension View {
    func screenDestination(navigator: Navigator) -> some View {
        navigationDestination(for: Screen.self) { DestinationContent(screen: $0, navigator: navigator) }
    }
}
```

## 9. Previews and preview apps

- **R1.** Give every feature module an `executableTarget` named `<Feature>PreviewApp`. It is one file.
- **R2.** A preview app imports its feature and the Domain modules that the feature needs. It injects `.mock` services and shows the root view of the feature.
- **R3.** A preview app has a scenario picker for the normal state, the empty state and the error state.
- **R4.** If you add a service that a feature uses, update the preview app of that feature in the same change.
- **R5.** Do not make preview apps for Domain or Common modules. Test those modules with unit tests.

```swift
import SwiftUI
import LandmarksDomain
import LandmarksFeature

@main
struct LandmarksPreviewApp: App {
    @State private var scenario: MockScenario = .standard

    var body: some Scene {
        WindowGroup {
            NavigationStack {
                LandmarkListView(onOpen: { _ in })
                    .toolbar {
                        Picker("Scenario", selection: $scenario) {
                            ForEach(MockScenario.allCases, id: \.self) { Text($0.rawValue) }
                        }
                    }
            }
            .id(scenario)
            .services(.mock(scenario: scenario))
        }
    }
}
```

## 10. Testing

### Unit tests

- **T1.** Use Swift Testing: `@Suite`, `@Test`, `#expect` and `#require`. Do not write new XCTest unit tests.
- **T2.** Test each layer alone: mapping, domain logic, stores, and services.
- **T3.** Start a service test from `.unimplemented`. Replace only the closures that the test uses. An unexpected call then stops the test.
- **T4.** Use a `MockBackend` with `latency: .zero`, a memory cache, and a fixed clock. Tests must give the same result every time.
- **T5.** Test sequences, not single calls. For example: create, then cancel, then check that the list is empty.
- **T6.** If a store skips writes when the value does not change, test that with `withObservationTracking`.
- **T7.** Put store and service tests in `<Domain>DomainTests`. Run them on every pull request.

```swift
import Testing
@testable import LandmarksDomain

@MainActor
@Suite struct LandmarkServiceTests {
    @Test func toggleFavoriteShowsInTheNextLoad() async throws {
        let backend = MockBackend(.standard, latency: .zero)
        let service = LandmarkService.mock(backend: backend, cache: .memory())
        let id = try #require(MockScenario.standard.landmarks.first?.id)

        try await service.load(.cacheElseFetch)
        try await service.toggleFavorite(id)

        let landmark = try #require(service.store.landmarks.value?.first { $0.id == id })
        #expect(landmark.isFavorite)
    }

    @Test func failedLoadKeepsDataOnScreen() async throws {
        let backend = MockBackend(.standard, latency: .zero)
        let service = LandmarkService.mock(backend: backend, cache: .memory())
        try await service.load(.networkOnly)

        await backend.failNext(with: .offline)
        await #expect(throws: AppError.self) { try await service.load(.networkOnly) }

        #expect(service.store.landmarks.value?.isEmpty == false)
        #expect(service.store.lastError == .offline)
    }
}
```

### 10A. UI tests with Grantiva and stateful mocks

Use this mode if `choices.uiTesting` is `grantiva` or `both`. The flows test the full app with `.mock` services. They need no server.

- **G1.** Make a scheme named `<App> (UI Testing)`. It adds `UI_TESTING` to the active compilation conditions.
- **G2.** If `UI_TESTING` is set, the app uses `Services.mock(scenario:)`. The scenario comes from the `mockScenario` launch argument.
- **G3.** Every state that a flow needs has a `MockScenario` case and seed data for `MockBackend`.
- **G4.** All `.mock` services share one `MockBackend` actor. A change on one screen then shows on the other screens.
- **G5.** Use a memory cache in mock mode. One run must not change the next run.
- **G6.** Put flows in `flows/`. Give every flow a first-line comment that names the user workflow.
- **G7.** Name screenshots in kebab-case, for example `landmark-detail`. Grantiva does not accept spaces.
- **G8.** Use labels to tap tabs. Use accessibility identifiers for elements in a screen.
- **G9.** A feature is complete when a flow walks its user workflow and passes, and its screenshot baselines are approved.
- **G10.** Use Grantiva to create and remove simulators. Do not use `xcrun simctl create`.

```swift
/// One in-memory backend for every `.mock` service.
public actor MockBackend {
    private var records: [Landmark]
    private var failure: AppError?
    private let latency: Duration

    public init(_ scenario: MockScenario, latency: Duration = .milliseconds(300)) {
        self.records = scenario.landmarks
        self.latency = latency
    }

    /// Waits for the simulated latency. Throws the next failure if a test set one.
    public func delay() async throws {
        try await Task.sleep(for: latency)
        if let failure { self.failure = nil; throw failure }
    }

    public func failNext(with error: AppError) { failure = error }
    public func landmarks() -> [Landmark] { records }

    public func toggleFavorite(_ id: Landmark.ID) throws -> Landmark {
        guard let index = records.firstIndex(where: { $0.id == id }) else { throw AppError.notFound }
        records[index].isFavorite.toggle()
        return records[index]
    }
}

public enum MockScenario: String, CaseIterable, Sendable {
    case standard, empty, offline

    public static let launchArgumentKey = "mockScenario"

    public static func fromLaunchArguments(_ defaults: UserDefaults = .standard) -> Self {
        defaults.string(forKey: launchArgumentKey).flatMap(Self.init(rawValue:)) ?? .standard
    }
}
```

```yaml
# Workflow: reserve a visit from the landmark detail screen.
appId: com.example.landmarks
---
- launchApp:
    clearState: true
    arguments:
      mockScenario: standard
- tapOn: "Golden Gate Bridge"
- tapOn:
    id: "reserveVisit"
- assertVisible: "Reservation Confirmed"
- takeScreenshot: "reservation-confirmed"
- tapOn: "Reservations"
- assertVisible: "Golden Gate Bridge"
- takeScreenshot: "reservations-list"
```

```yaml
# grantiva.yml
scheme: "Landmarks (UI Testing)"
simulator: iPhone 17 Pro
build_settings:
  - "SWIFT_ACTIVE_COMPILATION_CONDITIONS=DEBUG UI_TESTING"
```

### 10B. UI tests with Maestro and a real backend

Use this mode if `choices.uiTesting` is `maestro` or `both`. The flows test the app and the server together. If `choices.backend` is `none`, do not use this mode.

- **X1.** Make a scheme named `<App> (E2E)`. It adds `E2E` to the active compilation conditions.
- **X2.** If `E2E` is set, the app uses `Services.live` with the base URL from the `apiBaseURL` launch argument.
- **X3.** If the server is in this repo, start it locally with a script, for example `scripts/e2e-backend.sh`. The script starts a new database for each run.
- **X3a.** If the server is an existing server, run the flows against a test environment of that server. Never run them against production.
- **X4.** Create test data through the public API of the server. Do not write to the database directly from a flow.
- **X5.** Put these flows in `flows/e2e/`. Keep them separate from the mock flows.
- **X6.** Use the same accessibility identifiers as the mock flows (W7).
- **X7.** Do not use E2E flows for visual baselines. A real server changes data and timing.

```swift
#if E2E
let baseURL = UserDefaults.standard.url(forKey: "apiBaseURL") ?? URL(string: "http://localhost:8080")!
services = .live(baseURL: baseURL)
#endif
```

```yaml
# Workflow: sign in and see the landmarks from the server.
appId: com.example.landmarks
---
- launchApp:
    clearState: true
    arguments:
      apiBaseURL: "http://localhost:8080"
- tapOn:
    id: "signIn"
- assertVisible: "Landmarks"
- assertNotVisible:
    id: "landmarksLoading"
```

## 11. Backend

A backend is optional. If `choices.backend` is `none`, skip this section. If it is `existing`, read only section 11C.

The rules from B1 to B20, 11A and 11B are for a new Swift server in this repo. The server uses the same ideas as the app. Dependencies are closure structs. The `Shared` package is the contract (section 4, case A). Tests replace closures.

### Rules for every backend

- **B1.** Use a monorepo: `Shared/`, `Server/` and `Apps/`. Connect them with local `path:` dependencies.
- **B2.** Split the server into targets by job: `App` (routes, controllers, middleware, configuration), `Persistence`, and one target for each external API.
- **B3.** Make every server dependency a struct of `@Sendable` closures with `static func live(...)` and `static let unimplemented`.
- **B4.** Collect the dependencies in one `AppDependencies` struct. Build it one time at boot. Give it to each controller and each background service.
- **B5.** Never keep services in `Request` extensions, `Application` extensions, `app.storage`, or `.shared` instances.
- **B6.** Use `deps.clock.now()`. Never call `Date()` in server logic.
- **B7.** Put API routes under `/v1`.
- **B8.** A handler does five things: it authorizes, decodes, validates with the shared validator, calls `deps`, and returns a shared DTO. Put other logic in `Support/` types with static functions.
- **B9.** Return errors as RFC 9457 `application/problem+json`. Use a shared `ProblemType` that the app can switch on. For a 5xx error, never send the internal description.
- **B10.** Use PostgresNIO with SQL in closure repositories. Keep migrations as `.sql` resources. Run them at boot, under a Postgres advisory lock, before the server accepts requests.
- **B11.** Read configuration one time at boot into one `AppConfig`. Check every key and report all problems together. If a required secret is missing in production, stop the boot. Never use a development secret in production.
- **B12.** Use swift-log. Add a request ID to every log line. Write one line for each request with the method, path, status and duration. Never log headers, bodies, tokens or secrets.
- **B13.** `GET /health` returns 200 only when the database answers and the background work runs. Otherwise it returns 503.
- **B14.** Run long-lived work as swift-service-lifecycle `Service` values in a `ServiceGroup`. Set a graceful shutdown time that is shorter than the time the platform waits before it stops the process.
- **B15.** Sign session tokens with JWTKit through a `SessionSigner` closure struct. The token has the user ID and a session ID. The auth middleware checks that the session exists and is not revoked.
- **B16.** Encrypt stored secrets and tokens with AES-GCM.
- **B17.** Use Swift Testing. Write one test for each route. Start each test from `AppDependencies.unimplemented` and replace only the closures that the route uses.
- **B18.** Run persistence tests against a real Postgres database, never SQLite. Give each test process its own scratch database. If `DATABASE_URL` is not set, skip those tests.
- **B19.** Give `Shared` contract tests: encode and decode round trips, unknown enum values, and edge cases.
- **B20.** Build the container with a multi-stage Dockerfile: `swift:6.4-noble` with `--static-swift-stdlib`, then `ubuntu:noble` to run.

```swift
public struct DeviceRepository: Sendable {
    public var register: @Sendable (_ device: Device, _ now: Date) async throws -> Void
    public var forUser: @Sendable (_ userID: UUID) async throws -> [Device]
}

extension DeviceRepository {
    public static func live(db: PostgresClient) -> Self {
        Self(
            register: { device, now in
                try await db.query("INSERT INTO devices (user_id, token, created_at) VALUES (\(device.userID), \(device.token), \(now))")
            },
            forUser: { userID in
                try await db.query("SELECT user_id, token FROM devices WHERE user_id = \(userID)", as: Device.self)
            }
        )
    }

    public static let unimplemented = Self(
        register: { _, _ in fatalError("unimplemented: DeviceRepository.register") },
        forUser: { _ in fatalError("unimplemented: DeviceRepository.forUser") }
    )
}

struct AppDependencies: Sendable {
    var clock: ClockService
    var devices: DeviceRepository
    var sessions: SessionRepository
    var signer: SessionSigner
}
```

### 11A. Vapor

Use this section if `choices.backend` is `vapor`.

- **VA1.** Use Vapor 5 and async APIs only. Do not use `EventLoopFuture`.
- **VA2.** Make one controller struct for each resource. Use the `@Controller` and route macros. The controller gets `deps` in its initializer.
- **VA3.** Register all controllers in `routes(_:dependencies:)`.
- **VA4.** Put every `extension <DTO>: @retroactive Content {}` in one file, `Support/Content.swift`. `Shared` never imports Vapor.
- **VA5.** Use this middleware order: request ID, request logging, problem mapping.
- **VA6.** Map `DecodingError` before `AbortError` in the problem middleware. Vapor puts the decoder description in the reason.
- **VA7.** Test routes in memory with `withApp` and `app.testing`. Use a real port only for streaming tests.
- **VA8.** Pin pre-release packages with `exact:`.

```swift
// Support/Content.swift is the only file where shared DTOs and Vapor meet.
extension SiteDetail: @retroactive Content {}

@Controller
struct SitesController {
    let deps: AppDependencies
    var auth: BearerAuthMiddleware { BearerAuthMiddleware(deps: deps) }

    @PUT("v1", "sites", UUID.self, "config")
    @AuthMiddleware(AuthenticatedUser.self, using: \Self.auth)
    func updateConfig(req: Request, user: AuthenticatedUser, id: UUID) async throws -> SiteDetail {
        let site = try await Sites.owned(id, by: user.userID, deps: deps)
        let body = try await req.content.decode(SiteConfig.self)
        if case .failure(let error) = body.validate() { throw Problems.validation(error.issues) }
        try await deps.siteConfigs.save(site.id, body)
        return try await Sites.detail(site, deps: deps, now: deps.clock.now())
    }
}

func routes(_ app: Application, dependencies deps: AppDependencies) async throws {
    app.get("health") { _ async -> Response in await health(deps) }
    try await app.register(collection: SitesController(deps: deps))
}
```

```swift
@Suite("GET /health")
struct HealthTests {
    @Test("503 when the database does not answer")
    func unavailable() async throws {
        var deps = AppDependencies.unimplemented
        deps.clock.now = { Fixtures.now }
        deps.databaseReady = { false }

        try await withApp(configure: { try await configure($0, dependencies: deps) }) { app in
            try await app.testing { client in
                let response = try await client.get("health")
                #expect(response.status == .serviceUnavailable)
            }
        }
    }
}
```

### 11B. Hummingbird

Use this section if `choices.backend` is `hummingbird`. The rules for every backend still apply.

- **HB1.** Use Hummingbird 2. Make one `AppRequestContext` that conforms to `AuthRequestContext`. Its `identity` is the `AuthenticatedUser`.
- **HB2.** Make one controller struct for each resource with `func addRoutes(to group: RouterGroup<AppRequestContext>)`. The controller gets `deps` in its initializer.
- **HB3.** Build the router in one function, `buildRouter(_ deps: AppDependencies)`. Tests use the same function.
- **HB4.** Put every `extension <DTO>: @retroactive ResponseEncodable {}` in one file, `Support/Content.swift`.
- **HB5.** Add the `Application` to the `ServiceGroup` with the background services. It is a `Service`.
- **HB6.** Test routes in memory with `app.test(.router)`. Use `.live` only for streaming tests.

```swift
struct AppRequestContext: AuthRequestContext, RequestContext {
    var coreContext: CoreRequestContextStorage
    var identity: AuthenticatedUser?

    init(source: Source) {
        self.coreContext = .init(source: source)
        self.identity = nil
    }
}

struct SitesController {
    let deps: AppDependencies

    func addRoutes(to group: RouterGroup<AppRequestContext>) {
        group.get(":id", use: show)
    }

    @Sendable func show(_ request: Request, context: AppRequestContext) async throws -> SiteDetail {
        let user = try context.requireIdentity()
        let id = try context.parameters.require("id", as: UUID.self)
        let site = try await Sites.owned(id, by: user.userID, deps: deps)
        return try await Sites.detail(site, deps: deps, now: deps.clock.now())
    }
}

func buildRouter(_ deps: AppDependencies) -> Router<AppRequestContext> {
    let router = Router(context: AppRequestContext.self)
    router.add(middleware: LogRequestsMiddleware(.info))
    router.get("health") { _, _ in await health(deps) }
    SitesController(deps: deps).addRoutes(
        to: router.group("v1/sites").add(middleware: BearerAuthMiddleware(deps: deps)))
    return router
}
```

```swift
@Test func healthIsUnavailableWithoutDatabase() async throws {
    var deps = AppDependencies.unimplemented
    deps.databaseReady = { false }
    let app = Application(router: buildRouter(deps))

    try await app.test(.router) { client in
        try await client.execute(uri: "/health", method: .get) { response in
            #expect(response.status == .serviceUnavailable)
        }
    }
}
```

### 11C. Existing backend

Use this section if `choices.backend` is `existing`. The server is not in this repo, or it is not in Swift. Do not write server code.

- **EX1.** Put the API contract in the Api module: API models (D7) and typed endpoints. No other module knows the paths or the JSON shape.
- **EX2.** Decode every response defensively. Make fields optional, give enums an `unknown` case, and map with `compactMap(\.domainModel)` (D9, D10).
- **EX3.** Keep one base URL for each server environment in `AppConfig`, for example development, staging and production.
- **EX4.** If the server publishes a schema, for example OpenAPI, add contract tests that decode sample responses from that schema.
- **EX5.** Map server errors to `AppError` in the Api module. Views never see a server error type.
- **EX6.** If the server changes, change the Api module and the mapping. Domain, stores and views do not change.

## 12. Release

- **L1.** Use the `asc` CLI for App Store Connect work: build numbers, TestFlight groups, metadata and submission.
- **L2.** Get the next build number from App Store Connect with `asc`. Never type a build number by hand.
- **L3.** Put the archive steps in `scripts/archive-release.sh`. The script reads the build number first and then archives.
- **L4.** Keep App Store metadata in the repo and sync it with `asc`.

```bash
# Read every build and upload of the app. The next build number is the highest number plus one.
asc builds list --app "$APP_ID" --processing-state all --paginate --output json
asc builds uploads list --app "$APP_ID" --paginate --output json
```

## 13. Examples of other tools

These tools are examples. They are not rules. Use them if the project has no other tool for the job.

- **Project file:** XcodeGen with `project.yml`. The generated `.xcodeproj` is not in git.
- **Feature flags:** a `FeatureFlags` struct with default values and a `FlagsService` closure struct. The live service can read from Grantiva, LaunchDarkly or a server.
- **Analytics and crash reports:** a `Logger` or `Analytics` closure struct in Common. The `.live` value wraps Firebase, Segment or another SDK in a `<Name>Live` target (M7).
- **Logging on the client:** a file-private `os.Logger(subsystem:category:)` for each type. Do not use `print`.
- **Strings:** a typed `L10n` namespace in a `Strings` target, and a script that fails the build if a view contains a literal.
- **Persistence on the device:** the tiered `CacheService` (memory and disk). Use SwiftData or Core Data only behind a closure service.
- **Continuous integration:** GitHub Actions or Xcode Cloud.

## 14. Design system

- **Y1.** Put shared visual components in `DesignSystem`: button styles, cards, loading, error and empty views, badges, and theme tokens.
- **Y2.** `DesignSystem` never imports a Domain module and has no business logic.
- **Y3.** If one feature uses a component, keep it in that feature. If two or more features use it, move it to `DesignSystem`.
- **Y4.** Use theme tokens for color and spacing. Do not use `Color.white`, `Color.black`, or literal spacing in feature views.
- **Y5.** Give `DesignSystem` a preview catalog with every component.
- **Y6.** Keep `DesignSystem`, `Toolkit` and Domain modules free of UIKit and AppKit.

## 15. Do and do not

### Do

- Make every dependency a struct of `@Sendable` closures.
- Let the service own the store. Let views read the store.
- Use `.unimplemented` as the default for every environment key and as the start of every test.
- Switch on `LoadingState` for primary content.
- Load with a `CachePolicy`.
- Use the `Screen` enum and `DestinationContent` for every push.
- Give every feature a preview app and `#Preview` blocks for loaded, empty and error states.
- Give every interactive element an accessibility identifier.
- Write Swift Testing tests for every store, service and mapping.

### Do not

- Do not make a view model, an `ObservableObject`, or a class that only passes data from a service to a view.
- Do not make a protocol only so that you can mock a type.
- Do not use TCA, coordinators, or a dependency injection framework.
- Do not use `.shared`, singletons, or global mutable state.
- Do not import an Api module, a third-party SDK, or another feature in a feature module.
- Do not call `Date()` in logic or in views.
- Do not use `try!`, or force-unwrap data that comes from the network.
- Do not use GCD or completion handlers.
- Do not show a spinner over data that is already on screen.

## 16. Agent guide

### Add a feature

1. Add `<Name>Api` (case B only), `<Name>Domain`, `<Name>Feature` and `<Name>PreviewApp` targets.
2. Add domain models, or use the shared DTOs (case A).
3. Add the service and the store with all four static values (S12).
4. Add the environment key and do the steps in V5.
5. Add the screens to `Screen` and `DestinationContent`.
6. Add views with `#Preview` blocks and accessibility identifiers.
7. Add Swift Testing tests for the mapping, the store and the service.
8. Add a UI flow for the user workflow (10A or 10B).

### Add a route (backend)

1. Add or change the DTO in `Shared`. Add a contract test.
2. Add the repository closure in `Persistence` and the SQL migration.
3. Add the handler to the controller. Follow B8.
4. Add a route test that starts from `AppDependencies.unimplemented`.
5. Add or change the app service that calls the route.

### Check before you finish

- [ ] The project builds with strict concurrency set to complete. There are no new warnings.
- [ ] `swift test` passes in each package that you changed.
- [ ] Each changed feature has an updated preview app.
- [ ] The UI flows for the changed workflows pass.
- [ ] No feature module imports an Api module, an SDK, or another feature.
- [ ] No new `Date()`, `.shared`, view model, or protocol for a dependency.

## 17. Known gaps

- This file does not cover watchOS, visionOS, or macOS specifics.
- This file does not specify a design language. A project can add a DESIGN.md for that.
- Section 11B is a mapping of the Vapor rules to Hummingbird. No production app in this style uses Hummingbird yet.
