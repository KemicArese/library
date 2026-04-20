---
Task ID: 2
Agent: fullstack-developer
Task: Redesign login page and catalogue grid in DPS Library System

Work Log:
- Read and analyzed the full page.tsx codebase (~2266 lines) to understand existing architecture, state management, and UI patterns
- Updated Settings interface to include `password` field with default 'admin123'
- Updated `userRole` type from `'guest' | 'teacher'` to `'guest' | 'teacher' | 'student'`
- Added new state variables: `loginView`, `studentLoginMode`, `studentForm`, `librarianForm`, `expandedGenres`, `settingPassword`
- Added `isStudent` computed variable
- Added `studentFormSections` useMemo for dynamic section dropdown based on selected class
- Implemented `handleStudentAuth` callback with register/login mode toggle, localStorage persistence under `dps_lib3_students` key
- Implemented `handleLibrarianAuth` callback with name/password validation against settings
- Updated `signOut` to reset all login-related state
- Updated `saveSettingsFn` to handle password changes
- Completely redesigned login page with:
  - Decorative dark background with floating book/library-themed elements (CSS float animations)
  - Noise texture overlay using SVG data URI
  - Radial gold gradient glow behind login card
  - Floating geometric shapes (circles, squares) at low opacity
  - Three clickable login option cards: Student, Librarian, Guest
  - Student form with Name, Class dropdown (I-XII), Section dropdown (dynamic), Admission No., Password
  - Toggle between Register and Login modes for students
  - Librarian form with Name and Password fields
  - Guest instant login (no form)
  - Back navigation from forms to options view
- Redesigned catalogue page with:
  - Genre-grouped collapsible sections when no category filter is active
  - Each genre section has colored accent bar, genre name, book count badge, and expand/collapse chevron
  - All genres expanded by default (expandedGenres state tracking)
  - Flat grid layout when a specific category filter is selected
  - Book card design preserved with Read Now, edit, delete actions
- Updated Settings page to include Login Password field
- Updated init code to handle migration of existing settings without password
- Run `bun run lint` - passed with no errors
- Verified compilation success via dev.log

Stage Summary:
- Login page redesigned from simple Google/Guest card to a full 3-option card-based experience with decorative background, floating animations, and complete student registration/login + librarian authentication flows
- Catalogue page redesigned from flat grid to genre-grouped collapsible sections with colored accents and book count badges
- Student role implemented: can see Dashboard, Catalogue (with Read Now), Read Online, Reports, AI Assistant; cannot see Members, Settings
- All data persists in localStorage; no backend changes needed
- Lint passes cleanly, dev server compiles successfully
