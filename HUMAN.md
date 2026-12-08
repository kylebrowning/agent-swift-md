# HUMAN.md

[SWIFT.md](SWIFT.md) is for AI coding agents. It gives rules and code, and it gives few reasons. This file is for people. It explains why each rule exists. Each section links to the blog post with the full example.

Every reason has the same goal. A small team or one person must be able to change the app fast and with confidence. Four things make that possible: clear boundaries, simple SwiftUI, simple tests, and simple UI tests.

## The services and stores replace view models

The usual pattern has a protocol, a live class, and a mock class for each dependency. Then each view gets a view model that sends data from the service to the view. Most of that code exists only so that tests can replace one part.

A struct of closures does the same job with less code. A mock is not a new type. It is the same struct with different closures. A preview, a test, and the real app use the same type with different values.

The service owns an `@Observable` store. The store holds the state, so the store is the view model. Views read the store directly, and SwiftUI renders again when the store changes. A view model that only passes data to the view is code that you do not need.

The default value of every environment key is `.unimplemented`. If you forget to inject a service, the app stops at once and names the closure. A `nil` default hides that problem until a user finds it.

Read more:

- [Dependency Injection in SwiftUI Without the Ceremony](https://kylebrowning.com/posts/dependency-injection-in-swiftui)
- [Wrapping Third-Party Dependencies in Swift](https://kylebrowning.com/posts/wrapping-third-party-dependencies)

## Closures throw, and the store records the error

A service closure is `async throws`. It also writes the error to the store before it throws. The store then shows the error to the user, and the caller can still react to the failure. A view can use `try?`, because the error is already on screen.

A store never replaces data on screen with a spinner or an error. When a refresh fails, the old data stays and the store records the error beside it. Users see a working screen with a small error message. They do not see a blank error page.

## Caching is part of every load

Every load takes a `CachePolicy`. When the user goes back to a screen, the screen shows its data at once and does not fetch again. Pull to refresh asks for new data from the network. Offline support comes from the same code.

Read more: [Tiered Caching in Swift](https://kylebrowning.com/posts/tiered-caching-in-swift)

## Models have boundaries

If the API is not yours, it can change at any time. An API model matches the server exactly, with optional fields and an `unknown` case for each enum. The domain model holds only valid data with real types. A mapping between them removes bad records. Then views never get bad data, and a server change touches one file.

If you own a Swift backend, a shared package holds the contract. The server and the app compile against the same types. If one side changes a type, the other side does not compile until you fix it. A second model layer then adds code but gives no extra safety.

Read more:

- [Domain Models vs API Models in Swift](https://kylebrowning.com/posts/domain-models-vs-api-models)
- [What Is an API Model](https://kylebrowning.com/posts/what-is-an-api-model)
- [Shared Swift Packages](https://kylebrowning.com/posts/shared-swift-packages)

## Modules make the compiler enforce the architecture

A code review comment can be ignored. A compiler error cannot. When each layer is an SPM target, a feature cannot import the network layer because it does not declare that dependency. The build fails before the change gets to review.

Modules also make builds faster. A change in one feature recompiles that feature and nothing below it.

Features never import other features. The app layer connects them with closures. A screen can then open from a tab, a deep link, or a notification with no change to its code.

Read more:

- [Modularizing Swift Apps with SPM](https://kylebrowning.com/posts/modularizing-swift-apps-with-spm)
- [Wiring It All Together](https://kylebrowning.com/posts/wiring-it-all-together)
- [Multi-Package Architecture](https://kylebrowning.com/posts/multi-package-architecture)
- [Building a Design System Module](https://kylebrowning.com/posts/building-a-design-system-module)

## Navigation is data

One `Screen` enum names every screen in the app. If a screen needs data, its enum case requires that data, and the compiler checks every push. Because the path is an array of `Codable` values, deep links and state restoration are simple. A deep link sets the path. State restoration saves the path and loads it again.

TCA and coordinators also solve navigation, but they add a framework or a layer of objects. The enum, one view that maps cases to views, and SwiftUI's own `NavigationStack` do the same job.

Read more: [SwiftUI Navigation the Easy Way](https://kylebrowning.com/posts/swiftui-navigation-the-easy-way)

## Each feature runs alone

A preview app is a small executable target for one feature. It builds only that feature and the modules below it, so it starts in seconds. A designer can run it with no server and no account. A scenario picker shows the normal, empty, and error states with no code change.

Read more: [Preview Apps for Fast Iteration](https://kylebrowning.com/posts/preview-apps-for-fast-iteration)

## Tests replace closures

To test a service, start from `.unimplemented` and replace only the closures that the test uses. If the code calls something that the test did not expect, the test stops. Stateful mocks let a test run a real sequence: create, then cancel, then check the list.

Swift Testing is the only unit test framework. Its macros give clear failure messages, and its tests run in parallel by default.

Read more:

- [Testing the Landmarks App](https://kylebrowning.com/posts/testing-landmarks-app)
- [Vapor Integration Testing](https://kylebrowning.com/posts/vapor-integration-testing)

## There are two ways to run UI tests

**Grantiva with stateful mocks.** The app runs with `.mock` services that share one in-memory backend. A tap changes real state, and SwiftUI renders the change. There is no server, so the result is the same every time. A pixel change in a screenshot means that the code changed. This mode catches visual regressions.

**Maestro with a real backend.** The app runs with `.live` services against a local server. This mode proves that the app and the server work together. Timing and data can change, so it does not make visual baselines.

A project can use one mode or both. The accessibility identifiers are the same in both modes.

Read more:

- [Visual Regression Testing with Grantiva and Stateful Mocks](https://kylebrowning.com/posts/maestro-ui-testing)
- [swift-assist: An AI-Powered iOS Testing Skill](https://kylebrowning.com/posts/swift-assist-claude-code-skill)

## The server uses the same ideas

The server uses closure structs for dependencies, one `AppDependencies` value built at boot, and tests that replace closures. A route test needs no database. A persistence test uses a real Postgres database, because SQLite does not behave like Postgres.

Vapor and Hummingbird use the same rules. Only the routing and the test client are different.

A backend is not required. If the app uses an existing server, in Swift or any other language, the Api module keeps that server's paths and JSON shape away from the rest of the app. If the app has no server, the `.live` services wrap local storage or system frameworks, and everything else stays the same.

Read more:

- [A Vapor Backend for Landmarks](https://kylebrowning.com/posts/vapor-backend-for-landmarks)
- [Vapor and SwiftUI Authentication](https://kylebrowning.com/posts/vapor-swiftui-authentication)
- [Logging and Health Checks in Vapor](https://kylebrowning.com/posts/vapor-logging-health-checks)

## Releases come from the command line

The `asc` CLI reads and writes App Store Connect. A script gets the next build number from App Store Connect, so two builds never use the same number. The same commands run on a laptop and in CI.

Read more: [Uploading to TestFlight from the Command Line](https://kylebrowning.com/posts/uploading-to-testflight-from-the-command-line)
