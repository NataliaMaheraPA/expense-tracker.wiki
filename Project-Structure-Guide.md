# This document describes the folder structure used in the project.
## The goal is to clearly separate feature-specific and reusable code.

Rules of usage

features/ — everything tied to one page/domain, not reused elsewhere.

components/ — general, reusable UI components.

hooks/ — generic reusable hooks (moved out of components/).

shared-animations/ — reusable animations with their own types, hooks, utils, constants.

constants/ — global constants or config, not page-specific.

Subfolders (hooks/, utils/, constants.ts) are optional → create only if logic requires.

index.ts files must stay minimal and clear → only re-exports or main entry logic.

```txt
/.
├─ hooks/                 # General reusable hooks
├─ features/              # Page/domain-specific logic (not reusable)
│  └─ SomePage/
│     ├─ animations/      # Page-only animations (create if needed)
│     │  └─ AnimationName/
│     │     ├─ index.ts        # Keep minimal & clean
│     │     ├─ types.ts        # Types/interfaces
│     │     ├─ hooks/          # Only if logic requires
│     │     ├─ utils/          # Only if logic requires
│     │     └─ constants.ts    # Only if logic requires
│     ├─ components/      # Components related only to this page
│     ├─ hooks/           # Page-specific hooks (if needed)
│     ├─ utils/           # Page-specific utilities (if needed)
│     ├─ constants.ts     # Page-specific constants
│     ├─ types.ts         # Page-specific types/interfaces
│     └─ index.ts         # Keep minimal & clear
├─ components/            # General reusable components
├─ shared-animations/     # Animations reused across multiple pages
│  └─ AnimationName/
│     ├─ index.ts         # Keep minimal & clean
│     ├─ types.ts         # Types/interfaces
│     ├─ hooks/           # Only if logic requires
│     ├─ utils/           # Only if logic requires
│     └─ constants.ts     # Only if logic requires
├─ constants/             # Global constants and general logic
```



