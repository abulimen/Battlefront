# PUSH - Complete Game Design Document
## Tug-of-War Lane Shooter

---

## 📋 TABLE OF CONTENTS
1. [Game Overview](#game-overview)
2. [Core Mechanics](#core-mechanics)
3. [Control Scheme](#control-scheme)
4. [Territory System](#territory-system)
5. [Lane System](#lane-system)
6. [Enemy Types](#enemy-types)
7. [Booster System](#booster-system)
8. [Progression & Waves](#progression--waves)
9. [Special Mechanics](#special-mechanics)
10. [Visual Design](#visual-design)
11. [Audio Design](#audio-design)
12. [UI/UX Elements](#uiux-elements)
13. [Meta Progression](#meta-progression)
14. [Technical Specifications](#technical-specifications)
15. [Development Priorities](#development-priorities)

---

## 🎮 GAME OVERVIEW

### **High Concept**
A fast-paced, portrait-mode mobile shooter where players defend three lanes against enemy waves while managing dynamic territory control through a "war line" tug-of-war system. Enhanced with strategic booster pickups and comeback mechanics.

### **Genre**
- Lane Defense Shooter
- Arcade Action
- Endless Wave Survival

### **Target Platform**
- Mobile (iOS/Android)
- Portrait Orientation
- Single Finger/Thumb Control

### **USP (Unique Selling Points)**
1. **Visual Progress System**: War lines provide instant feedback on performance
2. **Multi-Lane Strategy**: Can't autopilot - requires active lane management
3. **Territory Risk/Reward**: Pushing deep = bigger rewards but harder enemies
4. **Booster Variety**: 30+ unique power-ups create diverse gameplay
5. **Comeback Mechanics**: Last Stand mode enables clutch moments
6. **Endless Scaling**: Infinite replayability with progressive difficulty

### **Core Loop**
```
Spawn Enemies → Switch Lanes → Kill Enemies → Push Lines → 
Collect Boosters → Manage Territory → Survive Wave → 
Choose Reward → REPEAT
```

---

## ⚙️ CORE MECHANICS

### **War Line System**
- **3 Independent War Lines** (Left, Middle, Right lanes)
- Lines start at **50%** screen height (neutral position)
- **Kill enemy** = Push that lane's line UP toward enemy zone
- **Enemy reaches line** = Push that lane's line DOWN toward player base
- **Win Wave**: Push ALL 3 lines to enemy zone (top 10% of screen)
- **Lose Game**: ANY line reaches player base (bottom 10% of screen)

### **Push/Pull Values**
- **Small Enemy Kill**: +2% line push
- **Medium Enemy Kill**: +4% line push  
- **Large Enemy Kill**: +6% line push
- **Enemy Reaches Line**: -3% line push (per enemy)
- **Healer Enemy Reaches Line**: -8% line push (PRIORITY TARGET!)

### **Shooting Mechanics**
- **Auto-Shoot**: Turret fires automatically every 0.3 seconds in active lane
- **Damage**: 10 base damage (1-shot small enemies, 3-shot medium, 5-shot large)
- **Range**: Full lane length
- **Bullet Speed**: Fast (0.2s travel time)
- **Visual**: Clean bullet tracers with impact effects

---

## 🎮 CONTROL SCHEME

### **Primary Controls (Choose One)**

#### **Option A: Tap Lanes**
- **Tap Left Third** = Switch to left lane
- **Tap Middle Third** = Switch to middle lane  
- **Tap Right Third** = Switch to right lane
- **Auto-shoot** in active lane

#### **Option B: Lane Buttons**
- Bottom UI has **[L] [M] [R]** buttons
- Tap button to switch lanes
- **Auto-shoot** in active lane

#### **Option C: Direct Enemy Tap**
- Tap any enemy = Auto-switch to their lane + shoot them
- More arcade-style, less strategic

**Recommended: Option A** (Tap Lanes) - Most intuitive for mobile

### **Booster Controls**
- Boosters auto-activate when picked up (instant gratification)
- Alternative: Inventory system (tap to use, hold up to 3)

---

## 🏆 TERRITORY SYSTEM

### **Zone Division**
Screen divided into 3 vertical zones:

#### **🔵 PLAYER TERRITORY (Bottom 33%)**
- **Your Safe Zone**
- Standard shooting mechanics
- **DANGER**: If enemies reach here, lines drop FAST (-5% per enemy)
- Visual: Cool blue background

#### **⚪ NEUTRAL ZONE (Middle 34%)**
- **Standard Battlefield**
- Normal gameplay
- Most common fighting ground
- Visual: Gray/neutral background

#### **🔴 ENEMY TERRITORY (Top 33%)**
- **The Deep Push**
- Your shots do **DOUBLE DAMAGE** (20 damage)
- Enemies spawn **25% FASTER**
- Killing enemies here = **+50% bonus points**
- Visual: Angry red background, intense effects

### **Territory Benefits**
This creates strategic depth:
- Push hard = risk but reward
- Play safe = slower but consistent
- Balance across lanes = optimal strategy

---

## 🛣️ LANE SYSTEM

### **Lane Layout**
```
┌─────────┬─────────┬─────────┐
│  LEFT   │ MIDDLE  │  RIGHT  │
│  LANE   │  LANE   │  LANE   │
│         │         │         │
│    🔴   │    🔴   │    🔴   │  Enemy Zone
│    ━━   │    ━━   │    ━━   │  War Lines
│         │         │         │
│    🔫   │         │         │  Your Turret
└─────────┴─────────┴─────────┘
```

### **Lane Mechanics**
- **Independent Lines**: Each lane has its own war line
- **Lane Switching**: Instant switch, no cooldown
- **Visual Feedback**: Active lane highlighted
- **Enemy Distribution**: Random spawn across lanes
- **Strategic Priority**: Must manage all 3 lanes simultaneously

---

## 👾 ENEMY TYPES

### **🔴 RED GRUNT** (Common)
- **HP**: 10 (1 shot)
- **Speed**: Medium
- **Line Push on Kill**: +2%
- **Points**: 10
- **Behavior**: Walk straight toward line
- **Spawn Rate**: High (60% of enemies)

### **🔵 BLUE TANK** (Uncommon)
- **HP**: 50 (5 shots)
- **Speed**: Slow
- **Line Push on Kill**: +6%
- **Points**: 50
- **Behavior**: Tanky, priority target
- **Spawn Rate**: Medium (20% of enemies)
- **Visual**: Larger, armored

### **🟡 YELLOW SPEEDSTER** (Common)
- **HP**: 10 (1 shot)
- **Speed**: Fast (2x grunt speed)
- **Line Push on Kill**: +2%
- **Points**: 20
- **Behavior**: Rushes line quickly
- **Spawn Rate**: Medium (15% of enemies)
- **Visual**: Smaller, quick movements

### **🟢 GREEN HEALER** (Rare - PRIORITY!)
- **HP**: 20 (2 shots)
- **Speed**: Medium
- **Line PULL on Reach**: -8% (PULLS LINE TOWARD PLAYER!)
- **Points**: 100
- **Behavior**: MUST KILL before reaching line
- **Spawn Rate**: Low (3% of enemies)
- **Visual**: Glowing green, pulsing aura
- **Audio**: Warning sound when spawns

### **🟣 PURPLE SPLITTER** (Uncommon)
- **HP**: 30 (3 shots)
- **Speed**: Medium
- **Line Push on Kill**: +4%
- **Points**: 40
- **Behavior**: Splits into 2 Red Grunts when killed
- **Spawn Rate**: Low (2% of enemies)
- **Visual**: Larger, shimmering

### **💎 BOOSTER CARRIER** (Special)
- **HP**: 15 (2 shots)
- **Speed**: Medium
- **Behavior**: Drops booster when killed
- **Visual**: Glowing, carrying crate/icon
- **Spawn Rate**: 1 per wave guaranteed

### **BOSS TYPES** (Wave 6, 10, 15...)

#### **🔥 MEGA TANK**
- **HP**: 500
- **Speed**: Very Slow
- **Spawns**: At enemy line in one lane
- **Win Condition**: Must push line to boss and kill it
- **Attacks**: Periodically pushes line down -5%
- **Reward**: Epic/Legendary booster on death

#### **⚡ SPEED HORDE**
- **HP**: 10 each
- **Count**: 50 speedsters at once
- **Speed**: Super fast
- **Challenge**: Overwhelming numbers
- **Reward**: Multiple boosters

---

## ⚡ BOOSTER SYSTEM

### **TIER 1: OFFENSIVE BOOSTERS** *(Common - 60% Drop Rate)*

#### **🔫 DOUBLE BULLETS**
- **Duration**: 15 seconds
- **Effect**: Fire 2 bullets simultaneously
- **Damage**: 10 per bullet (20 total)
- **Visual**: Yellow turret glow, dual muzzle flash

#### **⚡ RAPID FIRE**
- **Duration**: 10 seconds
- **Effect**: 3x fire rate (0.1s between shots)
- **Visual**: Turret shaking, rapid muzzle flash

#### **🎯 PIERCING ROUNDS**
- **Duration**: 20 seconds
- **Effect**: Bullets pass through multiple enemies
- **Pierces**: Up to 5 enemies
- **Visual**: Blue tracer bullets, penetration effect

#### **📐 SPREAD SHOT**
- **Duration**: 15 seconds
- **Effect**: Fire 3 bullets in cone pattern
- **Angle**: 30° spread
- **Visual**: Triple muzzle flash

#### **🪃 RICOCHET ROUNDS**
- **Duration**: 15 seconds
- **Effect**: Bullets bounce between enemies
- **Bounces**: 3 times max
- **Visual**: Light trails, arc between targets

---

### **TIER 2: TACTICAL BOOSTERS** *(Uncommon - 25% Drop Rate)*

#### **🔥 FLAMETHROWER**
- **Duration**: 8 seconds
- **Effect**: Fire spreads across ALL 3 lanes
- **Damage**: 5 DPS (damage per second)
- **Visual**: Orange flames, screen lights up, fire particles

#### **❄️ FREEZE RAY**
- **Duration**: 12 seconds
- **Effect**: All enemies move at 30% speed
- **Visual**: Blue tint, frozen particle effects, ice trails

#### **🏗️ TWIN TURRET**
- **Duration**: 20 seconds
- **Effect**: Deploy 2nd turret in adjacent lane
- **Damage**: Same as main turret
- **Visual**: Ghost turret appears, synchronized shooting

#### **🌊 MULTI-LANE BLAST**
- **Duration**: 10 seconds
- **Effect**: Each shot hits ALL 3 lanes
- **Damage**: 10 per lane
- **Visual**: Beam splits into 3 directions

#### **💥 EXPLOSIVE ROUNDS**
- **Duration**: 15 seconds
- **Effect**: Bullets explode on impact
- **Explosion Radius**: Small AOE (hits nearby enemies)
- **Damage**: 10 impact + 5 splash
- **Visual**: Orange explosions, screen shake

---

### **TIER 3: DEFENSIVE BOOSTERS** *(Rare - 10% Drop Rate)*

#### **🛡️ IRON WALL**
- **Duration**: 20 seconds
- **Effect**: War lines CANNOT be pushed down
- **Note**: Can still push UP
- **Visual**: Lines turn silver/metallic with shimmer effect

#### **🔧 AUTO-REPAIR**
- **Duration**: 15 seconds
- **Effect**: All lines slowly push UP automatically
- **Push Rate**: +1% per second
- **Visual**: Green repair particles rising on lines

#### **✨ FORCE FIELD**
- **Duration**: 10 seconds
- **Effect**: Enemies DIE instantly when touching your war lines
- **Visual**: Electric barrier on lines, lightning zaps

#### **💣 MINE FIELD**
- **Duration**: Until triggered (no time limit)
- **Effect**: Drop 5 mines at your war lines
- **Damage**: 50 per mine (instant kill most enemies)
- **Visual**: Red blinking mines on ground

#### **⏪ REWIND**
- **Duration**: Instant (one-time use)
- **Effect**: Push ALL 3 lines back to center (50%)
- **Use Case**: Emergency reset
- **Visual**: Time reversal effect, purple swirl, rewind sound

---

### **TIER 4: ULTIMATE BOOSTERS** *(Epic 5% / Legendary 2% Drop Rate)*

#### **☢️ NUKE** *[LEGENDARY]*
- **Duration**: Instant (one-time use)
- **Effect**: Clear EVERYTHING on screen
- **Line Push**: +20% on ALL lanes
- **Bonus Points**: +500
- **Visual**: Mushroom cloud, white screen flash, massive screen shake
- **Audio**: Deep explosion, dramatic sound

#### **✈️ AIRSTRIKE** *[EPIC]*
- **Duration**: Instant (one-time use)
- **Effect**: Carpet bomb ONE chosen lane
- **Damage**: 200 (kills all standard enemies)
- **Line Push**: +15% in that lane
- **Visual**: Jets fly over, explosions rain down

#### **⚡ EMP BLAST** *[EPIC]*
- **Duration**: 8 seconds
- **Effect**: Stun ALL enemies (frozen in place)
- **Note**: Lines don't move during stun
- **Visual**: Blue electric pulse spreads, enemies flash

#### **🛰️ ORBITAL CANNON** *[LEGENDARY]*
- **Duration**: 5 seconds (channeled beam)
- **Effect**: Massive laser beam down ONE lane
- **Damage**: 500 (disintegrates everything)
- **Line Push**: Push that lane to TOP instantly
- **Visual**: Huge laser from sky, screen goes white, intense particles

#### **😈 BERSERKER MODE** *[EPIC]*
- **Duration**: 8 seconds
- **Effect**: ALL offensive boosters active at once
  - Double Bullets + Rapid Fire + Piercing + Explosive + Multi-Lane
- **Visual**: Red screen tint, everything glowing, particle storm

#### **🌀 BLACK HOLE** *[LEGENDARY]*
- **Duration**: 3 seconds (suck) + explosion
- **Effect**: 
  1. Pull all enemies to center
  2. Massive explosion
- **Line Push**: +15% all lanes
- **Visual**: Gravity vortex center screen, enemies pulled in, huge burst

#### **📦 SUPPLY DROP** *[EPIC]*
- **Duration**: Instant
- **Effect**: Drop 5 random boosters onto battlefield
- **Note**: Must shoot crates to collect
- **Visual**: Parachuting crates falling

---

### **UNIQUE/SPECIAL BOOSTERS**

#### **⚡ TESLA COIL**
- **Duration**: 12 seconds
- **Effect**: Chain lightning between nearby enemies
- **Damage**: 5 per tick, 3 chains max
- **Visual**: Purple lightning arcs

#### **🔴 LASER POINTER**
- **Duration**: 8 seconds
- **Effect**: Mark enemies, then all explode simultaneously
- **Max Marks**: 20 enemies
- **Visual**: Red dots on enemies, countdown, BOOM

#### **🌑 GRAVITY BOMB**
- **Duration**: 10 seconds
- **Effect**: Enemies float upward slowly (helpless)
- **Visual**: Enemies drift up, purple anti-gravity field

#### **🪚 SAWBLADE**
- **Duration**: 15 seconds
- **Effect**: Spinning blade cuts across all 3 lanes horizontally
- **Damage**: 30 continuous
- **Visual**: Rotating blade moving up/down screen

#### **👥 CLONE ARMY**
- **Duration**: 20 seconds
- **Effect**: Spawn 3 mini-turrets (one per lane)
- **Damage**: 5 per turret
- **Visual**: Small turrets appear, synchronized fire

#### **⏰ TIME BOMB**
- **Duration**: 5 second countdown
- **Effect**: Plant bomb on war line, explodes after delay
- **Damage**: 100 AOE
- **Line Push**: +10%
- **Visual**: Countdown timer, massive explosion

#### **🧲 MAGNET**
- **Duration**: 6 seconds
- **Effect**: Pull all enemies toward center lane
- **Use Case**: Bunch them for AOE combos
- **Visual**: Magnetic field effect, enemies slide

---

### **Booster Drop Mechanics**
- **Booster Carrier Enemies**: Guaranteed 1 per wave
- **Random Drops**: 10% chance any enemy drops booster
- **Combo Drops**: Every 50 kills = guaranteed drop
- **Wave Rewards**: Choose 1 of 3 after each wave
- **Boss Rewards**: Guaranteed Epic/Legendary

### **Booster Rarity Distribution**
- **Common (60%)**: Offensive basics
- **Uncommon (25%)**: Tactical/special
- **Rare (10%)**: Defensive + strong tactical
- **Epic (5%)**: Game-changing ultimates
- **Legendary (2%)**: Screen-clearing nukes

### **Booster Synergies**
Certain combos are GODLY:
- **Freeze Ray + Rapid Fire** = Slow-mo destruction
- **Multi-Lane + Explosive Rounds** = Total coverage
- **Iron Wall + Berserker** = Safe aggression
- **EMP + Nuke** = Ultimate combo
- **Magnet + Orbital Cannon** = Grouped annihilation

---

## 📈 PROGRESSION & WAVES

### **Wave Structure**

#### **Waves 1-3: TUTORIAL**
- Spawn Rate: Slow (1 enemy per second)
- Enemy Types: Red Grunts only
- Boosters: Common only
- Goal: Learn mechanics

#### **Waves 4-5: STANDARD**
- Spawn Rate: Medium (2 enemies per second)
- Enemy Types: Grunts + Speedsters + Tanks
- Boosters: Common + Uncommon
- Difficulty: Manageable

#### **Wave 6: FIRST BOSS**
- Boss Type: Mega Tank spawns in one lane
- Support Enemies: Grunts in other lanes
- Win: Push line to boss and kill it
- Reward: Guaranteed Rare booster

#### **Waves 7-9: ESCALATION**
- Spawn Rate: Fast (3-4 enemies per second)
- Enemy Types: All types including Healers
- Boosters: Common through Rare
- Pressure: Lines move more dynamically

#### **Wave 10: BOSS HORDE**
- Boss: 2 Mega Tanks + Speed Horde
- Intensity: Maximum chaos
- Reward: Guaranteed Epic booster

#### **Waves 11-14: INTENSE**
- Spawn Rate: Very fast (5+ per second)
- Enemy Mix: Heavy on Healers + Splitters
- Boosters: All rarities possible
- Challenge: Multi-tasking critical

#### **Wave 15: SUPER BOSS**
- Boss: 3 Mega Tanks simultaneously
- Support: All enemy types
- Reward: Guaranteed Legendary booster

#### **Waves 16+: ENDLESS**
- Difficulty scales infinitely
- Every 5 waves = Boss wave
- Goal: High score chase
- Leaderboard competition

### **Difficulty Scaling (Per Wave)**
- **Enemy HP**: +5% per wave
- **Enemy Speed**: +2% per wave
- **Spawn Rate**: +10% per wave
- **Healer Spawn Rate**: +1% per 5 waves
- **Boss HP**: +20% per boss wave

---

## 🎯 SPECIAL MECHANICS

### **LAST STAND MODE**
**Trigger**: ANY war line reaches bottom 20% (your base)

**Effects** (10 seconds):
- Screen flashes red with danger border
- Fire rate DOUBLES (0.15s between shots)
- "HOLD THE LINE!" text appears
- Intense music kicks in
- Screen shake increases
- Boost to damage: +25%

**Purpose**: 
- Create clutch comeback moments
- Give player one last chance
- Screenshot/video-worthy gameplay
- "Don't give up!" feeling

### **COMBO SYSTEM**
- **Combo Counter**: Tracks kills without missing shots
- **Combo Multiplier**: Every 10 kills = +0.1x score multiplier (up to 3x)
- **Combo Break**: 3 seconds without kill = reset to 1x
- **Combo Rewards**:
  - 25 kills = Common booster
  - 50 kills = Uncommon booster
  - 100 kills = Rare booster
- **Visual**: Combo counter in top corner, glows when high

### **RAGE METER** (Alternative to auto-boosters)
- Bar fills as you kill enemies (1% per kill)
- At 100%, can activate "ARTILLERY STRIKE"
- **Artillery Strike**:
  - Hits all lanes
  - 50 damage per lane
  - Pushes all lines +10%
  - Clears most enemies
- **Strategic**: Save for emergency or use aggressively?

### **PERFECT WAVE BONUS**
- **Condition**: Complete wave without lines dropping below 50%
- **Reward**: 
  - +500 bonus points
  - Extra booster choice
  - "PERFECT!" banner
- **Purpose**: Encourage aggressive play

---

## 🎨 VISUAL DESIGN

### **Art Style**
- **Clean, Modern, Neon Aesthetic**
- Cyberpunk/arcade vibes
- High contrast colors
- Particle effects heavy
- Smooth animations

### **Color Palette**

#### **UI Colors**
- **Player Territory**: Cool Blue (#00D9FF)
- **Neutral Zone**: Gray (#6B7280)
- **Enemy Territory**: Angry Red (#FF3366)
- **War Lines**: Glowing neon (player blue vs enemy red)

#### **Enemy Colors**
- Red Grunts: #FF4444
- Blue Tanks: #4488FF
- Yellow Speedsters: #FFD700
- Green Healers: #44FF44 (glowing)
- Purple Splitters: #AA44FF

#### **Booster Colors**
- Common: White glow
- Uncommon: Blue glow
- Rare: Purple glow
- Epic: Orange glow
- Legendary: Gold glow

### **Visual Effects**

#### **War Line Animation**
- Glowing, pulsing line
- Particle trail when moving
- Screen shake when moving dramatically
- Color intensifies based on position
- Danger pulse when near base

#### **Shooting Effects**
- Muzzle flash on turret
- Bullet tracer trails
- Impact sparks
- Enemy death explosion
- Shell casings (subtle detail)

#### **Territory Effects**
- Background color gradient based on zone
- Intensity increases in enemy territory
- Particle effects in background
- Scanlines/grid overlay

#### **Booster Effects**
- Glow aura around booster crates
- Pickup burst effect
- Active booster icon above turret
- Screen border glow (color-coded)
- Unique visual per booster

#### **Damage Numbers**
- Floating damage text on hits
- Bigger for critical/booster damage
- Combo counter on multi-kills
- "+500 PERFECT WAVE!" text

### **Screen Composition**
```
┌─────────────────────────────────┐
│    SCORE: 45,230  COMBO: 32x    │ Top Bar
├─────────────────────────────────┤
│  👾👾👾  │  👾👾   │   👾👾👾  │ Enemy Zone (Red)
│          │         │           │
│    ━━    │   ━━    │    ━━     │ War Lines
│          │         │           │
│          │   🔫    │           │ Player Zone (Blue)
│  [⚡15s] │         │           │ Active Booster
├─────────────────────────────────┤
│   [L]    │   [M]   │    [R]    │ Lane Controls
│  💎💎💎  │ [RAGE]  │  ❤️❤️❤️   │ Booster/Health
└─────────────────────────────────┘
```

---

## 🔊 AUDIO DESIGN

### **Music**
- **Menu**: Chill electronic, ambient
- **Gameplay**: Fast-paced electronic, pumping bass
- **Last Stand**: Intense, dramatic orchestral + electronic
- **Boss Waves**: Heavy, epic
- **Victory**: Triumphant fanfare

### **SFX (Sound Effects)**

#### **Shooting**
- Turret fire: "Pew pew" laser sound
- Hit: Satisfying impact thud
- Kill: Explosion pop

#### **Enemies**
- Spawn: Portal whoosh
- Death: Satisfying pop/explosion
- Healer Warning: Urgent alert beep

#### **War Lines**
- Line Push Up: Positive "whoosh" up
- Line Push Down: Negative "whoosh" down
- Line Critical: Danger alarm
- Wave Complete: Victory chime

#### **Boosters**
- Pickup: Power-up sound
- Activation: Unique sound per booster
- Nuke: Massive explosion
- Shield: Energy shield hum

#### **UI**
- Lane Switch: Quick bleep
- Button Press: Click
- Menu Navigate: Soft beep
- Achievement: Fanfare

### **Audio Feedback Priority**
1. Critical warnings (healer, line danger)
2. Player actions (shooting, booster)
3. Enemy feedback (death, spawn)
4. Ambient/music

---

## 📱 UI/UX ELEMENTS

### **Main HUD**
- **Top Bar**:
  - Score (left)
  - Combo counter (right)
  - Wave number (center)
- **Active Booster Display**:
  - Icon + name
  - Timer countdown
  - Visual glow
- **Lane Indicators**:
  - Highlight active lane
  - War line position bars
- **Health/Lives** (if using lives system)

### **Pre-Wave Screen**
- "WAVE 5" announcement
- Enemy preview icons
- "TAP TO START" button
- Countdown timer

### **Post-Wave Screen**
- "WAVE COMPLETE!"
- Points earned this wave
- Booster choice: [A] [B] [C]
- Stats: Kills, Accuracy, Perfect Bonus
- "NEXT WAVE" button

### **Booster Selection**
- 3 random boosters shown
- Icon + name + rarity indicator
- Tap to select
- 10 second timer (auto-select random if no choice)

### **Game Over Screen**
- "GAME OVER"
- Final Score (large)
- Wave Reached
- Stats:
  - Total Kills
  - Highest Combo
  - Boosters Used
  - Perfect Waves
- Buttons:
  - [PLAY AGAIN]
  - [MAIN MENU]
  - [SHARE SCORE]

### **Pause Menu**
- Resume
- Restart
- Settings
- Quit to Menu

### **Settings**
- Music Volume
- SFX Volume
- Control Scheme (A/B/C)
- Booster Mode (Auto/Inventory)
- Particle Effects (Low/High)

---

## 📊 META PROGRESSION (Optional Long-Term)

### **Account Progression**

#### **Level System**
- Gain XP from kills and wave completion
- Level up = Cosmetic unlocks
- No gameplay advantages (fair for all)

#### **Unlockables**
- **Turret Skins**: Different turret designs
- **Bullet Trails**: Different bullet effects
- **War Line Themes**: Different line styles
- **Victory Emotes**: Celebration animations
- **Profile Badges**: Achievement icons

#### **Daily Challenges**
- "Win 3 waves using only defensive boosters"
- "Reach wave 10 without using Legendary boosters"
- "Get 5 Perfect Waves in one run"
- Reward: Cosmetic currency

#### **Achievements**
- Wave milestones (10, 25, 50, 100)
- Score milestones (10k, 50k, 100k)
- Specific actions:
  - "Nuke Party": Use 5 nukes in one game
  - "Comeback King": Trigger Last Stand 3 times and win
  - "Perfectionist": Get 10 Perfect Waves
  - "Collector": Use every booster type

#### **Leaderboards**
- **Global**: All-time high scores
- **Friends**: Beat your friends
- **Weekly**: Fresh competition
- **Wave Reached**: Who got furthest

### **Booster Collection**
- "Pokédex" style collection
- Track boosters found/used
- Stats per booster:
  - Times used
  - Enemies killed with it
  - Favorite (most used)

---

## 💻 TECHNICAL SPECIFICATIONS

### **Platform Requirements**
- **Mobile**: iOS 12+, Android 8+
- **Screen**: Portrait orientation, 9:16 to 9:21 ratio
- **Performance**: 60 FPS target
- **Size**: <50MB download

### **Technology Stack** (Suggestions)
- **Framework**: React (as per hackathon requirements)
- **Physics**: Simple collision detection
- **Particles**: Canvas-based particle system
- **Audio**: Web Audio API
- **Storage**: LocalStorage for settings/progress
- **Analytics**: Track player metrics

### **Performance Optimization**
- Object pooling for enemies/bullets
- Sprite batching
- Particle limits (max 200 on screen)
- LOD (Level of Detail) for distant objects
- Reduce effects on low-end devices

### **File Structure**
```
/src
  /components
    Game.tsx (main game loop)
    Lane.tsx (lane management)
    Enemy.tsx (enemy logic)
    Booster.tsx (booster system)
    UI.tsx (HUD elements)
  /utils
    collision.ts
    spawning.ts
    difficulty.ts
  /assets
    /audio
    /images
  /styles
    game.css
  index.tsx (main file for submission)
```

---

## 🚀 DEVELOPMENT PRIORITIES

### **Phase 1: Core Mechanics (MVP)**
✅ Must Have:
1. 3-lane system
2. War line tug-of-war
3. Basic shooting
4. 2 enemy types (Grunt, Tank)
5. Territory zones
6. Basic UI (score, lines)
7. Wave progression
8. Game over condition

### **Phase 2: Depth**
⚡ Should Have:
1. All 5 enemy types
2. 10 core boosters (Common/Uncommon)
3. Last Stand mechanic
4. Combo system
5. Boss waves
6. Visual polish (particles, effects)
7. Sound effects

### **Phase 3: Polish**
💎 Nice to Have:
1. All 30+ boosters
2. Booster synergies
3. Achievement system
4. Tutorial
5. Settings menu
6. Music tracks
7. Advanced VFX

### **Phase 4: Juice**
🎨 Extra Polish:
1. Cosmetics
2. Daily challenges
3. Leaderboards
4. Social sharing
5. Replay system
6. Meta progression

---

## 🎯 SUCCESS METRICS

### **Addictiveness Indicators**
- **Session Length**: Target 10+ minutes
- **Retention**: 60%+ return next day
- **Restart Rate**: High restarts = "one more try"
- **Wave Progress**: Most players reach wave 10+
- **Booster Engagement**: Players use 80%+ of boosters

### **Social Sharing Triggers**
- High score achievements
- Clutch Last Stand comebacks
- Perfect wave streaks
- Legendary booster moments
- Boss defeats

### **Judging Criteria Alignment**

#### **Product Quality & Execution**
- Smooth 60 FPS
- No crashes/bugs
- Complete game loop
- Professional UI

#### **Technical Implementation**
- Clean code structure
- Efficient performance
- Scalable architecture
- Well-commented

#### **Design Execution**
- Clear visual hierarchy
- Satisfying feedback
- Intuitive controls
- Polished animations

#### **Game Mechanics**
- Unique tug-of-war system
- Strategic depth (3 lanes)
- Risk/reward (territory)
- Skill expression

#### **Uniqueness**
- NOT another match-3 or memory game
- Novel booster variety
- Comeback mechanics
- Territory control twist

#### **Social Proof**
- Shareable moments
- "One more try" loop
- Leaderboard competitive
- Viral potential

---

## 📝 SUBMISSION CHECKLIST

### **Required Files**
- ✅ Index.tsx (main game file)
- ✅ Any asset files (images, audio)
- ✅ README with setup instructions
- ✅ Instructions for any additional files

### **Marketing Materials**
- ✅ X/Twitter post showcasing game
- ✅ Video trailer (screen recording)
- ✅ 3 gameplay screenshots
- ✅ Google Drive link with all files

### **Video Trailer Content** (30-60 seconds)
1. Title card: "PUSH"
2. Core mechanic: War lines moving
3. Lane switching action
4. Booster showcase (Nuke explosion!)
5. Last Stand clutch moment
6. High score screen
7. Call to action: "Can you reach wave 50?"

### **Screenshots to Capture**
1. **Gameplay**: All 3 lanes with war lines visible
2. **Booster Action**: Nuke/Orbital Cannon explosion
3. **Last Stand**: Red screen, intense moment

---

## 🎊 FINAL NOTES

### **Why This Will Win**
1. **Unique Mechanic**: War line tug-of-war is fresh
2. **Strategic Depth**: 3 lanes + territory = thoughtful gameplay
3. **Accessibility**: One-tap controls, easy to learn
4. **Skill Ceiling**: Combo management, booster timing
5. **"One More Try"**: Clear progress, always room to improve
6. **Viral Moments**: Last Stand comebacks, perfect shots
7. **Visual Appeal**: Neon aesthetic, particle effects
8. **Endless Content**: Procedural difficulty scaling

### **Judges Will Notice**
- NOT a generic fruit matcher
- Actual strategic decision-making
- Complete game loop with progression
- Professional presentation
- Thoughtful design choices
- Replayability built-in

### **Development Tips**
- Start with Phase 1 MVP
- Test war line feel early (most critical mechanic)
- Tune difficulty curve carefully
- Juice the feedback (VFX, SFX, screen shake)
- Playtest with others for balance
- Record good moments for trailer

---

## 🔗 LINKS & RESOURCES

### **Inspiration Games**
- Swipe Brick Breaker (mobile physics)
- Archero (roguelike boosters)
- Vampire Survivors (power escalation)
- Plants vs Zombies (lane management)

---

**Document Version**: 1.0  
**Last Updated**: December 27, 2024  
**Status**: Ready for Development 🚀

---

## **GOOD LUCK WITH THE HACKATHON! 🎮**