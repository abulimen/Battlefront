# Design Document: PUSH - Tug-of-War Lane Shooter

## Overview

PUSH is a single-component React game built entirely within the `GameSandbox` component using only `useState` hooks and Tailwind CSS. The game implements a tug-of-war lane defense mechanic where players switch between three lanes to shoot enemies and push war lines toward the enemy zone.

### Technical Constraints
- Single `GameSandbox: FC` component
- Only `useState` from React (already imported)
- Tailwind CSS for all styling
- No external libraries, canvas, or additional imports
- Must fit 9:16 aspect ratio phone frame
- Mouse/touch compatible

## Architecture

### Component Structure

```
GameSandbox (single component)
├── Game State (useState hooks)
├── Game Loop (useEffect with setInterval simulation via useState)
├── Render Logic (conditional JSX)
└── Event Handlers (onClick/onTouchStart)
```

Since we cannot use `useEffect` (not imported), we'll use a tick-based system triggered by user interactions and `setTimeout` wrapped in state updates.

### State Management Strategy

All game state managed via multiple `useState` calls:

```typescript
// Core game state
const [gameState, setGameState] = useState<'menu' | 'playing' | 'gameover'>('menu');
const [score, setScore] = useState(0);
const [wave, setWave] = useState(1);
const [combo, setCombo] = useState(0);
const [comboMultiplier, setComboMultiplier] = useState(1);

// Lane state
const [activeLane, setActiveLane] = useState<0 | 1 | 2>(1); // 0=left, 1=middle, 2=right
const [warLines, setWarLines] = useState([50, 50, 50]); // percentage position per lane

// Entities
const [enemies, setEnemies] = useState<Enemy[]>([]);
const [bullets, setBullets] = useState<Bullet[]>([]);
const [boosters, setBoosters] = useState<Booster[]>([]);

// Active effects
const [activeBooster, setActiveBooster] = useState<ActiveBooster | null>(null);
const [lastStand, setLastStand] = useState(false);

// Timing (managed via state for re-renders)
const [tick, setTick] = useState(0);
```

## Components and Interfaces

### Data Types

```typescript
interface Enemy {
  id: number;
  type: 'grunt' | 'tank' | 'speedster' | 'healer' | 'boss';
  lane: 0 | 1 | 2;
  y: number; // 0-100 percentage from top
  hp: number;
  maxHp: number;
  speed: number;
}

interface Bullet {
  id: number;
  lane: 0 | 1 | 2;
  y: number;
}

interface Booster {
  id: number;
  type: 'rapid' | 'double' | 'freeze' | 'multi' | 'shield';
  lane: 0 | 1 | 2;
  y: number;
}

interface ActiveBooster {
  type: string;
  endTick: number;
}
```

### Enemy Configuration

| Type | HP | Speed | Points | Line Push | Color |
|------|-----|-------|--------|-----------|-------|
| grunt | 10 | 1.0 | 10 | +2% | Red |
| tank | 50 | 0.5 | 50 | +6% | Blue |
| speedster | 10 | 2.0 | 20 | +2% | Yellow |
| healer | 20 | 1.0 | 100 | -8% (on reach) | Green |
| boss | 200+ | 0.3 | 500 | +15% | Purple |

### Booster Configuration

| Type | Duration | Effect |
|------|----------|--------|
| rapid | 10s | 3x fire rate |
| double | 12s | 2x damage |
| freeze | 8s | Enemies at 30% speed |
| multi | 10s | Shoot all 3 lanes |
| shield | 15s | War lines can't go down |

## Data Models

### Game State Machine

```mermaid
stateDiagram-v2
    [*] --> Menu
    Menu --> Playing: Start Game
    Playing --> GameOver: Any war line <= 10%
    Playing --> Playing: Wave Complete (all lines >= 90%)
    GameOver --> Menu: Restart
```

### Game Loop Simulation

Since `useEffect` is not available, we simulate a game loop using recursive `setTimeout` triggered on game start:

