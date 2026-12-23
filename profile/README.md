# Thee Reality of Things

> *From the only decision, there's an unavoidable direction towards associating a clear reflection, which can be called forward.*

**A work in progress.** This is where plans for startups I hope to build are kept. Nothing here is for sale, and none of the hardware has been built yet. What exists today is designs, code, measurements and test results.

| [Tetra](https://github.com/Theerealityofthings/Tetra), a keyboard | [Troter](https://github.com/Theerealityofthings/Troter), a layout generator | [Simul](https://github.com/Theerealityofthings/simul), smart glasses |
|---|---|---|
| ![Design render of the Tetra keyboard](https://raw.githubusercontent.com/Theerealityofthings/.github/main/profile/images/tetra-design-top.png) | ![The keys Troter is arranging letters on](https://raw.githubusercontent.com/Theerealityofthings/.github/main/profile/images/key-plan.png) | ![Design render of the Simul frame](https://raw.githubusercontent.com/Theerealityofthings/.github/main/profile/images/simul-front-angle.png) |
| A split keyboard with four-sided keys and magnetic switches | A program that works out where the letters should go, meant for any keyboard and any language | Glasses that would be a small Linux computer |
| Circuit boards and case designed. Being redrawn for a new key plan | Works for one keyboard and English so far. Still searching for its first finished layout | First 3D design and parts list |

The pictures are computer renders and drawings, not photos.

## The idea

Technology should connect people with the rest of the world, and using it should be good for your health instead of wearing you down. That's what I'd like to build toward.

So these tools are meant to ask less of your body: hands apart, eyes relaxed, fingers moving as little as possible, and in time the freedom to look up, stand up and walk around while you use them. Each project should be useful by itself, and together they are meant to become one system.

That is the goal, not a tested claim. Nothing here has been checked for health effects yet.

```mermaid
flowchart LR
  T["Troter<br/>layout generator"] -->|makes its layout| K["Tetra<br/>split keyboard"]
  K -->|"one planned cable:<br/>typing, app windows, power"| S["Simul<br/>smart glasses"]
  S -->|"look at something,<br/>click with a thumb key"| K
  M["The mount<br/>desk arms or thigh straps"] --- K
```

- [Roadmap](https://github.com/Theerealityofthings/.github/blob/main/ROADMAP.md): everything I still want to do
- [History](https://github.com/Theerealityofthings/.github/blob/main/HISTORY.md): what I tried, and what I changed my mind about

The design work, code and analysis are done by Yves Glavtcheff with help from Claude, an AI model by Anthropic.
