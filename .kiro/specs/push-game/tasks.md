# Implementation Plan

- [ ] 1. Core Game Structure and State Machine
  - [ ] 1.1 Set up GameSandbox component with all useState hooks for game state
    - Create gameState ('menu' | 'playing' | 'gameover'), score, wave, tick states
    - Create activeLane, warLines array, enemies array, bullets array states
    - Create combo, comboMultiplier, lastUpdate timestamp states
    - _Requirements: 1.1, 1.2_

  - [ ] 1.2 Implement game state screens (Menu, Playing, GameOver)
    - Render Menu screen with "PUSH" title and "TAP TO START" button
    - Render GameOver screen with final score, wave reached, and "PLAY AGAIN" button
    - Conditional rendering based on gameState value
    - _Requirements: 1.1, 1.5_

  - [ ] 1.3 Implement game loop using setTimeout and state updates
    - Create updateGame function that processes all game logic per tick
    - Use setTimeout to schedule next tick (50ms = 20 FPS)
    - Trigger loop start when gameState changes to 'playing'
    - _Requirements: 1.2_

- [ ] 2. Three-Lane System and Controls
  - [ ] 2.1 Create visual lane layout with three columns
    - Render three vertical lane dividers using Tailwind flex/grid
    - Add background color zones (player blue, neutral gray, enemy red)
    - Display war line indicator in each lane
    - _Requirements: 2.1, 3.1_

  - [ ] 2.2 Implement lane switching via tap/click detection
    - Add onClick/onTouchStart handler to game area
    - Calculate tap position relative to container width
    - Set activeLane based on which third was tapped (0, 1, or 2)
    - Highlight active lane with distinct visual indicator
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 11.1_

  - [ ] 2.3 Implement turret display and movement
    - Render turret emoji/icon at bottom of active lane
    - Add transition animation when switching lanes
    - Apply cyan glow effect to turret
    - _Requirements: 4.1, 10.2_

- [ ] 3. War Line Tug-of-War System
  - [ ] 3.1 Implement war line rendering and positioning
    - Render horizontal line in each lane at warLines[lane]% position
    - Color code based on position (green > 50%, yellow 30-50%, red < 30%)
    - Add pulse animation when in danger zone (< 30%)
    - _Requirements: 3.1, 3.4, 3.5_

  - [ ] 3.2 Implement war line push/pull mechanics
    - Create function to push line up when enemy killed (2-6% based on type)
    - Create function to pull line down when enemy reaches it (3-8% based on type)
    - Clamp war line values between 0 and 100
    - _Requirements: 3.2, 3.3_

  - [ ] 3.3 Implement win/lose conditions based on war lines
    - Check if any war line <= 10% for game over
    - Check if all war lines >= 90% for wave complete
    - Trigger appropriate state transitions
    - _Requirements: 1.3, 1.4_

- [ ] 4. Auto-Shooting Turret and Bullets
  - [ ] 4.1 Implement auto-shoot mechanic
    - Fire bullet every 6 ticks (300ms) in active lane
    - Track lastShootTick to manage fire rate
    - Create bullet object with id, lane, y position
    - _Requirements: 4.1_

  - [ ] 4.2 Implement bullet movement and rendering
    - Move bullets upward each tick (y -= 5)
    - Render bullets as small white rectangles
    - Remove bullets when y < 0 (off screen)
    - _Requirements: 4.3, 4.4_

  - [ ] 4.3 Implement bullet-enemy collision detection
    - Check each bullet against enemies in same lane
    - Use simple rectangle overlap detection
    - Apply damage on collision, remove bullet
    - Display impact effect on hit
    - _Requirements: 4.2, 4.3, 4.5_

