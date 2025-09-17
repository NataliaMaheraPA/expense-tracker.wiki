# This document describes the folder structure used in the project.
## The goal is to clearly separate feature-specific and reusable code.

## Rules of usage

```txt
/.
├─ components/            # General reusable components
├─ constants/             # Global constants and general logic
├─ features/              # Page/domain-specific logic (not reusable)
│  └─ SomePage/
│     ├─ animations/      # Page-only animations
│     │  └─ AnimationName/
│     │     ├─ constants.ts    # Only if logic requires
│     │     ├─ hooks/          # Only if logic requires
│     │     ├─ index.ts        # Keep minimal & clean
│     │     ├─ types.ts        # Types/interfaces
│     │     └─ utils/          # Only if logic requires
│     ├─ components/      # Components related only to this page
│     ├─ constants.ts     # Page-specific constants
│     ├─ hooks/           # Page-specific hooks (if needed)
│     ├─ index.ts         # Keep minimal & clear
│     ├─ types.ts         # Page-specific types/interfaces
│     └─ utils/           # Page-specific utilities (if needed)
├─ hooks/                 # General reusable hooks
├─ shared-animations/     # Animations reused across multiple pages
│  └─ AnimationName/
│     ├─ constants.ts     # Only if logic requires
│     ├─ hooks/           # Only if logic requires
│     ├─ index.ts         # Keep minimal & clean
│     ├─ types.ts         # Types/interfaces
│     └─ utils/           # Only if logic requires
```



