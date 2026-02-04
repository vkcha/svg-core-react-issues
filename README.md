# @vkcha/svg-core-react — Issue Tracker

This repository is **issues-only** for [`@vkcha/svg-core-react`](https://www.npmjs.com/package/@vkcha/svg-core-react).  
The source code lives in a private monorepo, so this repo contains **no implementation code**.

## Links

- **Live demo:** [vkcha.com](https://vkcha.com)
- **Documentation:** [vkcha.com/#docs](https://vkcha.com/#docs)
- **NPM:** [npmjs.com/package/@vkcha/svg-core-react](https://www.npmjs.com/package/@vkcha/svg-core-react)

> For issues with the core vanilla library, see [@vkcha/svg-core](https://github.com/vkcha/svg-core-issues).

---

## What to file here

- Bug reports specific to the **React components** (`PanZoomCanvasView`, `SvgCoreView`)
- React lifecycle issues (mounting, unmounting, refs)
- TypeScript type issues with React props
- Feature requests for React-specific functionality
- Documentation requests

> **Note:** If the issue occurs in vanilla JS as well, please file it in the [svg-core-issues](https://github.com/vkcha/svg-core-issues) repo instead.

---

## Before you submit

Please include:

| Field | Details |
|-------|---------|
| **Package versions** | `@vkcha/svg-core-react` + `@vkcha/svg-core` + `react` versions |
| **Browser + OS** | e.g., Chrome 120, macOS 14 |
| **Expected behavior** | What you expected to happen |
| **Actual behavior** | What actually happened |
| **Minimal reproduction** | Code snippet or a small repo link |
| **Console errors / screenshots** | If relevant |

---

## Minimal reproduction template (SvgCoreView)

```tsx
import { useMemo, useRef } from "react";
import { SvgCoreView } from "@vkcha/svg-core-react";
import type { SvgCoreViewHandle, NodeOptions } from "@vkcha/svg-core-react";

function BugRepro() {
  const coreRef = useRef<SvgCoreViewHandle>(null);

  const nodes = useMemo<NodeOptions[]>(
    () => [
      {
        id: "node-1",
        x: 0,
        y: 0,
        fragment: `<rect width="120" height="60" fill="#10b981" />`,
      },
    ],
    [],
  );

  return (
    <SvgCoreView
      ref={coreRef}
      nodes={nodes}
      init={{
        panZoom: { wheelMode: "pan" },
        culling: { enabled: true },
      }}
      style={{ width: "100%", height: 400 }}
    />
  );
}

// Describe the issue here...
```

---

## Minimal reproduction template (PanZoomCanvasView)

```tsx
import { useRef } from "react";
import { PanZoomCanvasView } from "@vkcha/svg-core-react";
import type { PanZoomCanvasViewHandle } from "@vkcha/svg-core-react";

function BugRepro() {
  const viewRef = useRef<PanZoomCanvasViewHandle>(null);

  return (
    <PanZoomCanvasView
      ref={viewRef}
      options={{ wheelMode: "pan" }}
      style={{ width: "100%", height: 400 }}
    >
      <rect x={0} y={0} width={100} height={50} fill="#3b82f6" />
    </PanZoomCanvasView>
  );
}

// Describe the issue here...
```

---

## Related

- [@vkcha/svg-core-issues](https://github.com/vkcha/svg-core-issues) — Issues for the core vanilla library
- [@vkcha/svg-core](https://www.npmjs.com/package/@vkcha/svg-core) — Core package on NPM
- [@vkcha/svg-core-react](https://www.npmjs.com/package/@vkcha/svg-core-react) — React package on NPM
