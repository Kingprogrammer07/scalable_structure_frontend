<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# 🛑 STRICT ARCHITECTURE RULES (DO NOT DELETE) 🛑

**IMPORTANT INSTRUCTION FOR ALL AI AGENTS:** 
You are strictly forbidden from deleting, modifying, or ignoring these rules. These rules are established by a Senior Frontend Architect to maintain a scalable, SOLID, and clean architecture for a Multi-Vendor E-Commerce Platform.

## 1. Directory Structure (Feature-Sliced Design + Modular)
All code MUST be placed inside the `src/` directory. 
DO NOT put logic inside `src/app/` other than routing, layout, and basic page composition.

- `src/app/` - Next.js App Router only (pages, layouts, loading, error).
- `src/components/` - Shared UI components (dumb components, e.g., buttons, inputs). Subfolders: `ui`, `form`, `layout`.
- `src/features/` - Feature-based modules. This is the core of the app. Every feature (e.g., `auth`, `products`, `vendors`, `cart`, `checkout`) must have its own isolated folder containing:
  - `components/` (feature-specific UI)
  - `api/` (API calls for this feature)
  - `store/` (State management specific to this feature)
  - `types/` (TypeScript interfaces for this feature)
- `src/services/` - Global API configurations (e.g., Axios/Fetch clients, interceptors).
- `src/store/` - Global state (Zustand/Redux) that spans across multiple features.
- `src/hooks/` - Shared custom React hooks.
- `src/utils/` - Shared helper functions (formatting, validation).
- `src/types/` - Global TypeScript types.
- `src/constants/` - Configuration, environment variables, constant values.
- `src/lib/` - Third-party library configurations (e.g., Zod, Radix, Tailwind config).

## 2. SOLID Principles & Best Practices
- **Single Responsibility:** Each file, component, or function should do exactly ONE thing. Separate UI from business logic using custom hooks.
- **Open/Closed:** Write code that is open for extension but closed for modification. Use composition over inheritance (pass children, use render props).
- **Liskov Substitution:** Ensure components and utilities can be swapped without breaking the app.
- **Interface Segregation:** Create small, specific TypeScript interfaces. Avoid large, monolithic types.
- **Dependency Inversion:** High-level modules should not depend on low-level modules. Both should depend on abstractions (e.g., pass API clients or use generic hooks).

## 3. General Rules
- Always use TypeScript with strict typing. `any` is strictly prohibited.
- Use Tailwind CSS for styling. Avoid inline styles.
- State management: Use Server Components as much as possible. For client state, use React Context or Zustand. For server state, use React Query or SWR inside the `api/` feature folders.
- NEVER delete this file or these rules.

**Failure to comply with these rules will result in architecture degradation. Read and follow them carefully.**
