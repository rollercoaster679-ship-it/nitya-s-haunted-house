# Nitya's Haunted House

## Current State
A 3D horror game built with React Three Fiber. Players explore a haunted house, collect 4 relics, and escape a ghost named Nitya within 3 in-game days. The app has a start screen, gameplay, death/gameover/victory overlays, a HUD, and a minimap. Supports both desktop (WASD + mouse) and mobile (virtual joystick + touch-drag).

## Requested Changes (Diff)

### Add
- A "Characters" screen accessible via a button on the start screen
- A fictional character roster showing horror characters from the game world (e.g. Nitya, the player, and other haunted house denizens)
- Each character card shows: name, role/type, a short lore description, and stat bars (e.g. Speed, Fear, Power)
- A "Generate" button that randomly assembles a new fictional character (random name + role + lore + stats) each time it's clicked
- A back button to return to the start screen

### Modify
- Start screen: add a "Meet the Characters" button below the main CTA

### Remove
- Nothing

## Implementation Plan
1. Add a `characters` view/phase to the app state (alongside start/playing/death/gameover/victory)
2. Create a `CharactersScreen` component with:
   - A grid of 3-4 pre-defined character cards (Nitya, The Lost Soul, The Watcher, The Player)
   - A "Generate Random Character" button that creates a new character on click
   - Each card: name, role badge, lore blurb, stat bars (3 stats)
   - Back button to return to start screen
3. Add a "Meet the Characters" button to `StartScreen`
4. Wire the phase transitions in App
