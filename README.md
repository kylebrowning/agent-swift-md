# agent-swift-md

My rules for building Swift and SwiftUI apps, in one file that an AI coding agent can read and follow.

Point your agent at [SWIFT.md](SWIFT.md). It then builds apps the way I build them: the same architecture, the same boundaries, and the same code.

The idea comes from [awesome-design-md](https://github.com/voltagent/awesome-design-md). A DESIGN.md file tells an agent how an app must look. SWIFT.md tells an agent how an app must be built.

## Use it

**Point your agent at the URL.** Add this line to your project's `AGENTS.md` or `CLAUDE.md`:

```markdown
Read https://raw.githubusercontent.com/kylebrowning/agent-swift-md/main/SWIFT.md before you write Swift code, and follow it.
```

**Or copy the file into your project.** Use this option if you want to pin a version or change a rule:

```bash
curl -O https://raw.githubusercontent.com/kylebrowning/agent-swift-md/main/SWIFT.md
```

Then add this line to `AGENTS.md` or `CLAUDE.md`: `Follow SWIFT.md for all Swift code.`

The first time the agent reads the file, it asks you two questions and records the answers:

1. Does the app talk to a server? If it does, is it a new Vapor server, a new Hummingbird server, or an existing server in any language?
2. Which UI test mode do you want: Grantiva with stateful mocks, Maestro against a real backend, or both?

## Files

| File | Reader | Content |
| --- | --- | --- |
| [SWIFT.md](SWIFT.md) | AI coding agents | Hard rules with IDs, code examples, and a checklist |
| [HUMAN.md](HUMAN.md) | People | The reason for each rule, with links to the blog posts |

## The rules in short

- Services are structs of `@Sendable` closures. There are no protocols for dependencies.
- A service owns an `@Observable` store. Views read the store. There are no view models.
- Every service has `.live`, `.mock`, `.preview` and `.unimplemented` values.
- SPM modules enforce the layers: Common, Api, Domain, Feature, App.
- One `Screen` enum defines navigation.
- Every feature has a preview app.
- Unit tests use Swift Testing. UI tests use Grantiva with stateful mocks, Maestro with a real backend, or both.
- A backend is optional. A new Swift server uses Vapor or Hummingbird with the same dependency pattern. An existing server in any language stays behind the Api module.
- Releases use the `asc` CLI.
- The minimum platform is iOS 27 with Swift 6.

## Source

The rules come from my posts on [kylebrowning.com](https://kylebrowning.com/posts) and from the production apps that use them. If a post and the current code do not agree, SWIFT.md follows the code. [The announcement post](https://kylebrowning.com/posts/agent-swift-md) explains the idea.

## Contributing

If you think SWIFT.md should add or change something, open a pull request and I will review it. Read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
