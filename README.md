# xTalk Classic Icons

182 icons in the spirit of the HyperCard era, redrawn as vector art for today's
screens: an homage to the xTalk of 1987, for xTalk stacks now.

![All the icons, with their numbers and names](preview.png)

They are numbered as HyperCard's built-in icons were, so a stack that asks for
icon 1011 finds a home. Each is an original drawing; none of HyperCard's own
pictures are here. [libreXTalk](https://github.com/OpenXTalk-org/LibreXTalk)
builds them in.

## Files

`icons/` has one SVG an icon, named `<number> - <name>.svg`, 32 by 32.
`icons/names.tsv` has the names that can't be file names, as those with a `?`.

## Changing or adding one

- Use only pure black (`#000`) and pure white (`#fff`). libreXTalk is to draw
  such icons in an object's own colors, so that they also suit dark mode.
- Put a white shape behind line art that should not be see-through.
- Leave out pictures inside the SVG, above all one you traced from.
- Draw your own: no icons copied from HyperCard or another program.

## License

MIT or Apache-2.0, as you prefer: see `LICENSE` and `LICENSE-APACHE`.
HyperCard is a trademark of Apple Inc. This project isn't connected with Apple.
