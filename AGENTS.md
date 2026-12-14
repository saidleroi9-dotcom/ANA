# Codex Agent Instructions — RSH Gold AI

## Project scope
This repository is for the XAUUSD Expert Advisor project targeting XM MetaTrader 5. Work only on the task explicitly requested by the user. The current initial task is to design and, once the approved EA source is present, implement and test the entry/exit engine.

## Non-negotiable constraints
1. Do not invent, replace, optimize, or alter the existing strategy's entry signals, indicators, parameters, or timeframe.
2. Do not delete, rename, or silently change existing EA functions, inputs, protections, or dashboard elements.
3. Do not add grid, martingale, averaging, hedging, or reinforcement logic unless the user explicitly requests it.
4. Keep opposite-signal exit configurable with an input such as `CloseOnOppositeSignal`; never hard-code it as mandatory.
5. Keep all optional exit features individually configurable (partial close, break-even, trailing stop, TP/SL) and preserve current behavior unless the user approves a change.
6. Never enable live trading by default. Use demo / Strategy Tester / DRY_RUN first.
7. Never commit credentials, API keys, passwords, account numbers, or broker secrets. Use local environment variables or ignored local config.
8. Do not claim code compiles or passes tests unless the relevant compiler/test output is available.

## Required engineering workflow
1. Inspect the complete repository and identify the authoritative EA source before editing.
2. If the original MQ5 is absent, do not fabricate a replacement EA. Report exactly which source files are missing and request the approved MQ5, SET files, and relevant Strategy Tester report.
3. Before editing, document the current entry and exit behavior and create a baseline.
4. Make changes on a feature branch; keep diffs small and explain every changed file.
5. For order execution, distinguish order submission from confirmed fill. Handle rejected, canceled, partial-fill, and in-flight states without duplicate entries or duplicate closes.
6. Validate symbol, volume step/min/max, tick size/value, stops level, freeze level, spread, and trade permissions using broker symbol properties. Never assume XAUUSD contract specifications.
7. For partial closes, ensure the requested close volume respects volume step/minimum and never exceeds the live position volume. Handle netting account semantics correctly.
8. Make opposite-signal behavior explicit: if enabled, close the current position and wait for confirmed closure before considering a reverse entry; do not automatically reverse unless explicitly requested.
9. Add diagnostics explaining every rejected or skipped entry/exit.
10. Run available static checks and tests. For MQ5, request or use MetaEditor/MT5 Strategy Tester output; do not claim a successful compile without it.
11. Summarize changes, risks, test evidence, and remaining work. Do not merge to main or deploy live without explicit user approval.

## Current repository status
The project README and docs state that the authoritative RSH Gold EA source has not yet been added. Start with repository inspection and documentation only until the user supplies or identifies the approved MQ5 source.
