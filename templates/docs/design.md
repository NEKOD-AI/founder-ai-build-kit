# Design direction

> The AI reads this before any UI work. Without it, every new screen reflects the AI's assumptions instead of your choices.

## Principles

- <Calm and clear: one main action per screen.>
- <Plain language, no jargon.>

## Colours

| Name | Value | Use |
|---|---|---|
| Primary | <#3B3BF5> | Main buttons, links |
| Text | <#15133A> | Body text |
| Background | <#F4F5FB> | Page background |
| Danger | <#D92D20> | Errors, destructive actions |

## Typography

- Headings: <font, weights, sizes>
- Body: <font, size, line height>

## Spacing and layout

- Base unit: <8px>. Use multiples only.
- Max content width: <1200px>.

## Components

- Use the components in `<src/components/ui/>` before creating new ones.
- Buttons: <primary, secondary, danger; sizes>
- Forms: <label above field, error under field>
- Empty states: <always explain what to do next>

## Tone of voice in the interface

- <Short sentences. Say what happened and what to do.>
- Error message pattern: <"We couldn't save your changes. Try again, or contact support.">

## Accessibility

- Text contrast at least 4.5:1. Every input has a label. Everything works with the keyboard.
