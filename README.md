# React Color Picker

A simple React color picker app built with Vite. Users can choose a color with the browser color input and instantly see the selected color applied to the preview box.

## Features

- Live color preview
- Hex color value display
- Fast updates with React state
- Clean beginner-friendly component structure

## React Concepts Used

### `useState()`

The app uses `useState()` to store the currently selected color:

```jsx
const [color, setColor] = useState("#FFFFFF");
```

We use `useState()` because the selected color changes over time. When `setColor()` updates the state, React re-renders the component and shows the new color in the preview area.

### `onChange` Event Handler

The color input uses the `onChange` event handler:

```jsx
<input type="color" value={color} onChange={handleColorChange} />
```

We use `onChange` so the app can respond immediately whenever the user picks a new color.

### Why `event` Is Used as a Parameter

The handler is written like this:

```jsx
function handleColorChange(event) {
  setColor(event.target.value);
}
```

We use `event` as a parameter because React passes the event object to the function automatically when `onChange` runs. This event object gives access to the input that triggered the change. `event.target.value` tells us the newly selected color, so we can store it in state with `setColor()`.

## How It Works

1. The component starts with a default color of `#FFFFFF`.
2. The user selects a new color from the color input.
3. `onChange` calls `handleColorChange(event)`.
4. The function reads `event.target.value`.
5. `setColor()` updates the state and React refreshes the UI.

## Project Structure

```text
src/
  App.jsx
  ColorPicker.jsx
  index.css
```

## Getting Started

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

## Tech Stack

- React
- Vite
- JavaScript
- CSS
