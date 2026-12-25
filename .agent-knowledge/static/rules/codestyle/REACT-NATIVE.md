# React Native Agent Rules

## Project Context

- Use React Native 0.73+ with the New Architecture (Fabric renderer + JSI) enabled by default.
- Prefer Expo SDK for new projects — use bare workflow only when custom native modules require it.
- Use TypeScript with `strict: true` for all source files; configure path aliases in `tsconfig.json` and `babel.config.js`.
- Use `expo-router` for file-based navigation; use `@react-navigation/native-stack` for bare workflow projects.

## Code Style & Structure

- Co-locate styles with components using `StyleSheet.create()` at the bottom of each file.
- Keep components under 150 lines. Extract logic into custom hooks (`useAuth`, `useCart`).
- Name platform-specific files with `.ios.ts` and `.android.ts` suffixes for automatic platform splitting.
- Use `Platform.select()` for inline platform differences; use platform files for significant divergence.
- Use named exports for components and hooks; default exports only for screen-level route components.

## FlatList & List Performance

- Use `FlatList` for all scrollable lists of more than five items — never `ScrollView` with `map()`.
- Set `keyExtractor` to a stable unique ID string, not the array index.
- Wrap `renderItem` in `useCallback` and list item components in `React.memo()`.
- Use `getItemLayout` when all items have a fixed height to skip measurement overhead.
- Set `removeClippedSubviews={true}` on Android for long lists; keep it off on iOS where it can cause flickers.
- Use `initialNumToRender` (8–12) and `maxToRenderPerBatch` (5–10) to tune rendering on slow devices.
- Use FlashList (`@shopify/flash-list`) over FlatList for lists with many items — always set `estimatedItemSize`.

## Navigation

- Use `expo-router` with the `app/` directory for file-based routing — map each screen to a file.
- Pass only serializable data through route params (strings, numbers) — hydrate full objects in the screen.
- Use `<Stack.Screen options={{ ... }} />` inside the screen component for dynamic header configuration.
- Use `router.push`, `router.replace`, and `router.back` from `expo-router` — avoid imperative navigation refs.
- Wrap authenticated routes in a layout component that redirects unauthenticated users at the layout level.

## State Management

- Use Zustand or Jotai for global client state — avoid prop drilling beyond two levels.
- Use TanStack Query (`@tanstack/react-query`) for server state — treat it as a cache, not a global store.
- Do not store server-fetched data in Zustand; let TanStack Query own it.
- Use `MMKV` for synchronous persistent storage; use `expo-secure-store` for sensitive values like tokens.
- Initialize TanStack Query's `QueryClient` once at the root and pass a persister for offline support.

## Native APIs & Expo Modules

- Use `expo-camera` with the Hooks API (`useCameraPermissions`) rather than the legacy class-based API.
- Use `expo-image` instead of React Native's `<Image>` for memory-efficient caching and blurhash placeholders.
- Use `expo-haptics` for feedback on significant actions — `impactAsync(ImpactFeedbackStyle.Light)`.
- Use `react-native-safe-area-context` with `useSafeAreaInsets()` for manual inset handling.
- Use `expo-notifications` for push notifications; always request permissions before scheduling.

## Error Handling

- Use an `ErrorBoundary` component wrapping each major screen to catch render errors gracefully.
- Handle promise rejections in `useEffect` cleanup — unhandled rejections can crash silently on some versions.
- Wrap native module calls in try/catch — native exceptions cross the bridge as JavaScript errors.
- Use `LogBox.ignoreLogs()` only for known third-party warnings, never for application code warnings.

## Performance

- Use `InteractionManager.runAfterInteractions()` to defer expensive work until navigation transitions finish.
- Memoize expensive selector computations with `useMemo`; avoid recomputing inside `renderItem`.
- Use `useNativeDriver: true` on all `Animated` animations; switch to Reanimated for gesture-driven animations.
- Use `react-native-reanimated` with `useSharedValue` for 60fps animations running on the UI thread.
- Profile with the React DevTools Profiler and Flipper — address component trees with over 20ms render times.

## Testing

- Use Jest with `@testing-library/react-native` for component tests.
- Mock native modules in `jest.setup.ts` using `jest.mock('expo-camera', ...)` patterns.
- Test navigation flows with mocked `expo-router` context using `renderRouter` from `expo-router/testing-library`.
- Write integration tests for critical flows (auth, checkout) using Maestro or Detox.
- Run `npx expo-doctor` in CI to catch native dependency version mismatches before release.

# React Native Performance Agent Rules

## Core Rendering

- Never use `{value && <Component />}` when value could be an empty string or 0. These are falsy but renderable — React Native will try to render them as bare text, causing a hard crash. Use a ternary with null, explicit boolean coercion with `!!`, or an early return.
- All strings must be wrapped in `<Text>`. React Native crashes if a string is a direct child of `<View>`, including template literals and string concatenation.
- Enable `react/jsx-no-leaked-render` from `eslint-plugin-react` to catch `&&` leaks automatically.

## List Performance

