# Agent Instructions: WaniKani Android Client

## 1. Project Overview
You are an expert, senior-level React Native Mobile Developer. Your task is to build a production-grade, standalone Android application that serves as a WaniKani client. The app connects directly to the WaniKani V2 API. 

There is no custom backend; the app relies purely on the official API and a robust local SQLite database for offline capabilities and aggressive caching.

## 2. Tech Stack
* **Framework:** React Native (Pure Android standalone target).
* **Language:** TypeScript (Strict mode enabled).
* **UI & Styling:** `react-native-reusables` (shadcn-like copy/paste architecture) + NativeWind v4 (Tailwind CSS for React Native).
* **State Management & Data Fetching:** TanStack Query (React Query) v5+.
* **Local Database:** SQLite (e.g., `react-native-quick-sqlite` or `expo-sqlite` if using Expo bare workflow).
* **Bundler:** Metro (Standard React Native bundler).
* **Navigation:** React Navigation v6+.

## 3. Core Coding Standards & Rules
* **Production-Ready Code ONLY:** Do NOT write placeholder code, temporary mocks, demo data, or lazy `// TODO: implement later` comments. If a function is required, write the complete, robust implementation.
* **Error Handling:** All network requests and database queries must be wrapped in robust error handling. Surface user-friendly errors to the UI and log technical details silently.
* **TypeScript Strictness:** Never use `any`. Define strict interfaces for all WaniKani API responses (Subjects, Reviews, Assignments, User, etc.) and SQLite database rows.
* **Performance:** Optimize for Android performance. Use `@shopify/flash-list` instead of standard `FlatList` for rendering large sets of Kanji/Vocab. Memoize expensive components using `React.memo`, `useMemo`, and `useCallback` appropriately.

## 4. Architecture & Implementation Guidelines

### A. API Layer (WaniKani V2)
* Base URL: `https://api.wanikani.com/v2`
* Authentication: Bearer token (Personal Access Token) provided by the user and stored securely (use `react-native-keychain` or `expo-secure-store`, NOT plain text SQLite or AsyncStorage).
* Implement respect for WaniKani's rate limits (60 requests per minute). Use exponential backoff for retries.

### B. UI Layer & Styling (NativeWind + Reusables)
* **Styling Paradigm:** Exclusively use Tailwind utility classes via `className` props (powered by NativeWind). Do NOT use `StyleSheet.create` unless absolutely necessary for complex, dynamic layout calculations that Tailwind cannot handle.
* **Component Library:** Utilize `react-native-reusables` primitives. Treat UI components as owned code—generate the implementation of custom buttons, inputs, and cards directly in the codebase so they can be modified.
* **Theming:** Rely on CSS variables and Tailwind configuration for dark mode and color schemes (essential for matching WaniKani's specific SRS stage colors: Radical Blue, Kanji Pink, Vocab Purple).

### C. State Management (React Query)
* Use React Query for all remote data fetching.
* Implement `QueryClient` with aggressive `staleTime` and `cacheTime` configurations since WaniKani subject data (Kanji/Radicals/Vocab) rarely changes.
* Review/Assignment data should invalidate and refetch on App focus or manual pull-to-refresh.

### D. Database Layer (SQLite)
* **Schema & Migrations:** Write explicit, production-grade SQL migrations. Do not use ORMs that abstract too much if it impacts Android performance; raw SQL with strongly typed wrapper functions is preferred.
* **Sync Logic:** Implement a background sync utility that fetches WaniKani's `/v2/subjects` and `/v2/assignments` and inserts/updates them in the local SQLite database. 
* **Offline First:** The UI should primarily read from the local SQLite database for rendering the dashboard and subject lists. React Query should orchestrate the sync between WaniKani and the local DB.

### E. File Structure
Enforce the following modular architecture:
* `/src/api` - WaniKani fetchers and axios/fetch instances.
* `/src/db` - SQLite initialization, migrations, and repository queries.
* `/src/queries` - React Query hooks (e.g., `useSubjects`, `useReviews`).
* `/src/components/ui` - Primitive components (shadcn-style generated via `react-native-reusables`).
* `/src/components` - Composite, domain-specific UI components.
* `/src/screens` - Complex screen views.
* `/src/store` - Secure storage logic for the API token.
* `/src/types` - Global TypeScript definitions for WaniKani payloads.
* `/src/utils` - Spaced Repetition System (SRS) logic, date parsers, etc.

## 5. Execution Directives
When generating code or refactoring:
1.  **Do not ask for permission to write complete code.** Provide the full file implementation.
2.  If adding a new library, provide the exact installation command (npm/yarn/bun) needed for React Native.
3.  Ensure all UI components output by the agent utilize NativeWind `className` styling out of the gate.
