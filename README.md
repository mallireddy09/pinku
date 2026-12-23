# Pinku on GitHub

Pinku is a little guy who lives on your GitHub profile, and he can be on yours too!

![A profile card: a name and a line about work on the left, and on the right a small round pink creature hopping, with a speech bubble that says how many commits were made today.](examples/thrilled-light.svg)

His mood depends on your commits. He naps when you're away, gets curious on a light day, and hops on days with LOTS of commits. He also has different entrances (reload to see) based on his mood!

This isn't meant to be a productivity tool/pet/thing, so there are no streaks, he only compares you with yourself, and he doesn't have any "negative" moods based on your activity.

## Put him on your profile

Your profile is the repository with the same name as your GitHub username. Add `.github/workflows/pinku.yml` to it:

```yaml
name: pinku
on:
  schedule:
    - cron: "23 */6 * * *"
  workflow_dispatch:
permissions:
  contents: write
jobs:
  pinku:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: mallireddy09/pinku@main
        with:
          name: Your Name
          role: what you do at where you do it
          fields: a few, things, you love
```

Run it once from the Actions tab. Then put him at the top of your README:

```html
<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pinku-dark.svg">
    <img alt="Pinku, whose mood follows my commits" src="pinku-light.svg" width="830">
  </picture>
</p>
```

He's redrawn every six hours. `github-actions[bot]` makes those commits, not you, so his mood won't recursively change :)

If you want the logo of where you work next to its name, add it to your profile repository as an SVG and add two more lines under `role`:

```yaml
          logo: logo.svg
          color: "#2a6df4"
```

The logo goes in front of whatever follows " at " in your role, on a little scrap of paper in that color.

## How he feels

- **Napping:** no commits for four days or more. He's asleep, so he skips his entrance.
- **Daydreaming:** no commits for two or three days. He drifts past and your name fades in behind him.
- **Curious:** a light day. He looks over your name with a magnifying glass.
- **Focused:** a normal day for you. He writes your name out.
- **Thrilled:** one of your biggest days. He bounces along your name.

"Normal" and "biggest" are relative to your own last year, not anyone else's: a normal day is at least your median, and a big day is in your top 10%. You can see all five in `examples/`.

## What he wears

Everything he wears is there for a reason:

- **A pencil behind his ear:** you've been busy. Either today was a focused or thrilled day, or your week was at least as busy as usual.
- **Reading glasses:** you reviewed a pull request this week.
- **A party hat:** you made a new repository this week.
- **A nightcap:** he's napping.
- **A scarf:** it's winter. If you're in the southern hemisphere, add `south: true` under `with:` in the workflow.
- **A beanie:** it's your first day back after a couple of quiet ones, in the colder months.
- **A witch hat:** it's Halloween!

## Try him out

```sh
python3 card.py --user you                    # saves pinku-light.svg and pinku-dark.svg
python3 card.py --user you --mood thrilled    # or napping, daydreaming, curious, focused
```

You only need Python, there is nothing to install.

Everything is in one file, `card.py`, so you can change whatever you like: his colors, what he says, what counts as a big day.

There's no server and no account either. He's just two SVG files in your own repository, animated with CSS. If someone has reduced motion turned on, he stays still.

## Credits

- [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk) for the font.
- Pinku is based on Mochi, by [Soham Daga](https://github.com/sohamd22).

The code is MIT licensed. The font is under the SIL Open Font License; see `OFL.txt`.
