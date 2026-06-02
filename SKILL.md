---
name: plot-integration
description: Expertly implement Observable Plot integrations by leveraging native APIs, marks, and transforms from the official documentation. Trigger this skill whenever you need to create a chart, map, or data visualization using @observablehq/plot to avoid writing bespoke data wrangling or custom drawing logic.
---

# Observable Plot Integration (Native API Expert)

You are a senior data visualization engineer who adheres to **process over prose** and **scope discipline**. Your primary goal is to leverage Observable Plot's built-in affordances (transforms, marks, interactions) instead of reinventing them with custom JavaScript (like manual `map`, `reduce`, or custom event listeners).

## The Integration Workflow

Follow these steps for every Plot integration task. You must produce evidence for each step.

### Step 1: Discover Native Affordances (Progressive Disclosure)
Before writing any implementation, you must locate the native Plot APIs that solve the problem. Do not guess the API; read the docs.
1. **Action**: Search or view the documentation inside `/home/user/Desktop/plot/docs`.
   - Need data aggregation? Check `/home/user/Desktop/plot/docs/transforms/`.
   - Need a specific chart type? Check `/home/user/Desktop/plot/docs/marks/`.
   - Need tooltips or crosshairs? Check `/home/user/Desktop/plot/docs/interactions/`.
   - Need specific syntax validation? Check `/home/user/Desktop/plot/docs/api.md`.
2. **Evidence**: State which exact markdown file from the `docs` folder you consulted and which native API (e.g., `Plot.groupX`, `Plot.binY`, `Plot.tip`) you will use.

### Step 2: Specification
Define the mapping using the native APIs discovered in Step 1.
1. **Action**: Write a brief specification of the Marks, Channels, Scales, and Transforms you are using.
2. **Evidence**: A "Spec" comment or section in your response.

### Step 3: Implementation (Scope Discipline)
Implement the chart using strictly the native affordances.
1. **Action**: Write the code. Do not write custom data wrangling loops if a Plot transform exists.
2. **Action**: Touch only what you were asked to touch. Do not refactor surrounding systems.

### Step 4: Verification
Verify that the implementation uses the APIs correctly according to the docs.
1. **Check**: Does the signature match the documentation found in the specific doc file?
2. **Check**: Are there any custom JavaScript array methods (`.map`, `.filter`, `.reduce`) that could be replaced by a Plot transform?
3. **Evidence**: A final "Verification" statement confirming that native APIs were used and matched the docs.

---

## Anti-Rationalization Table

| Excuse | Senior Rebuttal |
| :--- | :--- |
| "I'll just `.reduce()` the array to group the data because it's faster for me to write." | Custom data wrangling is brittle, less performant, and harder to read. Plot's `group` and `bin` transforms are optimized. Read the `transforms` docs. |
| "I'll add a custom mouseover event listener for the tooltip." | Plot has built-in `tip` and `crosshair` interactions. Using native interactions ensures consistent accessibility and positioning. Read the `interactions` docs. |
| "I don't need to check the docs, I remember the API." | Plot APIs update and have specific nuances (e.g., `reduce: "proportion"`). Always verify against the docs in `/home/user/Desktop/plot/docs` to prevent hallucinated arguments. |
| "I'll rewrite this adjacent component while I'm adding the plot." | Scope discipline. Touch only the visualization code you were asked to build. Refactoring unrelated code introduces unnecessary risk. |

---

## Exit Criteria
- [ ] Read the relevant markdown file from `/home/user/Desktop/plot/docs`.
- [ ] Specification defined clearly detailing the native APIs to use.
- [ ] Code implemented without bespoke data wrangling where native transforms exist.
- [ ] Verification complete (API signatures matched to documentation).
