# Requirements Document

## Introduction

PUSH is a fast-paced, portrait-mode lane defense shooter for the Scrolly No-Code Game Jam. Players defend three lanes against enemy waves while managing dynamic territory control through a "war line" tug-of-war system. The game features strategic lane switching, multiple enemy types, and power-up boosters. Built as a single React component using only React hooks and Tailwind CSS, fitting within a 9:16 phone frame.

## Glossary

- **War_Line**: A horizontal indicator in each lane representing territorial control, moving up when enemies are killed and down when enemies reach it
- **Lane**: One of three vertical columns (Left, Middle, Right) where enemies spawn and travel
- **Turret**: The player's auto-firing weapon positioned at the bottom of the active lane
- **Territory_Zone**: Screen regions divided into Player Zone (bottom), Neutral Zone (middle), and Enemy Zone (top)
- **Booster**: Power-up items that provide temporary combat advantages when collected
- **Wave**: A timed period of enemy spawns with increasing difficulty
- **Last_Stand**: Emergency mode triggered when a war line reaches critical danger level
- **Combo**: Consecutive kills without missing, providing score multipliers

## Requirements

### Requirement 1: Core Game Loop

**User Story:** As a player, I want to experience a complete game loop with clear start, play, and end states, so that I can enjoy a full gaming session.

#### Acceptance Criteria

1. WHEN the player taps the start button, THE Game_System SHALL initialize all three War_Lines at 50% position and begin Wave 1.
2. WHILE the game is active, THE Game_System SHALL continuously spawn enemies and process player actions.
3. WHEN any War_Line reaches the bottom 10% of the screen, THE Game_System SHALL trigger Game Over state and display final score.
4. WHEN all three War_Lines reach the top 10% of the screen simultaneously, THE Game_System SHALL complete the current wave and advance to the next wave.
5. WHEN Game Over occurs, THE Game_System SHALL display a restart button that resets all game state to initial values.

### Requirement 2: Three-Lane System

**User Story:** As a player, I want to switch between three lanes to defend against enemies, so that I can strategically manage multiple threats.

#### Acceptance Criteria

1. THE Game_System SHALL display three distinct vertical lanes (Left, Middle, Right) occupying equal screen width.
2. WHEN the player taps the left third of the game area, THE Game_System SHALL switch the active Turret to the Left lane within 50 milliseconds.
3. WHEN the player taps the middle third of the game area, THE Game_System SHALL switch the active Turret to the Middle lane within 50 milliseconds.
4. WHEN the player taps the right third of the game area, THE Game_System SHALL switch the active Turret to the Right lane within 50 milliseconds.
5. THE Game_System SHALL visually highlight the currently active lane with a distinct color or glow effect.

### Requirement 3: War Line Tug-of-War Mechanic

**User Story:** As a player, I want to see visual progress of my territorial control in each lane, so that I understand my performance at a glance.

#### Acceptance Criteria

1. THE Game_System SHALL display one War_Line per lane as a horizontal indicator showing current territorial position.
2. WHEN an enemy is killed, THE Game_System SHALL push that lane's War_Line upward by 2-6% based on enemy type.
3. WHEN an enemy reaches the War_Line, THE Game_System SHALL push that lane's War_Line downward by 3-8% based on enemy type.
4. THE Game_System SHALL render War_Lines with color coding indicating danger level (green for safe, yellow for caution, red for danger).
5. WHILE a War_Line is in the bottom 20% of the screen, THE Game_System SHALL display visual danger indicators for that lane.

### Requirement 4: Auto-Shooting Turret

**User Story:** As a player, I want my turret to automatically fire at enemies, so that I can focus on lane management strategy.

#### Acceptance Criteria

1. WHILE the game is active, THE Turret SHALL automatically fire one projectile every 300 milliseconds in the active lane.
2. THE Turret SHALL deal 10 base damage per projectile hit.
3. WHEN a projectile collides with an enemy, THE Game_System SHALL reduce that enemy's HP by the projectile damage value.
4. THE Game_System SHALL display visible bullet tracers traveling from Turret to target.
5. WHEN a projectile hits an enemy, THE Game_System SHALL display an impact visual effect.

### Requirement 5: Enemy Types

**User Story:** As a player, I want to face different enemy types with unique behaviors, so that gameplay remains challenging and varied.

#### Acceptance Criteria

