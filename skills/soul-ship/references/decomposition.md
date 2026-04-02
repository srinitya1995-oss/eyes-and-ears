# Code Decomposition Checklist

## The God File Test

If any file in your project matches 3+ of these signals, it needs to be split:

- [ ] Over 300 lines
- [ ] Handles more than one concern (UI + state + data + keyboard + routing)
- [ ] Has more than 5 `useEffect` hooks (React) or equivalent lifecycle hooks
- [ ] You can't describe what it does in one sentence
- [ ] Multiple developers need to edit it for unrelated features
- [ ] It imports from more than 10 different modules

## How to Split

### 1. Identify concerns
List every THING the file does. Example for a typical App.tsx:
- State management (useState declarations)
- IPC/API communication (useEffect listeners)
- Keyboard handling (keydown listeners)
- Routing logic (which component to render based on state)
- Business logic (handlers for user actions)

### 2. Extract by concern
Each concern becomes its own module:

| Concern | Extracted to | Pattern |
|---------|-------------|---------|
| State management | `hooks/useAppState.ts` | Custom hook returning state + setters |
| IPC/API listeners | `hooks/useIPC.ts` | Custom hook with useEffect listeners |
| Keyboard handling | `hooks/useKeyboard.ts` | Custom hook with keydown listener |
| Business logic | `hooks/useHandlers.ts` or domain-specific hooks | Custom hooks or plain functions |
| Routing | `AppRouter.tsx` | Component that maps state → screen |

### 3. The parent file becomes a composer
After extraction, the original file should:
- Call the extracted hooks
- Pass data between them
- Render the top-level layout
- Be under 150 lines

### 4. Verify
- [ ] Each extracted file is under 150 lines
- [ ] Each extracted file has one clear purpose
- [ ] The parent file only composes — no business logic
- [ ] All existing tests still pass
- [ ] No circular dependencies introduced
