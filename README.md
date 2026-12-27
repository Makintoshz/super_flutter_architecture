# Super Flutter Architecture

A skill for Claude Code and Codex that makes the agent build Flutter apps with one consistent structure: Clean Architecture, SOLID and Clean Code, with Bloc for large projects and Provider for medium ones.

العربية: [README.ar.md](README.ar.md)

<p align="center">
<img src="images/cover.en.png" alt="Folder structure the skill uses: lib/src with core, features, localization and routing, each feature split into data, domain and presentation, and a test folder that mirrors lib" width="100%">
</p>

What it covers, all in one file, [SKILL.md](SKILL.md):

- **Structure:** the full `lib/` and `test/` layout, the layer rules, and when to pick Bloc or Provider
- **Core code:** design system, dependency injection with get_it, Dio client, and errors that reach the UI as `Result` and `Failure`
- **A complete example feature:** domain, data and presentation, in both a Bloc and a Provider version
- **Routing and localization:** GoRouter, and Arabic and English ARB files with gen-l10n
- **Testing and review:** test templates by priority, common mistakes, and checklists

> [!WARNING]
> **Disclaimer.** Super Flutter Architecture is provided **"as is", without any warranty** of any kind. The authors and contributors are **not liable** for any damage, loss of data, or any other harm or loss arising from using or being unable to use this software. You use it at your own risk.

## Usage

Clone it into the skills folder of the tool you use.

Claude Code:

```bash
git clone https://github.com/Makintoshz/super_flutter_architecture.git ~/.claude/skills/super-flutter-architecture-en
```

Codex:

```bash
git clone https://github.com/Makintoshz/super_flutter_architecture.git ~/.agents/skills/super-flutter-architecture-en
```

Then open your Flutter project and write your request after the command:

```text
/super-flutter-architecture-en
Add an orders feature with Bloc, and write its tests
```

In Codex, write `$super-flutter-architecture-en` instead of `/super-flutter-architecture-en`.

To update, run `git pull` inside the skill's folder.

## License

Copyright (c) 2026 Makintoshz. Licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). The software is provided as is, without warranty; see the disclaimer above.

## Support me

If this project helped you, you can support it here:

- **Bitcoin (BTC):** `bc1qzygngwzmvtm8ec3lufxn38p5le37yncst0ptme`
- **Ethereum (ETH):** `0xf657Bc52bb3eFC44276f521aa947229c92A22651`
- **USDT (TRON / TRC20):** `TSnDYLQnwF9uBwj1p9N1chL8EYbwgWjRhS`
- **PayPal:** https://www.paypal.com/ncp/payment/TMERR4EV3MGXG
- **Ko-fi:** https://ko-fi.com/makintoshz
