---
generated_by: calltree
---
# Petal · web/src/StepGraph.jsx

## stepDuration
Petal · `web/src/StepGraph.jsx:24` · javascript
- Called by: `RunDrawer` (web/src/App.jsx:113), `StepGraph` (web/src/StepGraph.jsx:72)
- Calls: `fmtSeconds`

## fmtSeconds
Petal · `web/src/StepGraph.jsx:31` · javascript
- Called by: `fmtDuration` (web/src/App.jsx:46), `stepDuration` (web/src/StepGraph.jsx:24)

## layout
Petal · `web/src/StepGraph.jsx:37` · javascript
- Called by: `StepGraph` (web/src/StepGraph.jsx:72)
- Calls: `depthOf`

## depthOf
Petal · `web/src/StepGraph.jsx:41` · javascript
- Called by: `depthOf` (web/src/StepGraph.jsx:41), `layout` (web/src/StepGraph.jsx:37)
- Calls: `depthOf`

## truncate
Petal · `web/src/StepGraph.jsx:69` · javascript
- Called by: `StepGraph` (web/src/StepGraph.jsx:72)

## color
Petal · `web/src/StepGraph.jsx:70` · javascript
- Called by: `StepGraph` (web/src/StepGraph.jsx:72)

## StepGraph
Petal · `web/src/StepGraph.jsx:72` · javascript
- Called by: `RunDrawer` (web/src/App.jsx:113)
- Calls: `color`, `layout`, `stepDuration`, `truncate`
- Libraries: react
