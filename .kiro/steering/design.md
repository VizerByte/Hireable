---
inclusion: fileMatch
fileMatchPattern: "*.html"
---

# Design

**Layout:** one screen, three zones. Top bar holds the Hireability before/after scores and the one-line definition. Left is a light paper-like resume panel with a textarea. Right is a dark Advisor panel. Bottom holds the action buttons. On mobile, stack the panels.

**Colours:** dark app shell (#111827-ish), light paper panel (#f8fafc-ish), one accent colour for improvement (green), one for warnings (amber), one for danger (red). High contrast throughout.

**Typography:** clean sans-serif system stack. Monospace for quoted resume text. Generous line height and spacing.

**Motion:** smooth count-up on the score, subtle card reveal, a small toast when a rule flips (`+15 · Evidence`). Keep animation under 500 ms.

**Accessibility:** visible focus states, labels on all inputs, buttons with clear text, contrast ratio at least 4.5:1.

**Avoid:** emoji, lorem ipsum, fake logos, fake testimonials, gradients everywhere, nested cards, tiny text.

**Never** put the advisor advice inside a chat box. It is a tool, not a chatbot.
