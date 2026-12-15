# Entry & Exit Engine Specification — XAUUSD / MT5

## Decision
Approved architecture: use NautilusTrader as an engineering reference only. The production execution engine remains native MQL5 inside the existing XM MT5 Expert Advisor. Do not migrate order execution to NautilusTrader and do not assume a direct XM/MT5 adapter exists.

## Scope
Implement and validate the order-entry and position-exit lifecycle only. Preserve the existing Digital Scalper Pro V4 signal-generation strategy exactly.

### Explicitly out of scope
- Changing entry indicators, formulas, thresholds, timeframes, candle rules, or signal direction.
- Adding grid, averaging, martingale, hedging, or reinforcement logic.
- Replacing the EA architecture or moving live execution outside MT5.
- Enabling live trading by default.

## Architecture
1. Existing signal module: emits the original BUY, SELL, or no-signal decision without modification.
2. Entry controller: validates signal freshness and duplicate prevention, then creates the order request.
3. MT5 execution adapter: submits requests using native MQL5 trade APIs and checks server retcodes.
4. Position/order state tracker: reconciles current orders and positions from MT5; never treats a submitted request as a confirmed fill.
5. Exit controller: manages SL, TP, optional partial close, optional break-even, optional trailing stop, and optional opposite-signal exit.
6. Diagnostics: logs each decision, request, retcode, fill/partial fill, modification, close, and rejection reason.

## Entry lifecycle
Signal -> validate symbol and trading permissions -> validate signal freshness and one-entry-per-signal guard -> validate volume against broker min/max/step -> validate price/stops against tick size, stops level and freeze level -> submit request -> inspect server retcode -> reconcile actual position/deal -> attach or verify protective SL/TP -> mark entry complete only after confirmed execution.

Handle rejected, canceled, timed-out, partial-fill, and still-in-flight requests. A retry must be idempotent and must not create duplicate exposure.

## Exit lifecycle
- Protective SL and TP are managed on the broker side whenever supported and valid.
- Partial close must use actual live position volume and respect SYMBOL_VOLUME_MIN and SYMBOL_VOLUME_STEP. Never close more than the remaining volume.
- Break-even and trailing stop are independent optional features. Validate every SL modification against tick size, stops level, freeze level, and current bid/ask.
- Opposite-signal exit is optional via `CloseOnOppositeSignal`. If enabled, request closure of the current position and wait for confirmed closure before any new opposite entry. Do not automatically reverse in the same tick. If disabled, ignore the opposite signal for exit purposes.
- Reconcile close requests against actual remaining position volume; do not send repeated close requests while one is in flight.
- Handle netting semantics explicitly. Do not assume hedging behavior.

## Proposed user inputs
Names are proposed and must be reconciled with existing EA inputs before implementation. Preserve existing names and defaults wherever equivalent settings already exist.

```cpp
input bool EnableAutoEntry         = true;
input bool WaitForClosedCandle     = true;   // only if this matches the existing strategy's signal timing
input bool PreventDuplicateSignals = true;

input bool EnableTakeProfit        = true;
input bool EnableStopLoss          = true;
input bool EnablePartialClose      = false;
input bool EnableBreakEven         = false;
input bool EnableTrailingStop      = false;
input bool CloseOnOppositeSignal   = false;
```

Do not introduce a new candle-close filter if the original strategy evaluates signals intrabar; first inspect and preserve the original behavior. Defaults for new optional exit features must be chosen only after reviewing the existing EA and obtaining user approval.

## NautilusTrader concepts to adapt
- Explicit order lifecycle and event-driven state tracking.
- Separate strategy signal generation from execution mechanics.
- Bracket-order concept for associating entry with protective exits, implemented using MT5-native orders/SL/TP only where broker semantics support it.
- Reconciliation between requested order state and actual venue state.

These are design references, not a dependency. Do not port NautilusTrader code into MQL5 or imply that its APIs are available in MT5.

## Diagnostics requirements
Every skipped or rejected action must record a concise reason, including at minimum: no signal, duplicate signal, existing position, trading disabled, invalid volume, invalid stops, spread/price constraint, request rejected, request pending, partial fill, already closing, and position closed.

## Validation plan
1. Establish baseline behavior from the approved original MQ5 and existing SET files.
2. Compile in MetaEditor and record exact compiler output.
3. Test BUY and SELL entry, duplicate signal, rejected request, partial fill where reproducible, SL/TP placement, TP exit, SL exit, optional partial close, break-even, trailing stop, opposite-signal ON/OFF, restart/reconciliation, and netting-account behavior.
4. Run Strategy Tester and then XM demo forward testing.
5. Compare baseline and modified strategy signals to prove the signal-generation logic is unchanged.
6. No live trading until the user explicitly approves after reviewing test evidence.

## Source prerequisite
The repository status currently says the authoritative RSH Gold EA MQ5 source has not yet been added. Do not fabricate a replacement EA or implement against assumptions. First obtain the exact approved MQ5 source, associated include files, SET file(s), and latest Strategy Tester report. Then inspect and document current behavior before editing.

## Acceptance criteria
- Existing signal conditions and generated signals remain unchanged.
- Every submitted request is reconciled with actual MT5 order/deal/position state.
- No duplicate entries or duplicate close requests under repeated ticks/restarts.
- All optional exit functions can be enabled/disabled independently.
- Opposite-signal exit is optional and never causes an implicit reverse entry.
- No compiler/test success is claimed without actual output.
- All changes remain on a feature branch until the user approves merging.
