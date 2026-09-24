# Architecture

React renders the public map and commissioner workspaces. MapLibre provides the map surface; JSTS handles geometry operations. Geometry editing runs in a Web Worker so the interface can keep processing input. A valid edit updates proposed geometry and its impact summary before submission.

Express owns authenticated APIs. Supabase stores accounts, submissions, collaboration state and release metadata. Authorization is evaluated at the resource/jurisdiction boundary rather than inferred from a frontend tab. Realtime notifications help independent sessions converge; HTTP/API results remain authoritative.

The map data pipeline converts and indexes geographic source packages into versioned releases. Rendering geometry and editing geometry serve different needs. Original/proposed comparisons, exports and archived history retain the context needed to inspect a decision later.

## Workflow

Locate → inspect → comment/object/propose → shared review → decision → archive request → agreement → merge → compare or revert a historical version.

The production bundler must see a literal `new Worker(new URL(..., import.meta.url))`. The original constructor alias was not recognized by Vite. This showcase copy fixes that packaging boundary while retaining injectable Worker classes for tests; it does not replace the geometry algorithm.
