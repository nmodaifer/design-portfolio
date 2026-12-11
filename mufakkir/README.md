# 🧠 مفكر (Mufakkir) — Puzzle Game UI

A bold, bright puzzle game designed in Arabic from the start, with a little brain buddy who cheers you on while you match colorful shapes.

**Designer:** Noura Almodaifer  
**Tool:** Figma  
**Type:** Game UI concept for desktop / console (1920 × 1080), Arabic, right to left

![Mufakkir title screen](images/title.png)

---

## The idea

Most puzzle games are designed in English first and translated later. مفكر ("thinker") is designed in Arabic from the start: the whole layout reads right to left, numbers use Arabic digits (٢٧، ٤٬٢٨٠), and the playful tone comes from the words as much as from the colors. The mascot is a cheerful brain in a graduation cap who reacts to how you're doing.

## Screens

### Title screen (الشاشة الرئيسية)
Big logo with the tagline "ألغاز ملوّنة تشغّل عقلك!" (colorful puzzles that switch on your brain), a **Play** button, **Continue · Level 27**, **Settings**, and sound, music and trophy buttons.

### World map (خريطة العالم)
![Mufakkir world map](images/world-map.png)

Three island worlds: Shapes World (finished), Colors Valley (current) and Numbers Mountain (locked). A dotted path links the levels, finished levels show their stars, the brain marks "You are here!", and a card at the bottom shows the level goal with a Play button.

### Gameplay (اللعب)
![Mufakkir gameplay](images/gameplay.png)

A 7 × 6 board of shape tiles with a highlighted match, a **Combo ×3!** burst and +300 points. Around the board: score with a three-star progress bar, moves left, level goals, and helpers (undo and hint) with counts. The brain says "رائع! استمر 💪" (Great! Keep going).

## Visual style

- **Palette:** deep grape and navy as the base, with five bright tile colors, one per shape, so each shape is easy to spot by color *and* by symbol.
- **Type:** *Lalezar* for the logo and headings, *Baloo Bhaijaan 2* for everything else. Both are made for Arabic.
- **Shapes:** thick navy outlines and chunky bottom shadows, so buttons and tiles feel like toys you can press.

| Color | Hex | Used for |
| --- | --- | --- |
| Navy | `#1E1240` | Outlines, text, board |
| Grape | `#5B2EE5` | Backgrounds |
| Sun | `#FFD23F` | Play button, star tiles |
| Pink | `#FF4F9A` | Current level, circle tiles |
| Cyan | `#29C5F6` | Settings, triangle tiles |
| Mint | `#2EE6A6` | Diamond tiles |
| Orange | `#FF8A3D` | Heart tiles |

## Design system

Colors are saved as Figma variables. Reusable components:

- **Game button:** chunky button with an editable label.
- **Puzzle tile:** one component with five variants (Star, Circle, Triangle, Diamond, Heart).
- **Level node:** Done (with stars), Current and Locked states, with an editable level number.
- **Icon button:** square button with a swappable icon (sound, music, trophy, pause, undo, back, hint).
- **Brain mascot:** one master component used on all three screens.

![Mufakkir components](images/components.png)

## Notes

- The brain mascot, icons and tiles are hand-drawn vectors in Figma.
- This is a design concept; it is not a built game. All levels and scores are sample data.
