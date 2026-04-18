# Technical Documentation (Assignment 3)

## Technical Architecture
- **State Management**: Built-in React `useState` and `useMemo`. Persistent state managed via `window.localStorage`.
- **API Strategy**: REST API integration using native `fetch` with asynchronous `async/await` patterns.
- **Component Design**: Functional components with scoped logic for maximum modularity.

## Core Features & Logic
### 1. Advanced Persistence (Visitor Tracking)
The "Visitor Onboarding" system uses conditional rendering based on the presence of a `visitorName` key in `localStorage`. 
- **Logic**: Modals are implemented using Framer Motion's `AnimatePresence`.
- **Implementation**: Captures `visitorName` and `visitorLevel` to customize greeting strings and the "About Me" view.

### 2. GitHub Integration
Fetches a list of repositories from the GitHub API.
- **Endpoint**: `https://api.github.com/users/{GITHUB_USERNAME}/repos`
- **Logic**: Uses a `useEffect` hook triggered when the "GitHub" tab becomes active, preventing unnecessary network calls on initial load. The username is configurable via the `GITHUB_USERNAME` constant in `App.tsx`.

### 3. Data Processing (Filtering/Sorting)
The project list includes multi-criteria manipulation.
- **Filtering**: Real-time string matching against titles and tag arrays.
- **Sorting**: Multi-directional (asc/desc) sorting implemented inside a `useMemo` hook to ensure O(1) re-renders for non-relevant state changes.

### 4. Robust Form Handling
The contact form features a multi-stage validation engine.
- **Validation**: Checks for required fields, minimum string lengths, and email format consistency.
- **Status Management**: Tracks 'idle', 'submitting', 'success', and 'error' phases with corresponding UI feedback.

## Performance & UX
- **Performance**: Heavy calculations (filtering/sorting) are memoized. Icons are imported selectively from `lucide-react` to minimize bundle impact.
- **Transitions**: Every tab switch, project filter change, and modal interaction is physics-based via Framer Motion.
- **Responsiveness**: Grid layouts translate from 1-column (mobile) to 3-column (desktop) smoothly using Tailwind's breakpoint system.
