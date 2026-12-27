# Design

**Idea:** counting rods. Homeschool families use colored rods to "make 10". Every row here is a train 10 units long: a colored rod with the tool's name, plus a real picture of the tool that fills the remaining units. Rods get longer down the page, from a single word to a day out.

**Scene:** a tablet or laptop on a kitchen table in daylight, so the page is light.

| Role | Value |
|---|---|
| Table (page) | `#e8f0f5` |
| Ink / soft ink | `#182430` / `#41525f` |
| Purple, 4 units | `#5a2ca0`, white text |
| Yellow, 5 units | `#ffd02e`, ink text |
| Green, 6 units | `#0b5f3e`, white text |
| Black, 7 units | `#1c1c20`, white text, light notches |
| Brown, 8 units | `#7d431d`, white text |
| Orange, 10 units | `#ff8b2b`, ink text |

- **Type:** Nunito only, self hosted. 900 for names, 650 for sentences.
- **Shape:** 6px corners on the outside of a train, square where rod meets picture. Notches on the bottom edge mark the units.
- **Motion:** rod and picture slide together once on load. Rows lift 3px on hover and press in on tap. Nothing moves when reduced motion is on.
- **Phones:** the picture sits under its rod.

**Do not:** use white cards in a grid, labels above headings, cream with a serif, drop shadows, emoji as icons, or stock photos. Pictures are always the real tool.
