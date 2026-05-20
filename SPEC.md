# Flappy Bird - Game Specification

## Project Overview
- **Type**: Browser-based arcade game (single HTML file)
- **Core functionality**: Flappy Bird clone where player controls a bird navigating through gaps in pipes
- **Target users**: Casual gamers

## Visual Specification

### Canvas Setup
- Canvas size: 400x600 pixels (responsive)
- Background: Animated gradient sky (day theme)
- Render loop: 60 FPS using requestAnimationFrame

### Game Elements
1. **Bird**
   - Pixelated yellow bird with wing animation
   - Size: 34x24 pixels
   - Rotation based on velocity (-30° up to +90° down)
   - 3-frame wing animation

2. **Pipes**
   - Width: 52 pixels
   - Gap between pipes: 140 pixels
   - Color: Green (#73bf2e) with darker border
   - Cap on top/bottom of each pipe segment

3. **Ground**
   - Scrolling ground at bottom (100px height)
   - Green grass (#73bf2e) with dirt layer (#8b5a2b)

4. **UI Elements**
   - Score display: Large white text with black outline, centered top
   - Game over panel: Semi-transparent overlay with score and medal
   - Start screen: Title and "Click to Start" prompt

### Color Palette
- Sky: #70c5ce (light blue)
- Bird body: #f7dc6f (yellow)
- Bird beak: #e74c3c (red)
- Bird wing: #f4d03f (darker yellow)
- Pipes: #73bf2e (green)
- Ground: #73bf2e / #8b5a2b
- Text: White (#ffffff) with black outline

## Audio Specification

### Sound Effects (Web Audio API)
1. **Flap sound**: Short sine wave chirp (440Hz -> 880Hz, 100ms)
2. **Score sound**: Pleasant ding (880Hz sine, 150ms)
3. **Hit sound**: Low thud (100Hz square, 200ms)
4. **Swoosh sound**: Whoosh for game over (white noise, 300ms)

### Audio Context
- Initialize on first user interaction (click/keypress)
- Resume context if suspended

## Interaction Specification

### Controls
- **Left Click (LKM)**: Jump/flap
- **Spacebar**: Jump/flap
- **Enter**: Restart game (after game over)

### Game States
1. **Start**: Bird bobs up/down, waiting for input
2. **Playing**: Active gameplay with pipe generation
3. **Game Over**: Collision detected, show score panel

## Game Mechanics

### Bird Physics
- Gravity: 0.5 pixels/frame²
- Jump velocity: -8 pixels/frame
- Terminal velocity: 12 pixels/frame
- Starting position: x=80, y=300

### Pipe Generation
- Spawn interval: Every 90 frames (~1.5 seconds)
- Horizontal speed: 3 pixels/frame
- Random gap Y position: 120 to 360
- Remove pipes when off-screen (x < -52)

### Collision Detection
- Bird hitbox: Rectangle with padding (4px smaller)
- Collision with pipes (top and bottom segments)
- Collision with ground (y > 500)
- Collision with ceiling (y < 0)

### Scoring
- +1 point when bird passes pipe center
- High score saved to localStorage
- Medal system: Bronze (>10), Silver (>20), Gold (>30)

## Acceptance Criteria
1. Game starts on first click/keypress
2. Bird responds to LKM and Spacebar with immediate flap
3. Pipes spawn and scroll smoothly from right to left
4. Score increments when passing pipes
5. Sound plays on flap, score, and collision
6. Game over screen shows when colliding
7. Game restarts on Enter key
8. High score persists across sessions
9. Smooth 60 FPS performance