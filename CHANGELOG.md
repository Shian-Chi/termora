# Changelog

All notable changes to this fork are documented here.  
This project follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) conventions.

> For upstream release notes, see [TermoraDev/termora releases](https://github.com/TermoraDev/termora/releases).

---

## [Unreleased] — based on upstream `2.0.0-beta.16`

### Fixed

#### Multiple simultaneous connections to the same host

- **SFTP:** Opening a second SFTP connection to a host that already had one active would silently redirect to the existing panel instead of creating a new independent session. The deduplication block in `TransferAnAction.kt` has been removed; each invocation now always creates a fresh `TransportSelectionPanel` and establishes a new connection.

  *Affected file:* `src/main/kotlin/app/termora/transfer/TransferAnAction.kt`

- **SSH:** Multiple SSH terminal tabs to the same host were already independent in the upstream code (no deduplication existed). No change required.

### Build

- **`plugins/common.gradle.kts`:** Plugin subprojects now compile against JDK 25 to match the root project's toolchain.
  - Added `TARGET_JVM_VERSION_ATTRIBUTE = 25` on all resolvable configurations (`compileClasspath`, `testCompileClasspath`, `testRuntimeClasspath`) so that `compileOnly(project(":"))` resolves correctly.
  - Added `JavaPluginExtension.toolchain { languageVersion = 25 }` so plugins can compile Java 21+ APIs such as `Thread.ofVirtual()`.

- **macOS / Orbstack:** Integration tests (Testcontainers) require `DOCKER_HOST=unix://$HOME/.orbstack/run/docker.sock` when running under Orbstack instead of Docker Desktop.
