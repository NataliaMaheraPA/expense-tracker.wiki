## 🏷️ Naming Conventions

### Folders
* kebab-case → user-profile/, checkout-summary/
* Components use PascalCase → Button/, Modal/

### Files
* index.tsx → main entry, keep minimal (re-exports or main component only)
* types.ts → props/interfaces
* constants.ts → constants specific to scope
* useSomething.ts → local hooks (used only within component/folder)
* ComponentName.module.css → styles (CSS Modules)

👉 Subfolders (hooks/, utils/, constants.ts) are optional — create only if logic requires.

## 📁 Folder Structure
```txt
/.
├─ components/            # Reusable UI components
├─ constants/             # Global constants
├─ features/              # Page/domain-specific (not reusable)
│  └─ SomePage/
│     ├─ animations/      # Page-only animations (if needed)
│     │  └─ AnimationName/  
│     │     ├─ constants.ts
│     │     ├─ hooks/
│     │     ├─ index.ts        # Keep minimal
│     │     ├─ types.ts
│     │     └─ utils/
│     ├─ components/      # Page-specific components
│     ├─ constants.ts
│     ├─ hooks/
│     ├─ index.ts         # Keep minimal
│     ├─ types.ts
│     └─ utils/
├─ hooks/                 # General reusable hooks
├─ utils/                 # General reusable utils
├─ shared-animations/     # Animations reused across pages
│  └─ AnimationName/
│     ├─ constants.ts
│     ├─ hooks/
│     ├─ index.ts
│     ├─ types.ts
│     └─ utils/
```

## 📐 Code Guidelines

* Keep components small.
* If you use more than 2 hooks in a component → extract into a custom hook.
### For custom animations:
* Create a hook (useAnimationName.ts).
* Move constants & utils out of the hook.
* Import the hook into the component.