- [ ] 5. Enemy System - Basic Grunt
  - [ ] 5.1 Implement enemy spawning logic
    - Spawn enemies at random lanes at y=0 (top)
    - Control spawn rate based on wave (every 20-40 ticks)
    - Generate unique IDs for each enemy
    - _Requirements: 5.1_

  - [ ] 5.2 Implement enemy movement
    - Move enemies downward each tick based on speed
    - Different speeds per enemy type
    - Check if enemy reaches war line position
    - _Requirements: 5.1_

  - [ ] 5.3 Implement enemy rendering
    - Display enemy emoji with colored background
    - Size based on enemy type
    - Position based on lane and y coordinate
    - _Requirements: 5.6_

  - [ ] 5.4 Implement enemy death and war line push
    - Remove enemy when HP <= 0
    - Push war line up based on enemy type
    - Add points to score
    - Display death animation/effect
    - _Requirements: 3.2, 6.2, 10.1_

- [ ] 6. Additional Enemy Types
  - [ ] 6.1 Implement Tank enemy (50 HP, slow, +6% push)
    - Add tank configuration to enemy types
    - Render larger with blue color and shield emoji
    - Slower movement speed (0.5x)
    - _Requirements: 5.2_

  - [ ] 6.2 Implement Speedster enemy (10 HP, fast, +2% push)
    - Add speedster configuration to enemy types
    - Render smaller with yellow color and lightning emoji
    - Faster movement speed (2x)
    - _Requirements: 5.3_

  - [ ] 6.3 Implement Healer enemy (20 HP, -8% pull on reach)
    - Add healer configuration with negative line effect
    - Render with green color and heart emoji
    - Add warning indicator when healer spawns
    - Priority target visual distinction
    - _Requirements: 5.4, 5.5_

  - [ ] 6.4 Implement progressive enemy introduction
    - Waves 1-2: Grunts only
    - Wave 3+: Add Speedsters
    - Wave 4+: Add Tanks
    - Wave 5+: Add Healers
    - _Requirements: 7.5_

- [ ] 7. Score and Combo System
  - [ ] 7.1 Implement score display and updates
    - Display score prominently at top of screen
    - Format with locale string for readability
    - Update score on enemy kills with type-based points
    - _Requirements: 6.1, 6.2_

  - [ ] 7.2 Implement combo counter and multiplier
    - Track consecutive kills in combo state
    - Increase multiplier by 0.1x every 10 kills (max 3x)
    - Apply multiplier to score gains
    - Display combo counter with visual emphasis
    - _Requirements: 6.3, 6.4_

  - [ ] 7.3 Implement combo timeout reset
    - Track lastKillTick timestamp
    - Reset combo to 0 if 60 ticks (3s) pass without kill
    - Reset multiplier to 1x on combo break
    - _Requirements: 6.5_

- [ ] 8. Wave Progression System
  - [ ] 8.1 Implement wave display and advancement
    - Display current wave number on screen
    - Advance wave when all war lines reach 90%+
    - Reset war lines to 50% on wave complete
    - _Requirements: 7.1, 1.4_

  - [ ] 8.2 Implement difficulty scaling per wave
    - Increase enemy spawn rate by 10% per wave
    - Increase enemy HP by 5% per wave
    - Adjust spawn timing calculations
    - _Requirements: 7.2, 7.3_

  - [ ] 8.3 Implement boss waves (every 5 waves)
    - Spawn boss enemy on waves 5, 10, 15, etc.
    - Boss has 200+ HP, slow speed, +15% line push
    - Render boss larger with purple color
    - _Requirements: 7.4_

