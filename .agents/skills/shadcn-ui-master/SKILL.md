---
name: shadcn-ui-master
description: Use this skill to ensure consistent implementation of Shadcn UI components, accessibility patterns, and Tailwind CSS best practices.
---

# Shadcn UI Master Skill

This skill guides the standardization of visual components and accessibility using Tailwind CSS and Radix UI primitives.

## When to Use
- When adding new UI components to the project.
- When refactoring existing components for better accessibility (ARIA).
- When implementing complex layouts with Tailwind CSS.
- When ensuring consistent theming and design system adherence.

## Code Principles
1. **Utility-First**: Use Tailwind classes for all styling.
2. **Accessibility (A11y)**: Follow Radix UI patterns for keyboard navigation and screen readers.
3. **Merge Logic**: Always use the `cn()` utility for merging classes.
4. **Theming**: Use CSS variables for colors and spacing to support dark mode.

## Workflow
1. **Selection**: Choose the appropriate Shadcn component.
2. **Installation**: `npx shadcn@latest add <component>`.
3. **Customization**: Apply project-specific styles using Tailwind.
4. **Validation**: Check for accessibility and responsive behavior.

---
For component-specific details, see the official [Shadcn UI Documentation](https://ui.shadcn.com).
