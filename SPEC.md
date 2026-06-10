# 防线守护者 - Tower Defense Game Specification

## 1. Project Overview
- **Name**: 防线守护者 (Line Defender)
- **Type**: Tower Defense HTML5 Game
- **Platform**: Web (GitHub Pages compatible)
- **Summary**: A cartoon-style tower defense game where players place towers along enemy paths to defeat waves of enemies.
- **Target Users**: Casual gamers

## 2. Visual & Rendering Specification

### Scene Setup
- **Canvas**: 2D Canvas, responsive sizing
- **Grid System**: Tiles-based map (cell size 60px)
- **Camera**: Fixed top-down view
- **Background**: Grass green with cartoon texture pattern

### Art Style
- **Theme**: Cartoon / Bright Colors
- **Colors**:
  - Background grass: #7EC850
  - Path: #C4A46B (dirt brown)
  - UI panels: #2D1B4E (dark purple) with #8B5CF6 accents
  - Tower bases: warm browns and grays
- **Effects**: Glow on projectiles, particle explosions, smooth animations

### Visual Elements
- Enemies: Colored circles/shapes with HP bars above
- Towers: Distinct cartoon icons drawn via Canvas
- Projectiles: Colored circles with trail effects
- Path tiles: Dirt-colored with subtle texture
- Grass tiles: Green with slight variation

### UI Layout
```
┌─────────────────────────────────────────┐
│  Level: 1   Wave: 3/8   💰 150   ❤️ 20  │  ← Top HUD bar
├─────────────────────────────────────────┤
│                                         │
│            GAME CANVAS                  │
│         (Tower Placement Area)          │
│                                         │
├─────────────────────────────────────────┤
│  [🔫Arrow] [💣Cannon] [❄️Ice] [⚡Lightning] │
│  [☠️Poison] [🏹Archer]                   │  ← Tower selection bar
│                              [▶ Start]  │
└─────────────────────────────────────────┘
```

## 3. Game Mechanics

### Tower Types (6 types, all cost 50 gold initially)
| Tower | Color | Damage | Range | Speed | Special |
|-------|-------|--------|-------|-------|---------|
| Arrow | Brown | 15 | 150px | Fast | Single target |
| Cannon | Gray | 40 | 120px | Slow | AOE splash (50px) |
| Ice | Light Blue | 8 | 130px | Medium | 40% slow for 2s |
| Lightning | Purple | 12 | 140px | Medium | Chains to 2 enemies |
| Poison | Green | 5/sec | 110px | - | DOT 3 seconds |
| Archer | Red | 35 | 200px | Medium | Long range, high damage |

### Tower Upgrades
- Base cost: 50 gold
- Upgrade cost progression: 50 → 100 → 150 → 200 (increases by 50 each level)
- Max level: 4
- Each upgrade: +60% damage, +10% range

### Enemy Types
| Type | HP | Speed | Visual |
|------|-----|-------|--------|
| Grunt | 100 | 1.0x | Orange circle |
| Fast | 60 | 2.0x | Yellow diamond |
| Tank | 300 | 0.5x | Red square |
| Boss | 800 | 0.3x | Large purple hexagon |

### Wave Composition
- **Level 1** (8 waves): Mostly grunts, few fast enemies
  - Wave 1-3: 8-10 enemies, 80-120 HP
  - Wave 4-6: 10-14 enemies, 100-150 HP + fast enemies
  - Wave 7-8: 12-16 enemies, 120-180 HP + tanks
- **Level 2** (10 waves): Mix of all types
  - Wave 1-4: 10-12 enemies, 100-180 HP
  - Wave 5-8: 12-16 enemies, 150-250 HP + tanks
  - Wave 9-10: 14-18 enemies, 200-300 HP + bosses
- **Level 3** (12 waves): High difficulty
  - Wave 1-4: 12-14 enemies, 150-250 HP
  - Wave 5-10: 14-18 enemies, 200-350 HP + frequent bosses
  - Wave 11-12: 16-18 enemies, 250-400 HP + multiple bosses

### Economy
- Starting gold: 150
- Kill reward: enemy max HP × 10%
- Wave completion bonus: 50 gold

### Lives System
- Starting lives: 20
- Each enemy reaching end: -1 life
- 0 lives = game over

## 4. Level Maps

### Level 1 - "The Easy Path" (8 waves)
```
Grid: 10 cols × 8 rows (600×480)
Path: Straight left-to-right with one turn

. . . . . . . . . .
S → → → ↓ . . . . .
          ↓ . . . .
    ↑ ← ← ← ← . . .
    ↑ . . . . . . .
    ↑ → → → → → → → E
. . . . . . . . . .
```
S = Spawn, E = Exit, →↓←↑ = path direction

### Level 2 - "The Valley" (10 waves)
```
Grid: 12 cols × 8 rows (720×480)
Path: S-curve with multiple turns

. . . . . . . . . . . .
S → → → → → ↓ . . . . .
              ↓ . . . .
        ↑ ← ← ↓ . . . .
        ↑ . . . . . . .
        ↑ → → → → → ↓ . .
                    ↓ . .
. . . . . . . . . . E .
```

### Level 3 - "The Fortress" (12 waves)
```
Grid: 14 cols × 8 rows (840×480)
Path: Complex switchback

. . . . . . . . . . . . . .
S → → → ↓ . . . . . . . . .
          ↓ . . . . . . . .
    ↑ ← ← ↓ . . . . . . . .
    ↑ . . ↑ . . . . . . . .
    ↑ . . ↑ → → → → → ↓ . .
    ↑ . . . . . . . . ↑ . .
. . E ← ← ← ← ← ← ← ← ↑ . .
```

## 5. Audio (Web Audio API synthesized)
- Tower placement: Short blip
- Projectile fire: Pew/boom based on tower type
- Enemy death: Cartoon pop sound
- Wave start: Alert sound
- Game over: Sad trombone
- Victory: Fanfare
- Background: None (keeps it simple)

## 6. Interaction
- **Mouse click**: Select tower from shop, place on valid tile
- **Right-click / ESC**: Deselect tower
- **Tower click (placed)**: Open upgrade/sell panel
- **Start button**: Begin next wave
- **Keyboard**: ESC to deselect

## 7. Acceptance Criteria
- [ ] Game loads without errors in browser
- [ ] All 6 tower types placeable and functional
- [ ] Enemies follow path correctly
- [ ] 3 levels playable with increasing difficulty
- [ ] Tower upgrades work (cost increases each level)
- [ ] Enemy HP bars display correctly
- [ ] Gold system works (earn on kill, spend on towers/upgrades)
- [ ] Lives system works (lose life when enemy reaches end)
- [ ] Wave system progresses correctly
- [ ] Game over and victory screens functional
- [ ] Works on GitHub Pages (no server required)
- [ ] Sound effects play on interactions