# Sixfold

A snowflake grower. It starts from one frozen cell on a hexagonal grid and grows an ice crystal using Clifford Reiter's cellular automaton for snow crystal growth (2005).

Open `index.html` in a browser. There is no build step and no dependencies beyond two web fonts.

## What it does

- **Grow another** starts a new flake. Each has a number, and the same number always grows the same flake.
- **Weather drift** varies the vapor supply and diffusion while the flake grows, the way conditions change for a real flake as it falls.
- With drift off, three sliders control the model directly: humidity (β), vapor supply (γ) and diffusion (α).
- **Keep this flake** saves a finished flake to a small gallery in your browser.
- Three color palettes, pause and resume, and a `#flake-123456` link for any flake.

## The model

Every cell holds an amount of water. A cell is ice once it reaches 1. Cells that are ice or touch ice are receptive: they hold on to their water and gain γ each step. Water in all other cells diffuses to its six neighbors at rate α. The outer edge is held at the background humidity β.
