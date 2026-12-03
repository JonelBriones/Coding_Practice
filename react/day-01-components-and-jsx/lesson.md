# React Day 1: Components and JSX (TypeScript)

## Lesson

A React app is built from **components**. A component is a TypeScript function that returns what should show on the screen.

```tsx
function Greeting() {
  return <h1>Hello, Jonel!</h1>;
}
```

That HTML-looking syntax is **JSX**. In TypeScript, component files end in `.tsx`. It looks like HTML but a few things differ:
- Use `className` instead of `class`.
- A component must return **one** parent element. Wrap siblings in a `<div>` or a fragment `<>...</>`.
- Put any TypeScript/JavaScript expression inside `{ }`: `<p>2 + 2 = {2 + 2}</p>`.
- Component names start with a capital letter (`Greeting`, not `greeting`).

### Using components inside other components
```tsx
function App() {
  return (
    <main>
      <Greeting />
      <Greeting />
    </main>
  );
}
```

### Showing a list
Use `.map()` to turn an array into elements. Each item needs a unique `key`.
```tsx
const fruits: string[] = ["apple", "banana", "cherry"];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit) => (
        <li key={fruit}>{fruit}</li>
      ))}
    </ul>
  );
}
```

### Typing data with `type`
Describe the shape of your objects once, and TypeScript will catch typos and missing fields.
```tsx
type Fruit = {
  name: string;
  color: string;
};

const fruits: Fruit[] = [
  { name: "apple", color: "red" },
  { name: "banana", color: "yellow" },
];
```

### Set up a project
From inside this day's folder:
```
npm create vite@latest app -- --template react-ts
cd app
npm install
npm run dev
```
Then edit `src/App.tsx`. Put each component in its own file, like `src/ProfileCard.tsx`.

## Problem 1 (warm-up): Profile Card
Build a `ProfileCard` component that shows:
- Your name in an `<h2>`
- A one-line bio in a `<p>`
- A list of 3 hobbies, built from a `string[]` array with `.map()`

Render it from `App`.

## Problem 2: Weekly Schedule
Make a `DayTask` type and an array of 7 objects, one for each day:
```ts
type DayTask = {
  day: string;
  task: string;
};

const week: DayTask[] = [
  { day: "Monday", task: "C++ practice" },
  { day: "Tuesday", task: "React practice" },
  // ...
];
```
Build a `Schedule` component that shows a table with one row per day.

- Build the rows with `.map()`, using `day` as the `key`.
- Add a heading that shows how many days have a task (a non-empty `task`), computed inside `{ }`.

**Stretch:** change `day: string` to a union type, `"Monday" | "Tuesday" | ...`, and see what error TypeScript gives for a typo like `"Munday"`. Also give weekend rows a different background color using a `className` chosen with a ternary (`day === "Saturday" ? "weekend" : ""`).
