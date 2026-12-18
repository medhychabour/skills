# Skills

Agent skills by [Médhy Chabour](https://github.com/medhychabour), in the [Agent Skills](https://agentskills.io) format. They work with Claude Code, Claude, Cursor, Codex and any agent that reads `SKILL.md`.

| Skill | What it does |
| --- | --- |
| [isometric-drawing](skills/isometric-drawing/SKILL.md) | Draws technical subjects (hardware, devices, boards, machines, infrastructure) as detailed isometric line art in SVG. Every point is computed by a projection kernel. Colours come from your tokens, in light or dark, and there is a flat export for Figma. Parts can follow data. |

## Install

```sh
# Every skill in this repo, into the current project
npx skills add medhychabour/skills

# One skill
npx skills add medhychabour/skills --skill isometric-drawing

# For one agent only, or for all your projects (-g)
npx skills add medhychabour/skills --skill isometric-drawing -a claude-code
npx skills add medhychabour/skills --skill isometric-drawing -g
```

To install from a local checkout, run `npx skills add ./` in the repo root. Then ask your agent for something like *"an isometric drawing of our storage server, with the drives in use highlighted"*.

## isometric-drawing

<table>
<tr>
<td><img src="gallery/miner.png" alt="Isometric air-cooled miner, side cut away to show three hashboards"></td>
<td><img src="gallery/rack.png" alt="Isometric 10-inch homelab rack with a switch, mini PCs, a NAS and a UPS"></td>
</tr>
<tr>
<td><img src="gallery/sbc.png" alt="Isometric single-board computer with a fan heatsink and a 40-pin header"></td>
<td><img src="gallery/keyboard.png" alt="Isometric 75% keyboard with a knob and three keycaps pulled off"></td>
</tr>
<tr>
<td><img src="gallery/miner-dark.png" alt="The miner on a dark surface"></td>
<td><img src="gallery/keyboard-dark.png" alt="The keyboard on a dark surface"></td>
</tr>
</table>

### What is in it

- **A projection kernel** ([`isometric.js`](skills/isometric-drawing/scripts/isometric.js)), with no dependencies. It provides boxes, rounded slabs, tapered keycaps, upright and lying cylinders, open enclosures, parts that rise from a surface, extruded outlines, ports and panels on faces, fans, and a depth sort that stays exact for touching and interlocking parts.
- **Colour roles** ([`paint.js`](skills/isometric-drawing/scripts/paint.js)), computed from three tokens: surface, ink and accent. They cover light and dark schemes, an accent on the parts the data controls, and a ghost state for cutaways. Every element gets plain hex colours, so the SVG renders the same in browsers, Figma, Inkscape and librsvg. `web` mode adds a scoped `<style>` a page can restyle; `flat` mode is for importers.
- **Writers** ([`compose.js`](skills/isometric-drawing/scripts/compose.js)) that turn geometry into SVG: sorted scenes, leaders with halos, label rows that never collide, and text fitted to a face.
- **Checks**: [`lint.mjs`](skills/isometric-drawing/scripts/lint.mjs) catches unscoped ids, uneven strokes, leaking CSS, missing fills, labels that overflow or overlap. [`sheet.mjs`](skills/isometric-drawing/scripts/sheet.mjs) lays every state on one contact sheet and renders it to PNG.
- **Four examples** in [`assets/examples/`](skills/isometric-drawing/assets/examples/), the drawings above, each in a 720 px square and in light or dark.

### Try the examples

```sh
cd skills/isometric-drawing
node assets/examples/miner.mjs boards=3 hashrate=234 > miner.svg
node assets/examples/keyboard.mjs scheme=dark pulled=Q,W,E > keyboard.svg
node scripts/lint.mjs miner.svg keyboard.svg --flat
node scripts/sheet.mjs sheet.svg "miner=miner.svg" "keyboard=keyboard.svg" --png sheet.png
```

### Tests

```sh
node --test skills/isometric-drawing/test/*.test.mjs
```

Node 22 or later. CI runs the tests and lints every example in light and dark.

## License

[MIT](LICENSE)
