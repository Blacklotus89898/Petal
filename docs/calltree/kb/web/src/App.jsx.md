---
generated_by: calltree
---
# Petal · web/src/App.jsx

## fmtTime
Petal · `web/src/App.jsx:28` · javascript
- Called by: `RunDrawer` (web/src/App.jsx:113), `TimeCell` (web/src/App.jsx:30)

## TimeCell
Petal · `web/src/App.jsx:30` · javascript
- Called by: `App` (web/src/App.jsx:283)
- Calls: `fmtTime`
- Libraries: @mantine/core

## durationMs
Petal · `web/src/App.jsx:40` · javascript
- Called by: `(module)` (web/src/App.jsx:1), `fmtDuration` (web/src/App.jsx:46)

## fmtDuration
Petal · `web/src/App.jsx:46` · javascript
- Called by: `App` (web/src/App.jsx:283), `PipelineHealth` (web/src/App.jsx:234), `RunDrawer` (web/src/App.jsx:113)
- Calls: `durationMs`, `fmtSeconds` (web/src/StepGraph.jsx:31)

## sortRuns
Petal · `web/src/App.jsx:64` · javascript
- Called by: `App` (web/src/App.jsx:283)

## SortTh
Petal · `web/src/App.jsx:76` · javascript
- Called by: `App` (web/src/App.jsx:283)
- Libraries: @mantine/core

## eventLabel
Petal · `web/src/App.jsx:88` · javascript
- Called by: `RunDrawer` (web/src/App.jsx:113)

## RunDrawer
Petal · `web/src/App.jsx:113` · javascript
- Called by: `App` (web/src/App.jsx:283)
- Calls: `StepGraph` (web/src/StepGraph.jsx:72), `eventLabel`, `fmtDuration`, `fmtTime`, `stepDuration` (web/src/StepGraph.jsx:24)
- Libraries: @mantine/core, react

## jumpTo
Petal · `web/src/App.jsx:163` · javascript

## PipelineHealth
Petal · `web/src/App.jsx:234` · javascript
- Called by: `App` (web/src/App.jsx:283)
- Calls: `fmtDuration`
- Libraries: @mantine/core, react

## App
Petal · `web/src/App.jsx:283` · javascript
- Called by: `(module)` (web/src/main.jsx:1)
- Calls: `PipelineHealth`, `RunDrawer`, `SortTh`, `TimeCell`, `fmtDuration`, `openRun`, `sortRuns`
- Libraries: @mantine/core, @mantine/hooks, react

## openRun
Petal · `web/src/App.jsx:318` · javascript
- Called by: `App` (web/src/App.jsx:283)