```typescript
const gameTick = () => {
  if (gameState !== 'playing') return;
  
  setTick(t => {
    // Process game logic based on tick
    processEnemyMovement();
    processBullets();
    checkCollisions();
    spawnEnemies();
    checkWinLose();
    autoShoot();
    
    // Schedule next tick
    setTimeout(gameTick, 50); // 20 FPS
    return t + 1;
  });
};
```

**Update**: After reviewing imports, we only have `useState`. We'll need to use a different approach - triggering updates via user interactions and using `requestAnimationFrame` pattern with state.

### Alternative: Render-Loop via State

```typescript
// Use a ref-like pattern with state
const [lastUpdate, setLastUpdate] = useState(Date.now());

// In render, check if enough time passed and update
const now = Date.now();
if (gameState === 'playing' && now - lastUpdate > 50) {
  // Trigger re-render with game updates
  setTimeout(() => {
    updateGame();
    setLastUpdate(now);
  }, 0);
}
```

## Error Handling

### Input Validation
- Lane tap coordinates validated to ensure within bounds
- Enemy/bullet positions clamped to 0-100 range
- Score and combo values floor'd to prevent floating point display

### Edge Cases
- Empty enemy array handling in collision detection
- Booster expiration checked before applying effects
- War line values clamped between 0-100

### Graceful Degradation
- If tick rate drops, game continues (not frame-dependent logic)
- Touch and mouse events both supported with same handlers

## Testing Strategy

### Manual Testing Checklist
1. **Start Game**: Tap start, verify game initializes
2. **Lane Switching**: Tap each lane third, verify turret moves
3. **Auto-Shooting**: Verify bullets fire automatically
4. **Enemy Spawning**: Verify enemies appear and move down
5. **Collision**: Verify bullets hit enemies, enemies die
6. **War Lines**: Verify lines move up on kill, down on enemy reach
7. **Score**: Verify score increases on kills
8. **Combo**: Verify combo builds and resets
9. **Wave Progression**: Verify wave advances when lines reach top
10. **Game Over**: Verify game ends when line reaches bottom
11. **Restart**: Verify restart resets all state
12. **Boosters**: Verify boosters spawn, collect, and apply effects
13. **Last Stand**: Verify triggers at 20% line position

### Browser Compatibility
- Test on Chrome, Safari, Firefox
- Test touch events on mobile viewport simulation
- Test 9:16 aspect ratio rendering

## Visual Design

### Layout Structure

```
┌─────────────────────────────────┐
│  SCORE: 12,450    WAVE: 3       │ <- Top HUD (8%)
│  COMBO: 15x  ⚡RAPID FIRE       │
├─────────────────────────────────┤
│                                 │
│  [L]      [M]       [R]         │ <- Enemy Zone (top 30%)
│   👾       👾👾       👾          │
│                                 │
│  ════     ════      ════        │ <- War Lines (dynamic)
│                                 │
│           🔫                    │ <- Player Zone (bottom 30%)
│                                 │
├─────────────────────────────────┤
│  [LEFT]  [MIDDLE]  [RIGHT]      │ <- Lane Buttons (12%)
└─────────────────────────────────┘
```

### Color Palette (Tailwind Classes)

| Element | Color | Tailwind |
|---------|-------|----------|
| Background | Dark slate | `bg-slate-950` |
| Player Zone | Blue tint | `bg-blue-950/30` |
| Enemy Zone | Red tint | `bg-red-950/30` |
| War Line Safe | Green | `bg-green-500` |
| War Line Danger | Red | `bg-red-500` |
| Grunt Enemy | Red | `bg-red-500` |
| Tank Enemy | Blue | `bg-blue-500` |
| Speedster Enemy | Yellow | `bg-yellow-400` |
| Healer Enemy | Green | `bg-green-400` |
| Boss Enemy | Purple | `bg-purple-500` |
| Turret | Cyan | `bg-cyan-400` |
| Bullets | White | `bg-white` |
| Boosters | Gold | `bg-amber-400` |

