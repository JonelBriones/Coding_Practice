# React Day 2: Props (TypeScript)

Builds on Day 1: you made components and rendered lists with `.map()`. Today you'll make components **reusable** by passing data into them with **props**.

## Lesson

### What are props?
Props are inputs to a component, like arguments to a function. The parent decides the values, and the child displays them.

```tsx
type GreetingProps = {
  name: string;
};

function Greeting({ name }: GreetingProps) {
  return <h1>Hello, {name}!</h1>;
}

function App() {
  return (
    <>
      <Greeting name="Jonel" />
      <Greeting name="Ada" />
    </>
  );
}
```
`{ name }` in the parameter list is **destructuring**. It pulls `name` out of the props object.

### TypeScript makes props safe
Because of `GreetingProps`, TypeScript will show an error if you:
- forget the prop: `<Greeting />` gives *Property 'name' is missing*
- pass the wrong type: `<Greeting name={42} />`

### Optional props and defaults
Add `?` to make a prop optional, then give it a default value:
```tsx
type BadgeProps = {
  label: string;
  color?: string;
};

function Badge({ label, color = "gray" }: BadgeProps) {
  return <span style={{ backgroundColor: color }}>{label}</span>;
}
```

### Passing objects, arrays, and numbers
Anything that isn't a plain string goes inside `{ }`:
```tsx
<Stats count={3} tags={["c++", "react"]} active={true} />
```

### The `children` prop
Whatever you put *between* a component's tags arrives as `children`:
```tsx
import type { ReactNode } from "react";

type CardProps = {
  title: string;
  children: ReactNode;
};

function Card({ title, children }: CardProps) {
  return (
    <section className="card">
      <h2>{title}</h2>
      {children}
    </section>
  );
}

<Card title="About">
  <p>Anything here becomes children.</p>
</Card>
```

### Props are read-only
A component must never change its own props. Changing data over time is what **state** is for, and that's Day 3.

### Set up
From inside this day's folder:
```
npm create vite@latest app -- --template react-ts
cd app
npm install
npm run dev
```

## Problem 1 (warm-up): Reusable Profile Card
Rewrite Day 1's `ProfileCard` so it takes props instead of hard-coded values:
```tsx
type ProfileCardProps = {
  name: string;
  bio: string;
  hobbies: string[];
};
```
Render **three** different people's cards from `App` using one component.

## Problem 2: Product Grid
Make a `Product` type and an array of at least 6 products:
```ts
type Product = {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
};
```
Build two components:
- `ProductCard`: takes a single `product: Product` prop and shows the name, the price formatted like `$12.99`, and "Out of stock" if `inStock` is false.
- `ProductGrid`: takes `products: Product[]` and renders a `ProductCard` for each one, using `id` as the `key`.

Hint: `price.toFixed(2)` gives you two decimal places.

**Stretch:** add an optional `onSale?: boolean` prop to `ProductCard`. When it's true, show a `Badge` component (from the lesson) that says "Sale" and display the price 20% off.
