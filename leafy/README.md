# 🌿 Leafy — Plant Care App (UI Design)

A cozy, hand-drawn mobile app concept that helps people keep their houseplants happy: what to water today, how each plant is doing, and a little diary of their growth.

**Designer:** Noura Almodaifer  
**Tool:** Figma  
**Type:** Mobile app UI concept (iOS, 390 × 844)

![Leafy screens](images/overview.png)

---

## The idea

Most plant apps feel like spreadsheets. Leafy treats plants like little friends: each one has a name, a face, and a status, so caring for them feels light and fun instead of like a chore.

## Screens

| Home | My plants | Plant details |
| --- | --- | --- |
| ![Home](images/home.png) | ![My plants](images/my-plants.png) | ![Plant details](images/plant-details.png) |
| Today's care at a glance: how many plants are thirsty, a progress bar, and a task list you tick off. | Your whole "jungle" in a grid, with search, filters, and a *Thirsty!* sticker on plants that need water today. | One plant's care card: water, light and humidity needs, the next watering, and a growth diary. |

## Visual style

- **Palette:** soft peach and sage on a warm cream background, with butter yellow for highlights. Colorful but easy on the eyes.
- **Hand-drawn feel:** thick warm-brown outlines, a solid offset shadow under cards, tilted sticker labels and a strip of tape on the diary.
- **Type:** *Shantell Sans* for headings and labels (handwritten but readable) and *Nunito* for body text.
- **Shapes:** big rounded corners (24px cards, pill buttons) for a friendly, soft look.

| Color | Hex |
| --- | --- |
| Cream | `#FFF4E8` |
| Paper | `#FFFBF5` |
| Ink | `#4A3B30` |
| Peach | `#F5B293` |
| Peach deep | `#E3825F` |
| Sage | `#A9C49F` |
| Sage deep | `#6B8C63` |
| Butter | `#F7DA8E` |

## Design system

All colors and corner radii are saved as Figma variables, and repeated parts are reusable components:

- **TaskCard:** swap the plant, edit the task, and toggle a *Done* state.
- **PlantTile:** swap the plant, name and status, and toggle the *Thirsty!* sticker.
- **Plant illustrations:** six plant characters (monstera, cactus, snake plant, pothos, fiddle leaf fig, aloe).

![Components](images/components.png)

## Notes

- Plant and icon illustrations were generated with Figma's AI vector tool and then arranged and styled into the layout.
- This is a design concept; it is not a built app.
