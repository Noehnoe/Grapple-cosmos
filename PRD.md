# Product Requirements Document (PRD) for Grapple Cosmos

## 1. Introduction

### 1.1 Product Overview
Grapple Cosmos is a 2D platformer game where players control a stickman character using a grappling hook to navigate through space-themed levels. The game features multiple difficulty modes, a built-in level editor, and character customization options.

### 1.2 Purpose
This PRD outlines the requirements and specifications for the Grapple Cosmos game, ensuring all features are clearly defined and implemented correctly.

### 1.3 Scope
The product includes:
- Core gameplay mechanics (grappling, movement, physics)
- Multiple difficulty levels with procedurally generated content
- Level editor for user-created content
- Character customization system
- Menu system and UI

## 2. Objectives

### 2.1 Business Objectives
- Create an engaging, replayable platformer game
- Provide tools for user-generated content
- Offer customization to increase player engagement

### 2.2 User Objectives
- Enjoy challenging platforming gameplay
- Create and share custom levels
- Customize character appearance
- Progress through increasingly difficult levels

## 3. Features and Requirements

### 3.1 Core Gameplay

Grapple Cosmos centers on physics-based traversal using a grappling hook. Players swing, arc, and momentum-carry through space-themed obstacle courses. The core loop is: grapple a point, build momentum, release, land on or near the goal. Death resets to spawn without penalty, keeping the experience fast and iterative.

#### 3.1.1 Grappling Hook Mechanics
- **Requirement**: Players can click to shoot a grapple hook to purple grapple points
- **Distance Limit**: Maximum grapple distance of 600 pixels
- **Physics**: Realistic swinging physics with momentum conservation
- **Retraction**: Right-click to shorten the grapple line and swing faster

#### 3.1.2 Player Movement
- **Controls**: A/D keys for left/right movement
- **Physics**: Gravity, velocity, friction (damping coefficient: 0.98)
- **Reset**: R key to reset position on death

#### 3.1.3 Death Conditions
- **Obstacle Contact**: Touching lava pits or saw blades resets the player to spawn
- **Fall Boundary**: Falling below y > 4000 resets the player to spawn

#### 3.1.4 Advanced Physics
- **Friction Damping**: Horizontal velocity is multiplied by 0.98 each frame for natural deceleration
- **Radial Velocity Preservation**: When grappling, tangential (swinging) velocity is preserved while radial velocity is dampened, enabling realistic pendulum momentum

#### 3.1.5 Level Elements
- **Grapple Points**: Purple circles that players can hook to
- **Lava Pits**: Red rectangles that reset player on contact
- **Saw Blades**: Rotating obstacles that move in patterns and reset player on contact
- **Goal**: Green circle that advances to next level when reached
- **Spawn Point**: Starting position for each level

### 3.2 Difficulty Modes

#### 3.2.1 Easy Mode
- 3 levels
- Basic grapple points and obstacles
- Gravity: 0.6

#### 3.2.2 Medium Mode
- 5 levels
- Increased complexity
- Gravity: 0.65

#### 3.2.3 Hard Mode
- 10 levels
- Advanced patterns and obstacles
- Gravity: 0.7

#### 3.2.4 Super Hard Mode
- 15 levels
- Maximum difficulty
- Gravity: 0.8

### 3.3 Level Editor

#### 3.3.1 Tools
- Add Grapple Point: Click to place purple grapple points
- Add Lava Block: Click to place red lava rectangles
- Add Saw Blade: Click to place rotating saw obstacles
- Set Spawn: Click to set player starting position
- Set Goal: Click to set level completion goal

#### 3.3.2 Camera Controls
- WASD keys to pan the camera in editor mode

#### 3.3.3 Export/Import
- Export levels as JSON files
- Import custom JSON levels

### 3.4 Character Customization

#### 3.4.1 Hats
- None (default)
- Crown
- Top Hat
- Fedora

#### 3.4.2 Colors
- Color wheel picker
- Hex code input
- Random color generator

### 3.5 User Interface

#### 3.5.1 Main Menu
- Game title display
- Difficulty selection buttons
- Custom level import
- Shop access
- Editor access

#### 3.5.2 In-Game UI
- Current level display
- Difficulty indicator
- Quit button

#### 3.5.3 Win Screen
- Mission complete message
- Return to menu button

### 3.6 Visual Design

#### 3.6.1 Art Style
- Space theme with starfield background
- Neon colors (green, purple, magenta)
- Simple stickman character
- Geometric obstacles

#### 3.6.2 Animations
- Stickman walking animation
- Grappling pose (arms raised)
- Saw blade rotation
- Parallax star movement

## 4. Technical Requirements

### 4.1 Platform
- Web browser (HTML5 Canvas)
- Responsive design (fullscreen canvas)

### 4.2 Performance
- 60 FPS gameplay
- Smooth camera following
- Efficient collision detection

### 4.3 Browser Compatibility
- Modern browsers with Canvas support
- ES6+ JavaScript features

## 5. User Stories

### 5.1 Player Stories
- As a player, I want to swing through levels using a grappling hook so I can navigate challenging platforming sections
- As a player, I want multiple difficulty levels so I can choose appropriate challenges
- As a player, I want to create my own levels so I can share custom content
- As a player, I want to customize my character's appearance so I can personalize my experience

### 5.2 Technical Stories
- As a developer, I want efficient physics calculations so the game runs smoothly
- As a developer, I want modular code structure so features can be easily maintained
- As a developer, I want export/import functionality so users can share levels

## 6. Acceptance Criteria

### 6.1 Gameplay
- [ ] Grappling hook attaches to nearest valid point within range
- [ ] Player can swing and maintain momentum
- [ ] Collision detection works for all obstacles
- [ ] Level progression functions correctly
- [ ] All difficulty modes are playable

### 6.2 Editor
- [ ] All tools function as expected
- [ ] Camera panning works in editor
- [ ] Levels can be exported as JSON
- [ ] Imported levels load correctly

### 6.3 Customization
- [ ] All hat options display correctly
- [ ] Color picker updates character appearance
- [ ] Changes persist across game sessions

### 6.4 UI/UX
- [ ] Menu navigation is intuitive
- [ ] All buttons are functional
- [ ] Game provides clear feedback for actions

## 7. Future Enhancements

- Sound effects and background music
- Online level sharing system
- Achievement system
- Mobile touch controls
- Multiplayer modes
- Advanced physics options in editor

## 8. Risks and Assumptions

### 8.1 Assumptions
- Users have modern web browsers
- Canvas API is supported
- Users understand basic platformer controls

### 8.2 Risks
- Performance issues on low-end devices
- Browser compatibility issues
- Complex physics calculations may cause lag

## 9. Success Metrics

- User engagement (time spent playing)
- Level completion rates
- Custom level creation and sharing
- Positive user feedback

## 10. Timeline

### Phase 1: Core Gameplay (Completed)
- Basic movement and grappling
- Level system
- Win/lose conditions

### Phase 2: Editor and Customization (Completed)
- Level editor tools
- Character customization
- Import/export functionality

### Phase 3: Polish (Ongoing)
- UI improvements
- Performance optimization
- Bug fixes

### Phase 4: Future Features (Planned)
- Sound and music
- Online features
- Advanced customization