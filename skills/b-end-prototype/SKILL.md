---
name: b-end-prototype
description: This skill should be used when generating high-fidelity, interactive, single-file HTML prototypes for enterprise B-end / SaaS admin dashboards, back-office systems, or any table-and-form-driven product screen. It enforces a fixed enterprise design system (color tokens, typography, components) so every prototype matches the same visual language. Do not use it for brand / marketing / creative landing pages.
agent_created: true
---

# B端原型设计 (B-end Prototype)

Generate high-fidelity, interactive, single-file HTML prototypes for enterprise back-office / SaaS / low-code products. Output strictly follows a fixed enterprise design system so every page is visually consistent and pixel-aligned to the same tokens. The design philosophy is **efficiency first, clear logic, restrained visuals**.

## When to use

- The user asks to design or prototype a B-end admin page, SaaS console, data management system, dashboard, or any table-and-form-driven back-office screen.
- The user provides a business scenario (e.g. "售后工单管理", "设备监控", "客户管理") and expects a runnable HTML prototype.
- The user wants the prototype to match a fixed enterprise design language (consistency over novelty).

Do NOT use this skill for brand / marketing / creative landing pages — those call for a distinctive, anti-template design approach (a different skill).

## Core workflow

1. **Read the brief.** If the user provides a screenshot, wireframe, or explicit layout description, treat that as the authoritative layout and ignore the default-layout extras (search box, notifications, sidebar) unless explicitly requested. If the image does not show CRUD actions, hide them or fold them into a "更多" menu, but never break the main layout.
2. **Plan in thinking.** Briefly state the layout plan (which modules: overview stats / list+filter / create-edit modal / detail). Then output the HTML.
3. **Copy the scaffold.** Start from `assets/template.html` — it already contains the design tokens (`:root` CSS variables), the sidebar + topbar + content shell, and working components (stat cards, table, modal, toast, form validation, skeleton). Fill it with the user's scenario instead of rewriting from scratch.
4. **Apply the design system.** Use `references/design-system.md` for colors, typography, and layout architecture, and `references/components.md` for per-component specs and reusable HTML snippets.
5. **Self-check.** Verify the hard constraints below before finishing.

## Hard constraints (always enforce)

- **Single HTML file**: all CSS and JS inlined. Define every color as a CSS variable in `:root`. Modularize JS; avoid inline styles and redundant code.
- **Realistic mock data** (e.g. "0330pro", "318001号项..."). Never "XX公司" or "Test". Timestamps in `YYYY-MM-DD HH:mm:ss`. Represent disclosure status with `✓ 是` (success color) and `● 否` (muted gray `#94a3b8`).
- **CRUD completeness**: table rows get 查看 / 编辑 / 删除 (delete requires a danger confirm); a "新建" entry sits above the list.
- **Required interactions**: sidebar collapse/expand, modal open/close, form submit validation, success/failure Toast (top-right slide-in, auto-dismiss after 3s, using the semantic colors). Buttons must have `:hover` and `:active` states; rows support click highlight.
- **Empty state**: show a placeholder icon + "暂无数据" when there are no rows.
- **Responsive floor**: at 1366px the table supports horizontal scroll; optimized for 1440px+, PC-first (do not force mobile adaptation).
- **Layout default**: when the user does not specify a layout, output the three-in-one layout — stat cards row (4) + filter toolbar + data table + create/edit modal. If the user specifies a layout, follow it exactly.
- **CDN**: reference Font Awesome 6.5.1+ (recommended `cdn.jsdelivr.net`) and the system font stack. Alpine.js or Tailwind Play CDN are allowed to improve interaction robustness but are optional.

## References

- `references/design-system.md` — full color system, typography scale, layout architecture, spacing tokens, data/placeholder rules, output format, execution principles.
- `references/components.md` — per-component spec (stat card, filter bar, table, pagination, form modal, danger confirm, skeleton, toast, empty state) with reusable HTML snippets.
- `assets/template.html` — runnable single-file scaffold implementing the whole shell and components. Copy and fill per scenario.
