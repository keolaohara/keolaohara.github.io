---
layout: essay
type: essay
title: "What TypeScript Can Tell Me About Lunch"
date: 2026-09-16
published: true
labels:
  - TypeScript
  - Java
  - C++
---

When I started learning TypeScript, I already knew how to write a loop in Java and C++. The interesting question for me was when I could leave the loop out. Take a problem I run into between classes. If I have ten dollars for lunch, which meals can I afford?

## Giving a price a type

Here’s a small example with two made-up menu items. I want to compare prices, so I store the amount as a number and leave the dollar sign for the screen.

```typescript
type Meal = { name: string; price: number };

const menu: Meal[] = [
  { name: "Veggie wrap", price: 8 },
  { name: "Rice bowl", price: 10 }
];

const budget = 10;
const affordable = menu.filter(meal => meal.price <= budget);
```

I gave the menu an explicit type. TypeScript can infer the rest. It knows that each item passed to the filter is a meal and that the result is an array of meals. If I type `"$8"` into the first price field, the type checker points me back to the entry that needs attention.

## The ten-dollar test

In a loop, I would create an empty list, visit each item, and add the ones I could afford. With `filter`, I can focus on a single decision. Does this meal belong in the result?

The rice bowl is the example I care about most. It costs exactly what I have. Changing `<=` to `<` drops it from the list, and TypeScript accepts either version. Both comparisons produce a Boolean value.

That small difference changed how I think about learning a language. I used to start by translating a familiar loop into the new syntax. Now I also look for a way to express the decision directly and choose an example that tells me whether I got it right.

*I used AI to help revise and organize this essay.*
