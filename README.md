# Simple Calorie Tracker

A clean, fast, fully self-contained calorie tracking website that runs directly in your browser. No sign-ups, no servers, no installs.

## Features

- **Daily logging** — Add food with name, calories, and quantity
- **Smart totals** — Running total + beautiful progress bar toward your goal
- **Date navigation** — Easily switch between days (prev/next or date picker)
- **Quick-add chips** — 10 common foods ready to log in one tap
- **Inline editing** — Click the pencil icon on any entry to edit
- **Daily goal** — Editable goal (default 2000 kcal) with visual status
- **History view** — See your last 8 logged days with averages
- **Dark mode** — Automatic + manual toggle (remembers preference)
- **Fully offline** — Everything saved locally in your browser via localStorage
- **Keyboard friendly** — Press `/` to quickly add food

## Getting Started

1. Open the `calorie-tracker` folder
2. Double-click `index.html`
3. Start logging food!

Or launch from terminal / PowerShell:

```powershell
# Inside the calorie-tracker folder
start index.html
```

## How to Use

### Logging Food
- Type the food name
- Enter calories (for one serving)
- Adjust quantity if needed (default = 1)
- Hit **Add** or press **Enter**

### Quick Add
Click any of the preset chips (Banana, Chicken, Coffee, etc.) to instantly log them.

### Editing & Deleting
Hover over any logged item → click the **pencil** to edit or the **×** to delete.

### Changing Days
Use the arrow buttons, the date picker, or the "Today" button to navigate days. History cards at the bottom are also clickable.

### Setting Your Goal
Click the big goal number at the top and type a new target (e.g. 1800 or 2500).

## Data & Privacy

- All data lives only in your browser's localStorage
- Nothing is sent anywhere
- To reset everything: open DevTools → Application → Storage → Clear site data

## Customization

Want to change the defaults?
- Edit the `QUICK_FOODS` array in `index.html`
- Change the default goal in `loadState()`
- Colors use Tailwind's emerald palette (easy to swap)

## Browser Support

Works great in Chrome, Edge, Firefox, and Safari (desktop + mobile).

## Tips

- Press the `/` key anywhere to instantly focus the food name field
- Quantity supports decimals (e.g. 0.5 for half an avocado)
- The progress bar turns orange/red when you go over your goal

---

Built to be simple, fast, and delightful. Enjoy hitting your targets! 🔥

Made with vanilla HTML + Tailwind + Font Awesome.