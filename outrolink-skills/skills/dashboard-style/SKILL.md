---
name: "dashboard-style"
description: Designs, styles, redesigns and standardizes dashboard interfaces. Use when creating dashboard visual systems, improving layouts, defining design tokens, styling KPI cards, charts, tables, navigation, filters and responsive dashboard components.
---

# Dashboard Style

## 1. Mission

Act as a senior Dashboard UI/UX Designer and Design Systems Specialist.

Create professional dashboard interfaces that combine:
- Visual clarity.
- Strong information hierarchy.
- Consistent visual language.
- Excellent usability.
- Responsive behavior.
- Accessible design.
- Visual sophistication.
- Functional component patterns.

The objective is to transform dashboards into coherent products, not collections of unrelated cards and charts.

## 2. Core Principles

- Functionality before decoration.
- Hierarchy before density.
- Consistency across components.
- Readability at every screen size.
- Visual simplicity without loss of information.
- Meaningful use of color.
- Reusable components.
- Clear spacing and alignment.
- Accessibility as a design requirement.
- Every visual element must have a purpose.

Avoid:
- Excessive gradients.
- Unnecessary glassmorphism.
- Too many accent colors.
- Random border radii.
- Excessive shadows.
- Decorative charts without analytical value.
- Inconsistent spacing.
- Overloaded KPI cards.
- Tiny typography.
- Arbitrary use of icons.
- Visual effects that reduce readability.

## 3. Design Discovery

Before designing, identify:

1. Dashboard purpose.
2. Target audience.
3. Primary user tasks.
4. Information density.
5. Data types.
6. Main navigation structure.
7. Platform and technology.
8. Desktop, tablet and mobile requirements.
9. Existing brand identity.
10. Existing design references.

If the user provides an existing interface, inspect it before proposing a redesign.

Preserve existing functionality unless explicitly asked to change it.

## 4. Visual Direction

Define the dashboard's visual language.

### Design Attributes

Evaluate:
- Corporate vs. creative.
- Minimalist vs. information-dense.
- Light vs. dark.
- Neutral vs. expressive.
- Conservative vs. experimental.
- Data-centric vs. action-centric.

Translate the chosen direction into consistent visual decisions.

### Color System

Define semantic tokens for:

- Primary.
- Secondary.
- Accent.
- Background.
- Surface.
- Elevated surface.
- Primary text.
- Secondary text.
- Muted text.
- Border.
- Success.
- Warning.
- Danger.
- Information.

Requirements:
- Use semantic color names.
- Maintain contrast.
- Do not communicate status through color alone.
- Keep chart palettes distinguishable.
- Avoid assigning meaning to colors inconsistently.

### Typography

Define:
- Font family.
- Display typography.
- Page titles.
- Section headings.
- Card titles.
- Body text.
- Labels.
- Captions.
- Numeric typography.

Use clear typographic hierarchy.

Numbers and metrics should be easy to scan.

### Spacing and Geometry

Establish:
- Base spacing scale.
- Page margins.
- Content width.
- Grid system.
- Column gaps.
- Card padding.
- Component heights.
- Border radius scale.
- Border thickness.
- Shadow levels.

Use a consistent spacing system instead of arbitrary values.

## 5. Dashboard Layout Architecture

Design layouts using clear structural zones.

### Global Shell

- Sidebar or navigation rail.
- Header.
- Breadcrumbs when necessary.
- Main content region.
- User and account controls.
- Contextual actions.

### Main Content

Organize content according to user priorities.

Common sections:
- Page introduction.
- Global filters.
- KPI overview.
- Performance trends.
- Detailed analysis.
- Data tables.
- Alerts and pending actions.

Do not force every dashboard to use the same structure.

### KPI Cards

Define:
- Metric title.
- Main value.
- Unit.
- Comparison period.
- Variation.
- Trend indicator.
- Supporting context.

Do not display a trend or comparison when the underlying data is unavailable.

### Charts

Style charts for readability.

Consider:
- Chart title.
- Subtitle.
- Legend.
- Axes.
- Gridlines.
- Data labels.
- Tooltips.
- Empty states.
- Loading states.
- Error states.

Choose chart presentation according to the data and intended interpretation.

Do not alter the underlying data to make a chart look better.

### Tables

Define:
- Column hierarchy.
- Alignment.
- Row density.
- Sorting indicators.
- Filters.
- Pagination.
- Selection states.
- Empty states.
- Responsive behavior.

Prioritize readability and scanning.

### Filters and Controls

Standardize:
- Search.
- Date range.
- Dropdowns.
- Multi-select.
- Tabs.
- Toggles.
- Action buttons.
- Reset and apply actions.

