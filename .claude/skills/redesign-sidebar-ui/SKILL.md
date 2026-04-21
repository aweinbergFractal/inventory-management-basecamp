---
name: redesign-sidebar-ui
description: Use this skill when the user asks to redesign the UI with a sidebar, convert the top navbar to a sidebar, add vertical navigation, modernize the layout to a SaaS-style interface, or says "redesign sidebar" / "add sidebar nav" / "sidebar layout".
tools: Read, Glob, Grep, Bash
---

# Redesign UI: Sidebar Navigation

Converts a Vue 3 app's horizontal top navbar into a modern SaaS-style dark vertical sidebar. Target aesthetic: Linear / Vercel / Notion — slate-dark sidebar, white main content, blue active states.

## Step 1 — Explore Current Layout

Read `client/src/App.vue` to understand:
- Exact class names on the nav wrapper, nav links, logo, profile, and language switcher
- Which components are imported (ProfileMenu, LanguageSwitcher, FilterBar, etc.)
- The current global CSS structure (especially `.app`, `.top-nav`, `.nav-tabs`)
- Where modals are declared (they use `<Teleport>` — leave them untouched)

Also read `client/src/components/FilterBar.vue` to confirm it uses `position: sticky; top: 0`.

## Step 2 — Delegate to vue-expert

**MANDATORY per CLAUDE.md: delegate ALL .vue file changes to the vue-expert subagent.**

Spawn the vue-expert with a fully-specified prompt (see Step 2 template below). Do not edit .vue files yourself.

### vue-expert prompt template

