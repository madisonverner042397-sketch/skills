---
name: "expo-react-native"
description: "Use when building or reviewing a cross-platform mobile app with Expo and React Native: Expo Router navigation, theming, API and auth services, secure storage, device features, builds with EAS."
---

# Expo + React Native

Adapted from Awesome Grok Skills (MIT), updated for current Expo practice. Check the project's Expo SDK version and use `npx expo install` so native packages match it.

## Project setup
- `npx create-expo-app@latest` (TypeScript, Expo Router). Use development builds (`expo-dev-client`) once you need native modules not in Expo Go.
- Structure: `app/` (file-based routes, `_layout.tsx`, `(tabs)/`, `(auth)/` groups), `components/`, `hooks/`, `lib/` (api, auth, storage), `constants/theme.ts`.
- Configure via `app.config.ts` (dynamic env), bundle IDs, permissions strings, icons and splash.

## Navigation (Expo Router)
- Stack and Tabs layouts in `_layout.tsx`; typed routes; `router.push/replace`, `<Link>`.
- Gate auth with a root layout that redirects (`<Redirect>`) based on session state; keep the splash screen up until auth state loads.

## Theming & UI
- Light/dark theme from `useColorScheme()`; central tokens for colors, spacing, typography.
- Use `Pressable` with visible pressed states, `SafeAreaView`/`react-native-safe-area-context`, `KeyboardAvoidingView` for forms.
- Accessibility: `accessibilityLabel`, `accessibilityRole`, minimum 44×44 pt touch targets, support Dynamic Type/font scaling.
- Lists: `FlatList`/`FlashList` with stable `keyExtractor`; never map large arrays inside `ScrollView`.

## Data & auth
- API client with base URL from config, timeouts, typed responses, and a single place for auth headers and 401 handling (token refresh or sign-out).
- Server state with TanStack Query (caching, retries, refetch on focus/reconnect).
- Store tokens in `expo-secure-store`, never AsyncStorage. Use AsyncStorage/MMKV only for non-sensitive prefs.
- OAuth via `expo-auth-session` / `expo-web-browser`, or a provider SDK (Supabase, Clerk, Firebase).

## Device features
- Request permissions just-in-time with a clear explanation; handle denial gracefully.
- Camera: `expo-camera`; images: `expo-image-picker` + `expo-image` for display; location: `expo-location` (foreground first, background only if essential); notifications: `expo-notifications`.
- Test on both a real iOS and a real Android device — simulators hide permission, performance and keyboard issues.

## Performance
Memoize heavy components, avoid inline object/function props in long lists, use Reanimated for animations on the UI thread, optimize images, profile with React DevTools / Flipper alternatives and the Expo performance monitor. See `mobile-performance` skill for more.

## Build & release
EAS Build (`eas build -p ios|android`), EAS Submit, and EAS Update for OTA JS updates (respect runtime versions; never OTA native changes). Keep secrets in EAS environment variables, not in the bundle — anything in the JS bundle is public.

## Testing
Jest + React Native Testing Library for components; Maestro or Detox for E2E flows.