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
- **[CBA Settings](CBA-Settings)** — Addon Configuration options
- **[Security](Security)** — Parameterized queries, TCP authentication
- **[TCP Connector](TCP-Connector)** — External query access
- **[Standalone Server](Standalone-Server)** — Run without Arma, remote mode
- **[Plugins](Plugins)** — Extend A3SQL with Rust, C, or SQF plugins
- **[Development Setup](Development-Setup)** — Full dev environment guide
- **[Building](Building)** — Compiling the extension and addon

## Status

| Component | Status |
|---|---|
| **SQL engine** | [![CI](https://github.com/lErrorl404l/a3sql/actions/workflows/ci.yml/badge.svg)](https://github.com/lErrorl404l/a3sql/actions/workflows/ci.yml) |
| **Tests** | 165 passing — [view workflow](https://github.com/lErrorl404l/a3sql/actions/workflows/ci.yml) |
| **Linting** | Clippy clean, SQF validated |
| **Build** | Linux x86_64, Linux i686, Windows x86_64 |
| **Addon** | HEMTT check clean |
| **Signing** | DSSignFile via Wine/Proton on Linux |
| **Security** | Parameterized queries, TCP LOGIN |
| **Plugins** | Rust trait, C ABI dynamic, SQF registration |
| **Coverage** | SQL, JOINs, CTE, window functions, triggers, FK cascade, UPSERT |