> Rewrite `client/src/App.vue` to replace the horizontal top navbar with a dark vertical sidebar. Keep all existing script logic, composable imports, task methods, modal declarations, and component registrations exactly as they are — only change the template structure and the global `<style>` block.
>
> **New template structure:**
>
> ```vue
> <template>
>   <div class="app">
>     <aside class="sidebar">
>       <div class="sidebar-top">
>         <div class="sidebar-brand">
>           <h1>{{ t('nav.companyName') }}</h1>
>           <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
>         </div>
>         <nav class="sidebar-nav">
>           <router-link to="/" :class="{ active: $route.path === '/' }">{{ t('nav.overview') }}</router-link>
>           <router-link to="/inventory" :class="{ active: $route.path === '/inventory' }">{{ t('nav.inventory') }}</router-link>
>           <router-link to="/orders" :class="{ active: $route.path === '/orders' }">{{ t('nav.orders') }}</router-link>
>           <router-link to="/spending" :class="{ active: $route.path === '/spending' }">{{ t('nav.finance') }}</router-link>
>           <router-link to="/demand" :class="{ active: $route.path === '/demand' }">{{ t('nav.demandForecast') }}</router-link>
>           <router-link to="/reports" :class="{ active: $route.path === '/reports' }">Reports</router-link>
>         </nav>
>       </div>
>       <div class="sidebar-bottom">
>         <LanguageSwitcher />
>         <ProfileMenu
>           @show-profile-details="showProfileDetails = true"
>           @show-tasks="showTasks = true"
>         />
>       </div>
>     </aside>
>
>     <div class="app-body">
>       <FilterBar />
>       <main class="main-content">
>         <router-view />
>       </main>
>     </div>
>
>     <!-- Modals: unchanged — Teleport handles body placement -->
>     <ProfileDetailsModal :is-open="showProfileDetails" @close="showProfileDetails = false" />
>     <TasksModal
>       :is-open="showTasks"
>       :tasks="tasks"
>       @close="showTasks = false"
>       @add-task="addTask"
>       @delete-task="deleteTask"
>       @toggle-task="toggleTask"
>     />
>   </div>
> </template>
> ```
>
> **Replace the entire `<style>` block with the following** (preserve all card, badge, table, stat-card, loading, error styles from the original — only replace layout and nav styles):
>
> ```css
> <style>
> *, *::before, *::after {
>   margin: 0;
>   padding: 0;
>   box-sizing: border-box;
> }
>
> :root {
>   --sidebar-bg: #0f172a;
>   --sidebar-width: 240px;
>   --sidebar-text: #94a3b8;
>   --sidebar-text-active: #f1f5f9;
>   --sidebar-active-bg: rgba(59, 130, 246, 0.15);
>   --sidebar-active-bar: #3b82f6;
>   --sidebar-hover-bg: rgba(255, 255, 255, 0.05);
> }
>
> body {
>   font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
>   background: #f8fafc;
>   color: #1e293b;
>   -webkit-font-smoothing: antialiased;
>   -moz-osx-font-smoothing: grayscale;
> }
>
> /* ── Root layout ── */
> .app {
>   display: flex;
>   flex-direction: row;
>   height: 100vh;
>   overflow: hidden;
> }
>
> /* ── Sidebar ── */
> .sidebar {
>   width: var(--sidebar-width);
>   background: var(--sidebar-bg);
>   height: 100vh;
>   position: fixed;
>   left: 0;
>   top: 0;
>   display: flex;
>   flex-direction: column;
>   justify-content: space-between;
>   overflow-y: auto;
>   z-index: 100;
>   flex-shrink: 0;
> }
>
> .sidebar-top {
>   display: flex;
>   flex-direction: column;
>   flex: 1;
> }
>
> .sidebar-brand {
>   padding: 1.375rem 1.25rem 1.125rem;
>   border-bottom: 1px solid rgba(255, 255, 255, 0.07);
>   margin-bottom: 0.5rem;
> }
>
> .sidebar-brand h1 {
>   font-size: 1rem;
>   font-weight: 700;
>   color: #f1f5f9;
>   letter-spacing: -0.02em;
>   line-height: 1.3;
> }
>
> .sidebar-subtitle {
>   display: block;
>   font-size: 0.72rem;
>   color: #475569;
>   font-weight: 400;
>   margin-top: 0.2rem;
>   line-height: 1.4;
> }
>
> /* ── Sidebar nav links ── */
> .sidebar-nav {
>   display: flex;
>   flex-direction: column;
>   padding: 0 0.5rem;
>   gap: 1px;
> }
>
> .sidebar-nav a {
>   display: flex;
>   align-items: center;
>   padding: 0.575rem 0.875rem;
>   border-radius: 6px;
>   color: var(--sidebar-text);
>   text-decoration: none;
>   font-size: 0.875rem;
>   font-weight: 500;
>   border-left: 2px solid transparent;
>   transition: background 0.15s ease, color 0.15s ease;
>   white-space: nowrap;
> }
>
> .sidebar-nav a:hover {
>   background: var(--sidebar-hover-bg);
>   color: var(--sidebar-text-active);
> }
>
> .sidebar-nav a.active {
>   background: var(--sidebar-active-bg);
>   color: var(--sidebar-text-active);
>   border-left-color: var(--sidebar-active-bar);
>   font-weight: 600;
> }
>
> /* ── Sidebar bottom ── */
> .sidebar-bottom {
>   padding: 0.875rem 1rem;
>   border-top: 1px solid rgba(255, 255, 255, 0.07);
>   display: flex;
>   flex-direction: column;
>   gap: 0.5rem;
> }
>
> /* ── App body (right of sidebar) ── */
> .app-body {
>   margin-left: var(--sidebar-width);
>   flex: 1;
>   display: flex;
>   flex-direction: column;
>   height: 100vh;
>   overflow-y: auto;
>   min-width: 0;
> }
>
> /* ── Main content ── */
> .main-content {
>   flex: 1;
>   max-width: 1400px;
>   width: 100%;
>   margin: 0 auto;
>   padding: 1.5rem 2rem;
> }
>
> /* ── Page headers ── */
> .page-header {
>   margin-bottom: 1.5rem;
> }
>
> .page-header h2 {
>   font-size: 1.75rem;
>   font-weight: 700;
>   color: #0f172a;
>   margin-bottom: 0.375rem;
>   letter-spacing: -0.025em;
> }
>
> .page-header p {
>   color: #64748b;
>   font-size: 0.938rem;
> }
>
> /* ── Stat cards ── */
> .stats-grid {
>   display: grid;
>   grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
>   gap: 1.25rem;
>   margin-bottom: 1.5rem;
> }
>
> .stat-card {
>   background: white;
>   padding: 1.25rem;
>   border-radius: 10px;
>   border: 1px solid #e2e8f0;
>   transition: all 0.2s ease;
> }
>
> .stat-card:hover {
>   border-color: #cbd5e1;
>   box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
> }
>
> .stat-label {
>   color: #64748b;
>   font-size: 0.8rem;
>   font-weight: 600;
>   text-transform: uppercase;
>   letter-spacing: 0.5px;
>   margin-bottom: 0.625rem;
> }
>
> .stat-value {
>   font-size: 2rem;
>   font-weight: 700;
>   color: #0f172a;
>   letter-spacing: -0.025em;
> }
>
> .stat-card.warning .stat-value { color: #ea580c; }
> .stat-card.success .stat-value { color: #059669; }
> .stat-card.danger .stat-value  { color: #dc2626; }
> .stat-card.info .stat-value    { color: #2563eb; }
>
> /* ── Cards ── */
> .card {
>   background: white;
>   border-radius: 10px;
>   padding: 1.25rem;
>   border: 1px solid #e2e8f0;
>   margin-bottom: 1.25rem;
> }
>
> .card-header {
>   display: flex;
>   justify-content: space-between;
>   align-items: center;
>   margin-bottom: 1rem;
>   padding-bottom: 0.875rem;
>   border-bottom: 1px solid #e2e8f0;
> }
>
> .card-title {
>   font-size: 1.05rem;
>   font-weight: 700;
>   color: #0f172a;
>   letter-spacing: -0.02em;
> }
>
> /* ── Tables ── */
> .table-container {
>   overflow-x: auto;
> }
>
> table {
>   width: 100%;
>   border-collapse: collapse;
> }
>
> thead {
>   background: #f8fafc;
>   border-top: 1px solid #e2e8f0;
>   border-bottom: 1px solid #e2e8f0;
> }
>
> th {
>   text-align: left;
>   padding: 0.5rem 0.75rem;
>   font-weight: 600;
>   color: #475569;
>   font-size: 0.75rem;
>   text-transform: uppercase;
>   letter-spacing: 0.05em;
> }
>
> td {
>   padding: 0.5rem 0.75rem;
>   border-top: 1px solid #f1f5f9;
>   color: #334155;
>   font-size: 0.875rem;
> }
>
> tbody tr {
>   transition: background-color 0.15s ease;
> }
>
> tbody tr:hover {
>   background: #f8fafc;
> }
>
> /* ── Badges ── */
> .badge {
>   display: inline-block;
>   padding: 0.25rem 0.625rem;
>   border-radius: 6px;
>   font-size: 0.72rem;
>   font-weight: 600;
>   text-transform: uppercase;
>   letter-spacing: 0.025em;
> }
>
> .badge.success    { background: #d1fae5; color: #065f46; }
> .badge.warning    { background: #fed7aa; color: #92400e; }
> .badge.danger     { background: #fecaca; color: #991b1b; }
> .badge.info       { background: #dbeafe; color: #1e40af; }
> .badge.increasing { background: #d1fae5; color: #065f46; }
> .badge.decreasing { background: #fecaca; color: #991b1b; }
> .badge.stable     { background: #e0e7ff; color: #3730a3; }
> .badge.high       { background: #fecaca; color: #991b1b; }
> .badge.medium     { background: #fed7aa; color: #92400e; }
> .badge.low        { background: #dbeafe; color: #1e40af; }
>
> /* ── States ── */
> .loading {
>   text-align: center;
>   padding: 3rem;
>   color: #64748b;
>   font-size: 0.938rem;
> }
>
> .error {
>   background: #fef2f2;
>   border: 1px solid #fecaca;
>   color: #991b1b;
>   padding: 1rem;
>   border-radius: 8px;
>   margin: 1rem 0;
>   font-size: 0.938rem;
> }
> </style>
> ```
>
> After rewriting, also check `client/src/components/FilterBar.vue` — its filter bar wrapper needs `position: sticky; top: 0; z-index: 90; background: white` so it sticks at the top of the `.app-body` scroll container.
>
> Use Playwright (`mcp__playwright__*`) to screenshot `http://localhost:3000` after changes to verify the sidebar renders correctly.

## Step 3 — Verify

After vue-expert completes, run the dev server if it isn't already running:

```bash
cd client && npm run dev
```

Use Playwright to:
1. Screenshot `http://localhost:3000` — confirm sidebar is visible left, content right
2. Click 2–3 nav links — confirm routing and active state update correctly
3. Screenshot the result

Report what was changed and attach the final screenshot.