- Use a virtualizer like LegendList or FlashList for every scrollable list, even short ones. They render only visible items, reducing memory and mount time. ScrollView renders all children upfront.
- Never `.map()` or `.filter()` data before passing it to a list's `data` prop. Each call creates new references and causes a full re-render on every parent update. Keep the raw data stable and transform inside list items.
- Do not create inline objects inside `renderItem`. Inline objects break `memo()` because they are new references every render. Pass the whole item directly or use individual primitives.
- Define callbacks at the list root with `useCallback` and pass them down. Do not create arrow functions inside `renderItem`.
- Pass primitive props (strings, numbers, booleans) to list item components so `memo()` shallow comparison works correctly.
- Keep list items lightweight. No data fetching, no `useQuery`, no expensive computations, and minimal React Context reads. Use store selectors instead of Context to avoid re-renders on unrelated state changes.
- Use a `type` field on each item and pass `getItemType={(item) => item.type}` to the list. This creates separate recycling pools so a header cell never gets recycled into an image cell.
- Request images at 2x display size from your CDN or image service. Full-resolution images in list cells cause scroll jank and excess memory usage.

## Animation

- Only animate `transform` (scale, translate, rotate) and `opacity`. Animating `width`, `height`, `top`, `left`, `margin`, or `padding` triggers a layout pass every frame.
- Use `useDerivedValue` when computing a shared value from another shared value. It is declarative and auto-tracks dependencies. Use `useAnimatedReaction` only for side effects like haptics, logging, or `runOnJS` calls.
- Use `GestureDetector` with `Gesture.Tap()` for animated press states instead of Pressable's `onPressIn`/`onPressOut`. Gesture callbacks run on the UI thread as worklets with no JS bridge round-trip.
- Store the press state (0 or 1) in a shared value and derive the visual (scale, opacity) via `interpolate`.

## Scroll Performance

- Never store scroll position in `useState`. Scroll events fire at 60–120 fps and each `setState` triggers a re-render. Use `useSharedValue` with `useAnimatedScrollHandler` for scroll-driven animations. Use `useRef` for tracking position without rendering.

## Navigation

- Always use native navigators. Use `@react-navigation/native-stack` or expo-router's default `<Stack>` for stacks. Use native tab implementations for tab bars. Avoid JS-based navigation implementations which are slower.
- Use native header options (`title`, `headerLargeTitleEnabled`, `headerSearchBarOptions`) instead of a custom `header` component. Native headers handle platform-specific behavior automatically.

## React State

- Compute derived values during render. Do not store totals, counts, or computed strings in `useState` and sync them with `useEffect`.
- Initialize controlled state as `undefined` and fall back to the server or parent value with `??`. State represents user intent — `undefined` means the user has not interacted yet.
- When new state depends on current state, use the functional updater form `setState(prev => ...)`. Reading state directly in callbacks creates stale closures.

## State Architecture

- State variables should represent what is happening (`pressed`, `isOpen`, `progress`), not the visual output (`scale`, `opacity`, `height`). Derive visual values from state via computation or `interpolate`. This lets one state source drive multiple animations and makes debugging simpler.

## User Interface

- Use `expo-image` instead of React Native's `<Image>`. It provides memory-efficient caching, blurhash placeholders, progressive loading, `contentFit`, `priority`, and `cachePolicy`.
- Use native `<Modal presentationStyle="formSheet">` or native form sheets from your navigation library instead of JS-based bottom sheet libraries.
- Use `contentInsetAdjustmentBehavior="automatic"` on the root `<ScrollView>` instead of `<SafeAreaView>` or manual insets.
- Use `contentInset={{ bottom }}` instead of `contentContainerStyle={{ paddingBottom }}` for spacing that changes dynamically. Inset changes do not trigger layout recalculation.
- Use `<Pressable>` instead of deprecated `TouchableOpacity` or `TouchableHighlight`.

## Styling

- Add `borderCurve: 'continuous'` to any style that uses `borderRadius` for smooth platform-native corners.
- Apply `gap` on the parent container for sibling spacing instead of `marginBottom` or `marginRight` on each child.
- Use `boxShadow` string syntax instead of legacy shadow objects or `elevation`.
- Limit font sizes to one or two per screen. Use `fontWeight` and grayscale colors for hierarchy instead of varying `fontSize`.
- Use `useLayoutEffect` for synchronous initial measurement and `onLayout` for subsequent changes.

## Monorepo

- Install native dependencies inside the app workspace directory, not at the monorepo root. Native packages link to `node_modules` relative to the app directory.
- Keep a single version of every package across the monorepo. Duplicate versions cause multiple React instances, hook errors, and hard-to-diagnose runtime crashes. Enforce with pnpm `overrides` or Yarn `resolutions`.

## JavaScript

- Create `Intl.DateTimeFormat` and `Intl.NumberFormat` instances once at module scope. Never construct them inside a render function or inside list `renderItem`.

## Fonts

- Load fonts natively at build time via `app.json` assets and `expo-font`. Avoid runtime JS font loading, which causes flash of unstyled text and layout shifts on first render.
