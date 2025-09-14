# 2D Platformer Game - Phoenix

A 2D platformer game built with Unity featuring a dragon warrior character with advanced movement mechanics, combat system, and multiple enemy types.

## 🎮 Game Features

### Player Mechanics
- **Advanced Movement**: Smooth horizontal movement with configurable speed
- **Jump System**: 
  - Configurable jump power
  - **Coyote Time**: Jump after leaving a platform edge
  - **Multiple Jumps**: Additional air jumps
  - **Wall Jumping**: Jump off walls with horizontal and vertical force
  - **Variable Jump Height**: Hold/release jump for different heights
- **Combat System**: Fireball attacks with cooldown system
- **Health System**: Health points with visual feedback and invincibility frames
- **Checkpoint System**: Respawn at checkpoints when dying

### Enemies
- **Melee Enemies**: Close-range combat with patrol behavior
- **Ranged Enemies**: Fireball-throwing enemies with line of sight
- **Patrol System**: Enemies move between waypoints with idle periods

### Traps & Hazards
- **Arrow Traps**: Projectile-based traps
- **Fire Traps**: Flame-based hazards
- **Spike Traps**: Static and moving spike hazards
- **Saw Traps**: Rotating blade hazards

### Audio & Visual
- **Sound System**: Background music and sound effects
- **Pixel Art Graphics**: High-quality character and environment sprites
- **Smooth Animations**: Character, enemy, and trap animations
- **Visual Effects**: Explosions, particles, and environmental effects

## 🎯 Controls

- **WASD / Arrow Keys**: Move left/right
- **Space**: Jump (hold for higher jump)
- **Left Mouse Button**: Attack with fireball
- **ESC**: Pause menu

## 🛠️ Technical Details

### Architecture
- **Modular Design**: Separated concerns with dedicated scripts for different systems
- **Object Pooling**: Efficient projectile management
- **Singleton Pattern**: Sound manager for global audio
- **Component System**: Health, movement, and combat as separate components

### Key Scripts
- `PlayerMovement.cs`: Handles all player movement mechanics
- `PlayerAttack.cs`: Manages combat and projectile system
- `Health.cs`: Universal health system with invincibility
- `EnemyPatrol.cs`: AI patrol behavior for enemies
- `SoundManager.cs`: Global audio management

### Unity Features Used
- 2D Physics and Colliders
- Animation System with State Machines
- Audio System
- Scene Management
- Prefab System
- Layer-based Collision Detection

## 📁 Project Structure

```
Assets/
├── Scripts/
│   ├── Player/          # Player-related scripts
│   ├── Enemy/           # Enemy AI and behavior
│   ├── Health/          # Health system
│   ├── Traps/           # Trap mechanics
│   └── Core/            # Core systems (Sound, etc.)
├── Animation/           # Animation controllers and clips
├── Audio/              # Sound effects and music
├── Sprites/            # All visual assets
├── Prefabs/            # Game object prefabs
└── Levels/             # Game scenes
```

## 🚀 Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/2D-Platformer-Game-Phoenix.git
   ```

2. **Open in Unity**:
   - Unity 2022.3 LTS or later
   - 2D Template recommended

3. **Build and Run**:
   - Open `Assets/Levels/Menu.unity`
   - Press Play to start the game

## 🎨 Assets

- **Character Sprites**: Dragon Warrior character with multiple animation states
- **Enemy Sprites**: Knight enemies with attack, movement, and death animations
- **Environment**: Factory-themed tiles and backgrounds
- **Effects**: Explosions, fireballs, and particle effects
- **UI Elements**: Health bars, menus, and HUD elements

## 📝 Credits

- **Character Art**: Dragon Warrior sprites from Graphictoon
- **Environment Art**: Pixel Art Platformer - Village Props
- **Audio**: Custom sound effects and background music

## 🔧 Development Notes

This project demonstrates:
- Advanced 2D platformer mechanics
- Clean, modular code architecture
- Unity best practices
- Object pooling for performance
- State machine-based animations
- Audio integration

## 📄 License

This project is for educational and portfolio purposes. Please respect the original asset licenses.

---

**Made with Unity 2022.3 LTS**
