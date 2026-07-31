# A3SQL — Arma 3 Database Engine

An embeddable SQL database engine for Arma 3 mods. Like **SQLite for Arma**.

## Quick Start

```sqf
["CREATE TABLE players (uid STRING PRIMARY KEY, name STRING, score INT)"] call a3sql_fnc_execute;
["INSERT INTO players VALUES ('76561198000000001', 'Scarface', 1500)"] call a3sql_fnc_execute;
_result = ["SELECT name, score FROM players WHERE score > 1000 ORDER BY score DESC"] call a3sql_fnc_execute;
```

## Wiki Pages

- **[Getting Started](Getting-Started)** — Full worked example
- **[SQL Dialect](SQL-Dialect)** — Supported SQL syntax
- **[SQL Compatibility Report](SQL-Compatibility-Report)** — Test your mod's SQL against the real engine
- **[Production Readiness](Production-Readiness)** — Deployment status, gaps, and the 30-minute production checklist
- **[CBA Settings](CBA-Settings)** — Addon Configuration options
- **[Security](Security)** — Parameterized queries, TCP authentication
- **[TCP Connector](TCP-Connector)** — External query access
- **[Standalone Server](Standalone-Server)** — Run without Arma, remote mode
- **[Plugins](Plugins)** — Extend A3SQL with Rust, C, or SQF plugins
- **[Development Setup](Development-Setup)** — Full dev environment guide
- **[Building](Building)** — Compiling the extension and addon
- **[Patch Framework](patch-framework)** — Dynamic live-patching system (weapon values, textures, materials, config overrides, rule groups)
- **[Module Guide](module-guide)** — Integrating mods with a3sql (analytics, loadouts, persistence, progression, multi-server sync)

## Status

| Component | Status |
|---|---|
| **Tests** | [![Tests](https://github.com/lErrorl404l/a3sql/actions/workflows/test.yml/badge.svg)](https://github.com/lErrorl404l/a3sql/actions/workflows/test.yml) |
| **Lint** | [![Lint](https://github.com/lErrorl404l/a3sql/actions/workflows/lint.yml/badge.svg)](https://github.com/lErrorl404l/a3sql/actions/workflows/lint.yml) |
| **Build** | [![Build](https://github.com/lErrorl404l/a3sql/actions/workflows/build.yml/badge.svg)](https://github.com/lErrorl404l/a3sql/actions/workflows/build.yml) |
| **CI** | [![CI](https://github.com/lErrorl404l/a3sql/actions/workflows/ci.yml/badge.svg)](https://github.com/lErrorl404l/a3sql/actions/workflows/ci.yml) |
| **Coverage** | SQL, JOINs, CTE, window functions, triggers, FK cascade, UPSERT, SQF_EVAL(), 55+ native SQF commands |
| **SQF Eval** | `SQF_EVAL()` SQL function evaluates in-line SQF expressions — math, string ops, type checks, full wiki command dispatch, returns NULL for game-engine commands |
| **Security** | Parameterized queries, TCP LOGIN |
| **Plugins** | Rust trait, C ABI dynamic, SQF registration |
