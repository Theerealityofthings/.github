# Thee Reality of Things

> *From the only decision, there's an unavoidable direction towards associating a clear reflection, which can be called forward.*

**A work in progress.** This is where we keep the plans for a startup we hope to build. Nothing here is for sale, and none of the hardware has been built yet. What exists today is designs, code, measurements and test results.

| [Tetra](https://github.com/Theerealityofthings/Tetra), a keyboard | Troter, a layout generator | [Simul](https://github.com/Theerealityofthings/simul), smart glasses |
|---|---|---|
| ![Design render of the Tetra keyboard](https://raw.githubusercontent.com/Theerealityofthings/.github/main/profile/images/tetra-design-top.png) | ![The keys Troter is arranging letters on](https://raw.githubusercontent.com/Theerealityofthings/.github/main/profile/images/key-plan.png) | ![Design render of the Simul frame](https://raw.githubusercontent.com/Theerealityofthings/.github/main/profile/images/simul-front-angle.png) |
| A split keyboard with four-sided keys and magnetic switches | A program that works out where the letters should go, meant for any keyboard and any language | Glasses that would be a small Linux computer |
| Circuit boards and case designed. Being redrawn for a new key plan | Works for one keyboard and English so far. Its first layout is being searched for, and will be shared when it's ready | First 3D design and parts list |

The pictures are computer renders and drawings, not photos.

## The idea

We'd like tools that ask less of your body: hands apart, eyes relaxed, fingers moving as little as possible. Each project should be useful by itself, and together they are meant to become one system.

```mermaid
flowchart LR
  T["Troter<br/>layout generator"] -->|makes its layout| K["Tetra<br/>split keyboard"]
  K -->|"one planned cable:<br/>typing, app windows, power"| S["Simul<br/>smart glasses"]
  S -->|"look at something,<br/>click with a thumb key"| K
  M["The mount<br/>desk arms or thigh straps"] --- K
```

- [Roadmap](https://github.com/Theerealityofthings/.github/blob/main/ROADMAP.md): everything we still want to do
- [History](https://github.com/Theerealityofthings/.github/blob/main/HISTORY.md): what we tried, and what we changed our minds about

The design work, code and analysis are done by Yves Glavtcheff with help from Claude, an AI model by Anthropic.