1. THE Game_System SHALL spawn Red Grunt enemies with 10 HP, medium speed, and +2% War_Line push on kill.
2. THE Game_System SHALL spawn Blue Tank enemies with 50 HP, slow speed, and +6% War_Line push on kill.
3. THE Game_System SHALL spawn Yellow Speedster enemies with 10 HP, fast speed (2x grunt), and +2% War_Line push on kill.
4. THE Game_System SHALL spawn Green Healer enemies with 20 HP that cause -8% War_Line pull when reaching the line.
5. WHEN a Green Healer spawns, THE Game_System SHALL display a warning indicator to alert the player.
6. THE Game_System SHALL visually distinguish each enemy type through color and size.

### Requirement 6: Score and Combo System

**User Story:** As a player, I want to earn points and build combos, so that I feel rewarded for skillful play.

#### Acceptance Criteria

1. THE Game_System SHALL display the current score prominently at the top of the screen.
2. WHEN an enemy is killed, THE Game_System SHALL add points based on enemy type (Grunt: 10, Tank: 50, Speedster: 20, Healer: 100).
3. THE Game_System SHALL track consecutive kills as a combo counter.
4. WHEN the combo reaches multiples of 10, THE Game_System SHALL increase the score multiplier by 0.1x up to maximum 3x.
5. WHEN 3 seconds pass without a kill, THE Game_System SHALL reset the combo counter and multiplier to base values.

### Requirement 7: Wave Progression

**User Story:** As a player, I want waves to increase in difficulty, so that I experience escalating challenge.

#### Acceptance Criteria

1. THE Game_System SHALL display the current wave number on screen.
2. WHEN a wave completes, THE Game_System SHALL increase enemy spawn rate by 10% for the next wave.
3. WHEN a wave completes, THE Game_System SHALL increase enemy HP by 5% for the next wave.
4. WHEN Wave 6 or any multiple of 5 thereafter begins, THE Game_System SHALL spawn a Boss enemy with 200+ HP.
5. THE Game_System SHALL introduce new enemy types progressively (Grunts only in Wave 1-2, add Speedsters in Wave 3, add Tanks in Wave 4, add Healers in Wave 5+).

### Requirement 8: Booster System

**User Story:** As a player, I want to collect power-ups that enhance my abilities, so that I can turn the tide of battle.

#### Acceptance Criteria

1. THE Game_System SHALL spawn Booster items randomly when enemies are killed (10% chance).
2. WHEN the player's bullets hit a Booster item, THE Game_System SHALL activate that booster's effect immediately.
3. THE Game_System SHALL include at least 5 booster types: Rapid Fire (3x fire rate), Double Damage, Freeze (slow enemies), Multi-Lane Shot, and Shield (prevent line push down).
4. WHILE a booster is active, THE Game_System SHALL display the booster icon and remaining duration.
5. THE Game_System SHALL limit booster duration to 8-15 seconds based on booster power level.

### Requirement 9: Last Stand Mechanic

**User Story:** As a player, I want a comeback opportunity when near defeat, so that I can experience clutch moments.

#### Acceptance Criteria

1. WHEN any War_Line reaches the bottom 20% of the screen, THE Game_System SHALL trigger Last_Stand mode for 10 seconds.
2. WHILE Last_Stand is active, THE Turret SHALL fire at double rate (150ms between shots).
3. WHILE Last_Stand is active, THE Game_System SHALL display red screen border and "HOLD THE LINE!" text.
4. WHILE Last_Stand is active, THE Turret SHALL deal 25% bonus damage.
5. WHEN Last_Stand ends and the War_Line is still in danger zone, THE Game_System SHALL allow normal gameplay to continue until Game Over condition.

### Requirement 10: Visual Feedback and Polish

**User Story:** As a player, I want satisfying visual feedback for my actions, so that the game feels responsive and engaging.

#### Acceptance Criteria

1. WHEN an enemy dies, THE Game_System SHALL display an explosion or death animation.
2. WHEN the player switches lanes, THE Game_System SHALL animate the turret movement.
3. THE Game_System SHALL display floating damage numbers when enemies take damage.
4. WHEN a War_Line moves significantly, THE Game_System SHALL apply subtle screen shake effect.
5. THE Game_System SHALL use a neon/cyberpunk color palette with high contrast for visibility.

### Requirement 11: Mobile-First Controls

**User Story:** As a mobile player, I want intuitive touch controls, so that I can play comfortably on my phone.

#### Acceptance Criteria

1. THE Game_System SHALL respond to both mouse clicks and touch taps for lane switching.
2. THE Game_System SHALL fit entirely within a 9:16 aspect ratio container.
3. THE Game_System SHALL use touch-friendly button sizes (minimum 44px tap targets).
4. THE Game_System SHALL prevent accidental double-taps from causing unintended actions.
5. THE Game_System SHALL display all UI elements within safe areas avoiding screen edges.
