# Steam-Inspired itch.io Profile Theme 🎮

A custom, clean, and responsive Steam-client-inspired theme built for my itch.io profile page. Since itch.io doesn't allow direct external stylesheet linking due to CORS policies, this repository serves as the single source of truth (SSOT) and backup for my profile's layout and styling.

## 🚀 Live Preview

Check out the theme in action here: [gourangadas.itch.io](https://gourangadas.itch.io)

## 🛠️ Features

- **Steam Aesthetics:** Uses Steam's classic dark-blue/grey color palette (`#1b2838`, `#213d57`) and typography (`Motiva Sans`).
- **Sticky Header:** Translucent header with `backdrop-filter` for a modern, blurred glass effect.
- **Custom Linkbar:** Responsive profile links styled as Steam-like buttons.
- **Responsive Design:** Hidden empty game columns on mobile devices (`max-width: 480px`) to maximize readability.
- **Anti-Distraction:** Disabled text selection (`user-select: none`) across the profile for a native app feel.

## 📂 File Structure

- `style.css`: Contains all custom CSS overrides for itch.io's elements (header, wrapper, profile column, game cells, and footer).
- `layout.html`: The HTML layout used inside the itch.io custom text widget/profile description.

## 🔧 How to Apply/Update

1. **HTML:** Copy the contents of `layout.html` and paste it into your itch.io profile description box (ensure HTML mode is enabled).
2. **CSS:** Copy the contents of `style.css` and paste it into the **Edit Theme > CSS** sidebar on itch.io.

---

_Maintained by [Gouranga Das Samrat](https://github.com/gourangadassamrat)_