### Animations (CSS-only via Tailwind)

- `animate-pulse` - War line danger state
- `animate-bounce` - Booster pickup
- `transition-all duration-150` - Lane switching
- Custom keyframes via inline styles for bullet movement

### Enemy Visual Representation

Using emoji + colored backgrounds for clear distinction:
- Grunt: 👾 with red bg
- Tank: 🛡️ with blue bg, larger size
- Speedster: ⚡ with yellow bg, smaller size
- Healer: 💚 with green bg, pulsing
- Boss: 👹 with purple bg, extra large

### UI Elements

**Score Display**:
```jsx
<div className="text-xl font-bold text-cyan-400">
  {score.toLocaleString()}
</div>
```

**War Line**:
```jsx
<div 
  className={`h-1 w-full ${warLine < 30 ? 'bg-red-500 animate-pulse' : 'bg-green-500'}`}
  style={{ position: 'absolute', top: `${100 - warLine}%` }}
/>
```

**Turret**:
```jsx
<div className="w-8 h-8 bg-cyan-400 rounded-full flex items-center justify-center shadow-lg shadow-cyan-400/50">
  🔫
</div>
```

## Game Screens

### Menu Screen
- Game title "PUSH" with neon glow effect
- "TAP TO START" button
- Brief instruction text
- High score display (stored in component state, resets on page refresh)

### Playing Screen
- Full game UI as described in layout
- All interactive elements
- Real-time updates

### Game Over Screen
- "GAME OVER" text with red glow
- Final score (large)
- Wave reached
- Stats: Total kills, highest combo
- "PLAY AGAIN" button
- Fade overlay on game area

## Implementation Notes

### Performance Considerations

1. **Entity Limits**: Cap enemies at 20, bullets at 30, boosters at 5
2. **Cleanup**: Remove off-screen entities immediately
3. **Batch Updates**: Group state updates where possible
4. **Simple Collision**: Rectangle-based, no complex physics

### Tick-Based Timing

All time-based mechanics use tick counts (1 tick = 50ms):
- Auto-shoot: Every 6 ticks (300ms), or 2 ticks with rapid fire
- Enemy spawn: Every 20-40 ticks based on wave
- Booster duration: 160-300 ticks (8-15 seconds)
- Combo timeout: 60 ticks (3 seconds)

### Responsive Sizing

All sizes use percentage or Tailwind responsive classes:
- Enemies: `w-6 h-6` to `w-10 h-10`
- Bullets: `w-1 h-3`
- War lines: `h-1 w-full`
- Turret: `w-8 h-8`

### Touch Handling

```typescript
const handleLaneClick = (e: React.MouseEvent | React.TouchEvent) => {
  const rect = e.currentTarget.getBoundingClientRect();
  const clientX = 'touches' in e ? e.touches[0].clientX : e.clientX;
  const relativeX = (clientX - rect.left) / rect.width;
  
  if (relativeX < 0.33) setActiveLane(0);
  else if (relativeX < 0.66) setActiveLane(1);
  else setActiveLane(2);
};
```

## Development Phases

### Phase 1: Core MVP
- Game state machine (menu/playing/gameover)
- 3 lanes with tap switching
- War lines display and movement
- Basic enemy (grunt only) spawning and movement
- Auto-shooting turret
- Collision detection
- Score display
- Game over condition
- Restart functionality

### Phase 2: Enemy Variety
- Add tank, speedster, healer enemies
- Enemy-specific behaviors
- Visual differentiation
- Healer warning indicator

### Phase 3: Progression
- Wave system
- Difficulty scaling
- Boss enemies (every 5 waves)
- Combo system with multiplier

### Phase 4: Boosters
- Booster spawning
- 5 booster types implementation
- Active booster display
- Booster effects on gameplay

### Phase 5: Polish
- Last Stand mechanic
- Visual effects (damage numbers, explosions)
- Screen shake on big events
- Neon glow effects
- Final UI polish
