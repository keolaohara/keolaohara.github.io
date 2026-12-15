---
layout: essay
type: essay
title: "Why “Age Incorrect” Is Hard to Debug"
date: 2026-09-17
published: true
labels:
  - Python
  - Testing
  - Stack Overflow
---

If a test tells me “age incorrect,” I know it failed. I still have no idea whether the answer was off by one year or thirty. That gap is what caught my attention in a Stack Overflow question about Python’s `unittest` library.

## Give the reader the failing case

The developer expected an age of 42 and got 39. They wanted the test to display both numbers alongside their own message. Here’s a simplified version of the problem inside a Python test method.

```python
age = 39
self.assertTrue(age == 42, "age incorrect")
```

By the time `assertTrue` runs, Python has already evaluated the comparison. The method receives `False`. It has no way to recover the two numbers from that value.

One answer suggested passing both values directly to the assertion.

```python
self.assertEqual(age, 42, "age incorrect")
```

Now the test framework can show the two values and the custom message together. What made the question easy to answer was the developer’s description of exactly what was missing from the output.

## What I would put in a help request

Another question I read included Python code and asked what was wrong with it. The people replying had to ask for the error message and the intended result. That exchange reminded me how much context stays in my head when I’ve spent an hour on a bug.

Eric S. Raymond and Rick Moen make a similar point in *How To Ask Questions The Smart Way*. Before I post, I try to include the smallest example I can, what I expected, what actually happened, and what I’ve already tried.

For the age test, I’d end with one question. How do I keep my custom message and see both values when the comparison fails? Even someone who has never seen the rest of my program can answer that.

*I used AI to help revise and organize this essay.*