- [ ] 9. Booster System
  - [ ] 9.1 Implement booster spawning and rendering
    - 10% chance to spawn booster on enemy death
    - Render booster as gold/amber colored pickup
    - Position booster at enemy death location
    - Booster falls slowly or stays in place
    - _Requirements: 8.1_

  - [ ] 9.2 Implement booster collection via bullet hit
    - Check bullet collision with boosters
    - Activate booster effect on collection
    - Remove booster from field
    - Display pickup effect
    - _Requirements: 8.2_

  - [ ] 9.3 Implement Rapid Fire booster (3x fire rate)
    - Reduce shoot interval from 6 ticks to 2 ticks
    - Duration: 200 ticks (10 seconds)
    - Visual: Orange glow on turret
    - _Requirements: 8.3_

  - [ ] 9.4 Implement Double Damage booster (2x damage)
    - Multiply bullet damage by 2
    - Duration: 240 ticks (12 seconds)
    - Visual: Red glow on bullets
    - _Requirements: 8.3_

  - [ ] 9.5 Implement Freeze booster (slow enemies)
    - Reduce all enemy speeds to 30%
    - Duration: 160 ticks (8 seconds)
    - Visual: Blue tint on enemies
    - _Requirements: 8.3_

  - [ ] 9.6 Implement Multi-Lane Shot booster
    - Fire bullets in all 3 lanes simultaneously
    - Duration: 200 ticks (10 seconds)
    - Visual: Triple muzzle flash effect
    - _Requirements: 8.3_

  - [ ] 9.7 Implement Shield booster (prevent line push down)
    - War lines cannot decrease while active
    - Duration: 300 ticks (15 seconds)
    - Visual: Silver/metallic war lines
    - _Requirements: 8.3_

  - [ ] 9.8 Implement active booster display
    - Show booster icon and name when active
    - Display remaining duration as countdown or bar
    - Clear display when booster expires
    - _Requirements: 8.4, 8.5_

- [ ] 10. Last Stand Mechanic
  - [ ] 10.1 Implement Last Stand trigger condition
    - Detect when any war line reaches bottom 20%
    - Set lastStand state to true
    - Track lastStandEndTick (current tick + 200)
    - _Requirements: 9.1_

  - [ ] 10.2 Implement Last Stand effects
    - Double fire rate (3 ticks instead of 6)
    - Apply 25% bonus damage
    - Auto-expire after 10 seconds
    - _Requirements: 9.2, 9.4_

  - [ ] 10.3 Implement Last Stand visuals
    - Red pulsing border on game area
    - "HOLD THE LINE!" text overlay
    - Intensified visual effects
    - _Requirements: 9.3_

- [ ] 11. Visual Polish and Effects
  - [ ] 11.1 Implement damage numbers on enemy hits
    - Display floating "+10" text at hit location
    - Animate upward and fade out
    - Color based on damage amount
    - _Requirements: 10.3_

  - [ ] 11.2 Implement enemy death explosions
    - Brief explosion animation on enemy death
    - Size based on enemy type
    - Particle-like effect using multiple divs
    - _Requirements: 10.1_

  - [ ] 11.3 Implement screen shake on significant events
    - Shake on boss spawn, war line critical, big kills
    - Use CSS transform with random offset
    - Brief duration (100-200ms)
    - _Requirements: 10.4_

  - [ ] 11.4 Apply neon/cyberpunk visual theme
    - Add glow effects using box-shadow
    - Use cyan, magenta, purple accent colors
    - Apply gradient backgrounds
    - Ensure high contrast for visibility
    - _Requirements: 10.5_

- [ ] 12. Mobile Optimization and Final Polish
  - [ ] 12.1 Ensure touch controls work properly
    - Test onTouchStart alongside onClick
    - Prevent default touch behaviors that interfere
    - Verify tap targets are 44px+ minimum
    - _Requirements: 11.1, 11.3_

  - [ ] 12.2 Verify 9:16 aspect ratio fit
    - Test game renders correctly in phone frame
    - Ensure no overflow or clipping issues
    - Adjust sizing if needed for different screen sizes
    - _Requirements: 11.2_

  - [ ] 12.3 Add final UI polish
    - Consistent typography and spacing
    - Clear visual hierarchy
    - Smooth transitions between states
    - Professional presentation
    - _Requirements: 11.4, 11.5_

  - [ ] 12.4 Performance optimization
    - Limit max entities on screen
    - Clean up off-screen entities promptly
    - Ensure smooth 20 FPS minimum
    - Test on lower-end devices if possible
    - _Requirements: Design constraints_