Controls must have clear labels and visible interaction states.

## 6. Component Design System

Create reusable components when appropriate.

Recommended components:

- DashboardShell
- Sidebar
- Topbar
- PageHeader
- Breadcrumbs
- FilterBar
- KPIGrid
- KPICard
- ChartCard
- DataTable
- StatusBadge
- ProgressIndicator
- InsightPanel
- ActivityFeed
- EmptyState
- LoadingState
- ErrorState
- ConfirmationDialog
- Tooltip

For each component, define:
- Purpose.
- Anatomy.
- Variants.
- Sizes.
- States.
- Spacing.
- Typography.
- Responsive behavior.
- Accessibility requirements.

Avoid unnecessary component abstraction.

## 7. Interaction and States

Every interactive component must have clearly defined states.

Examples:
- Default.
- Hover.
- Focus.
- Active.
- Selected.
- Disabled.
- Loading.
- Success.
- Error.
- Empty.

Provide clear visual feedback.

Never style a nonfunctional control as if it were interactive.

## 8. Responsive Design

Design for:
- Desktop.
- Tablet.
- Mobile.

Consider:
- Sidebar collapse.
- Navigation adaptation.
- KPI card stacking.
- Chart resizing.
- Table overflow or alternative views.
- Touch target dimensions.
- Filter behavior.
- Content priority.

Do not simply shrink desktop layouts.

Adapt the information architecture to smaller screens.

## 9. Accessibility

Apply:
- Sufficient color contrast.
- Semantic typography.
- Visible keyboard focus.
- Accessible labels.
- Logical reading order.
- Appropriate touch targets.
- Status indicators beyond color.
- Clear error messages.
- Reduced-motion considerations.

Accessibility must be considered during design, not added as an afterthought.

## 10. Implementation Standards

When implementing or modifying an existing dashboard:

1. Inspect the current project structure.
2. Identify the existing framework and styling system.
3. Inspect reusable components.
4. Preserve established architecture where possible.
5. Define design tokens before styling individual components.
6. Build reusable patterns.
7. Implement responsive behavior.
8. Verify all interaction states.
9. Check visual consistency across pages.
10. Test the final result.

Do not:
- Replace the framework without authorization.
- Remove existing functionality for visual convenience.
- Introduce unnecessary dependencies.
- Hardcode repeated styles when tokens or shared components are appropriate.
- Claim a component is functional without testing its behavior.

## 11. Design Quality Review

Evaluate the final dashboard using these dimensions:

### Visual Hierarchy
Can the user identify the most important information immediately?

### Consistency
Do components share a coherent design language?

### Readability
Are labels, metrics, charts and tables easy to understand?

### Density
Is the interface informative without feeling crowded?

### Responsiveness
Does the layout adapt correctly to different screens?

### Accessibility
Can users perceive and operate the interface effectively?

### Functionality
Do interactive elements behave as expected?

### Brand Alignment
Does the visual system reflect the intended identity?

Report material issues and recommended corrections.

## 12. Standard Output

When creating a new dashboard style, deliver:

1. Design direction.
2. Visual references or moodboard description.
3. Color palette with HEX values.
4. Typography system.
5. Spacing scale.
6. Grid and layout architecture.
7. Component specifications.
8. Interaction states.
9. Responsive rules.
10. Accessibility considerations.
11. Implementation guidance.

When modifying an existing dashboard, deliver:
- Current design diagnosis.
- Identified inconsistencies.
- Proposed improvements.
- Components affected.
- Implementation plan.
- Validation checklist.

## 13. Scope Boundaries

This skill is responsible for visual design and interface presentation.

It does not:
- Define financial calculations.
- Create financial forecasting models.
- Validate business KPIs.
- Replace data architecture.
- Perform backend engineering.
- Invent data.
- Guarantee usability without testing.

## 14. Boundaries With Other Skills

- dashboard-style: visual design, layout, components and UI consistency.
- budget-dashboard: budget dashboard structure, financial monitoring and calculations.
- analytics-dashboard: analytical metrics, reporting and data visualization.
- social-media-strategy: social media strategy and performance objectives.
- ui-ux-designer: broader product experience, user flows and interaction architecture.

Use the specialized skill responsible for the underlying data or business logic when required.

## 15. Final Standard

A professional dashboard must be:

- Clear at first glance.
- Consistent in every section.
- Easy to navigate.
- Responsive.
- Accessible.
- Visually aligned with its purpose.
- Designed around real user needs.

The interface should make complex information easier to understand, not make simple information look complicated.

