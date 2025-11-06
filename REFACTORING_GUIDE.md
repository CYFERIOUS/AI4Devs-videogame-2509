# Phaser 2.6.2 → Phaser 3 Refactoring Guide

## Executive Summary

This project is currently using **Phaser 2.6.2** (released in 2016) and should be migrated to **Phaser 3.x** (latest stable: 3.80+). Phaser 3 is a complete rewrite with significant architectural improvements, better performance, and modern JavaScript patterns.

## Current Architecture Analysis

### Strengths
- ✅ Modular design using IIFE pattern
- ✅ Separation of concerns (characters, enemies, platforms, etc.)
- ✅ State-based game flow
- ✅ Multiple input methods (keyboard, gamepad, virtual joystick)

### Areas for Improvement
- ⚠️ Global `game` object dependency
- ⚠️ Prototype-based state system (Phaser 2 pattern)
- ⚠️ Mixed physics systems (ARCADE + P2JS)
- ⚠️ Outdated API patterns
- ⚠️ No ES6 modules or modern JavaScript features

## Key Differences: Phaser 2 vs Phaser 3

### 1. **State System → Scene System**

**Phaser 2:**
```javascript
var Play = {};
Play.Main = function(game){};
Play.Main.prototype = {
  preload: function(){},
  create: function(){},
  update: function(){}
};
game.state.add("play", Play.Main);
game.state.start("play");
```

**Phaser 3:**
```javascript
class PlayScene extends Phaser.Scene {
  constructor() {
    super({ key: 'PlayScene' });
  }
  
  preload() {}
  create() {}
  update() {}
}

// In game config:
scene: [PlayScene]
```

### 2. **Game Configuration**

**Phaser 2:**
```javascript
var config = {
  width: 1200,
  height: 720,
  renderer: Phaser.AUTO,
  parent: 'phaser-DANE-game',
  transparent: false,
  antialias: true,
  forceSetTimeOut: true
};
var game = new Phaser.Game(config);
```

**Phaser 3:**
```javascript
const config = {
  type: Phaser.AUTO,
  width: 1200,
  height: 720,
  parent: 'phaser-DANE-game',
  backgroundColor: '#000000',
  physics: {
    default: 'arcade',
    arcade: {
      gravity: { y: 400 },
      debug: false
    }
  },
  scene: [InitScene, MenuScene, PlayScene, WinScene, LooseScene, CreditScene]
};
const game = new Phaser.Game(config);
```

### 3. **Physics System**

**Phaser 2:**
```javascript
game.physics.startSystem(Phaser.Physics.ARCADE);
game.physics.startSystem(Phaser.Physics.P2JS);
game.physics.arcade.enable(sprite);
sprite.body.gravity.y = 400;
```

**Phaser 3:**
```javascript
// Configured in game config
this.physics.add.existing(sprite);
sprite.body.setGravityY(400);
// OR use physics group
this.physics.add.group();
```

### 4. **Sprite Creation**

**Phaser 2:**
```javascript
var sprite = game.add.sprite(x, y, 'key');
game.physics.arcade.enable(sprite);
sprite.anchor.set(0.5, 0.5);
```

**Phaser 3:**
```javascript
const sprite = this.add.sprite(x, y, 'key');
this.physics.add.existing(sprite);
sprite.setOrigin(0.5, 0.5);
```

### 5. **Input System**

**Phaser 2:**
```javascript
cursors = game.input.keyboard.createCursorKeys();
jumpButton = game.input.keyboard.addKey(Phaser.Keyboard.SPACEBAR);
game.input.onDown.add(callback, this);
```

**Phaser 3:**
```javascript
this.cursors = this.input.keyboard.createCursorKeys();
this.spaceKey = this.input.keyboard.addKey('SPACE');
this.input.on('pointerdown', callback, this);
```

### 6. **Groups**

**Phaser 2:**
```javascript
platforms = game.add.group();
platforms.enableBody = true;
var platform = platforms.create(x, y, 'key');
```

**Phaser 3:**
```javascript
// Static group
this.platforms = this.add.group();

// Physics group
this.platforms = this.physics.add.staticGroup();
const platform = this.platforms.create(x, y, 'key');
```

### 7. **Collisions**

**Phaser 2:**
```javascript
game.physics.arcade.collide(sprite1, sprite2);
game.physics.arcade.collide(sprite, group);
game.physics.arcade.collide(sprite1, sprite2, callback);
```

**Phaser 3:**
```javascript
this.physics.add.collider(sprite1, sprite2);
this.physics.add.collider(sprite, group);
this.physics.add.collider(sprite1, sprite2, callback);
```

### 8. **Animations**

**Phaser 2:**
```javascript
sprite.animations.add('run', [10,11,12,13,14,15,16], 12, true);
sprite.play('run');
```

**Phaser 3:**
```javascript
this.anims.create({
  key: 'run',
  frames: this.anims.generateFrameNumbers('spriteKey', { start: 10, end: 16 }),
  frameRate: 12,
  repeat: -1
});
sprite.play('run');
```

### 9. **Scale Manager**

**Phaser 2:**
```javascript
game.scale.fullScreenScaleMode = Phaser.ScaleManager.EXACT_FIT;
game.scale.startFullScreen();
```

**Phaser 3:**
```javascript
this.scale.scaleMode = Phaser.Scale.FIT;
this.scale.startFullscreen();
```

### 10. **Sound**

**Phaser 2:**
```javascript
var sound = game.sound.play('key');
sound.loopFull(0.6);
```

**Phaser 3:**
```javascript
const sound = this.sound.add('key', { loop: true, volume: 0.6 });
sound.play();
```

## Migration Strategy

### Phase 1: Setup & Configuration

1. **Update package.json**
```json
{
  "dependencies": {
    "phaser": "^3.80.0"
  }
}
```

2. **Update HTML**
```html
<!-- Remove old Phaser 2 -->
<!-- <script src="static-lib/phaser.min.js"></script> -->

<!-- Add Phaser 3 -->
<script src="node_modules/phaser/dist/phaser.min.js"></script>
```

3. **Create new game entry point**
   - Replace `z-main.js` with modern Phaser 3 config
   - Convert states to scenes

### Phase 2: Core Refactoring

#### 2.1 Convert States to Scenes

**Before (z-initStates.js):**
```javascript
var Play = {};
Play.Main = function(game){};
Play.Main.prototype = {
  preload: function(){
    Zgame.preload();
  },
  create: function(){
    Zgame.create();
  },
  update: function(){
    Zgame.update();
  }
};
```

**After (scenes/PlayScene.js):**
```javascript
export class PlayScene extends Phaser.Scene {
  constructor() {
    super({ key: 'PlayScene' });
  }

  preload() {
    // Load assets
  }

  create() {
    // Initialize game objects
    this.initStages();
    this.loadGlobal();
  }

  update() {
    // Game loop
    this.updateCollisions();
    this.updateInput();
  }
}
```

#### 2.2 Refactor Module Pattern to ES6 Classes

**Before (characters.js):**
```javascript
var Characters = (function (Emittor,Audios) {
  var mainCharacter = function (bot) {
    this.robot = game.add.sprite(game.world.centerX, 130, bot);
    game.physics.arcade.enable(this.robot);
    // ...
  };
  return {
    createCharacters: preloadImagesCharacters,
    setMainCharacter: mainCharacter
  };
})(Emittor, Audios);
```

**After (classes/Character.js):**
```javascript
export class Character {
  constructor(scene, characterKey) {
    this.scene = scene;
    this.characterKey = characterKey;
    this.create();
  }

  create() {
    this.robot = this.scene.add.sprite(
      this.scene.scale.width / 2, 
      130, 
      this.characterKey
    );
    this.scene.physics.add.existing(this.robot);
    this.robot.body.setCollideWorldBounds(true);
    this.robot.body.setBounceY(0.2);
    this.robot.body.setGravityY(400);
    
    this.setupAnimations();
  }

  setupAnimations() {
    this.scene.anims.create({
      key: 'idle',
      frames: this.scene.anims.generateFrameNumbers(this.characterKey, { start: 0, end: 2 }),
      frameRate: 12,
      repeat: -1
    });
    // ... other animations
  }

  moveLeft() {
    this.robot.x -= 10;
    this.robot.play('run');
    this.robot.setFlipX(true);
  }
}
```

#### 2.3 Refactor Physics Collisions

**Before (objectCollider.js):**
```javascript
var generalCollide = function () {
  var hitPlatform1 = game.physics.arcade.collide(robot, platforms);
  var hitPlatform2 = game.physics.arcade.collide(dog, platforms);
};
```

**After:**
```javascript
class CollisionManager {
  constructor(scene) {
    this.scene = scene;
    this.setupColliders();
  }

  setupColliders() {
    // General collisions
    this.scene.physics.add.collider(this.scene.robot, this.scene.platforms);
    this.scene.physics.add.collider(this.scene.dog, this.scene.platforms);
    
    // Stage-specific collisions
    this.scene.physics.add.collider(
      this.scene.emitter1, 
      this.scene.robot, 
      () => this.onRobotHitLeft()
    );
  }

  onRobotHitLeft() {
    // Handle collision
  }
}
```

#### 2.4 Refactor Input Handling

**Before (keyboard.js):**
```javascript
var Keyboard = (function () {
  var controlK = function() {
    if (cursors.left.isDown) {
      Characters.moveRobot("moveLeft");
    }
  };
  return { controlK: controlK };
})();
```

**After (input/KeyboardController.js):**
```javascript
export class KeyboardController {
  constructor(scene, character) {
    this.scene = scene;
    this.character = character;
    this.cursors = this.scene.input.keyboard.createCursorKeys();
    this.spaceKey = this.scene.input.keyboard.addKey('SPACE');
  }

  update() {
    if (this.cursors.left.isDown) {
      this.character.moveLeft();
    } else if (this.cursors.right.isDown) {
      this.character.moveRight();
    }
    
    if (Phaser.Input.Keyboard.JustDown(this.spaceKey)) {
      this.character.jump();
    }
  }
}
```

### Phase 3: Modern JavaScript Patterns

#### 3.1 Use ES6 Modules

**Before:**
- Global variables
- IIFE modules
- Script concatenation

**After:**
```javascript
// main.js
import { PlayScene } from './scenes/PlayScene.js';
import { MenuScene } from './scenes/MenuScene.js';

const config = {
  // ...
  scene: [MenuScene, PlayScene]
};

const game = new Phaser.Game(config);
```

#### 3.2 Use Classes Instead of Prototypes

Convert all module patterns to ES6 classes for better maintainability.

#### 3.3 Use Constants

```javascript
// config/GameConfig.js
export const GAME_CONFIG = {
  WIDTH: 1200,
  HEIGHT: 720,
  GRAVITY: 400,
  CHARACTER_SPEED: 10
};
```

### Phase 4: Specific Component Refactoring

#### 4.1 Emitters

**Before:**
```javascript
emitter = game.add.emitter(initialX, initialY, 1);
emitter.makeParticles(enemyName, [0,1,2,3,4], 1, true, true);
emitter.start(false, 8000, 400);
```

**After:**
```javascript
const emitter = this.add.particles(initialX, initialY, enemyName, {
  frame: [0, 1, 2, 3, 4],
  speed: { min: -300, max: 300 },
  scale: { start: 1, end: 0 },
  lifespan: 8000,
  quantity: 400
});
```

#### 4.2 Groups

**Before:**
```javascript
platforms = game.add.group();
platforms.enableBody = true;
var platform = platforms.create(x, y, 'key');
platform.body.immovable = true;
```

**After:**
```javascript
this.platforms = this.physics.add.staticGroup();
const platform = this.platforms.create(x, y, 'key');
// Static groups are immovable by default
```

#### 4.3 Text

**Before:**
```javascript
var text = game.add.text(x, y, 'Hello', { fontSize: '32px' });
```

**After:**
```javascript
const text = this.add.text(x, y, 'Hello', {
  fontSize: '32px',
  fontFamily: 'Arial'
});
```

## Recommended Project Structure

```
AXENGOAT/
├── src/
│   ├── main.js                 # Game entry point
│   ├── config/
│   │   └── GameConfig.js       # Game configuration
│   ├── scenes/
│   │   ├── InitScene.js
│   │   ├── MenuScene.js
│   │   ├── PlayScene.js
│   │   ├── WinScene.js
│   │   ├── LooseScene.js
│   │   └── CreditScene.js
│   ├── classes/
│   │   ├── Character.js
│   │   ├── Enemy.js
│   │   ├── Dog.js
│   │   └── Platform.js
│   ├── managers/
│   │   ├── CollisionManager.js
│   │   ├── StageManager.js
│   │   └── AudioManager.js
│   ├── input/
│   │   ├── KeyboardController.js
│   │   ├── GamepadController.js
│   │   └── VirtualJoystickController.js
│   └── utils/
│       ├── Timer.js
│       └── TextHelper.js
├── assets/
│   ├── images/
│   ├── sounds/
│   └── fonts/
├── index.html
├── package.json
└── webpack.config.js (or vite.config.js)
```

## Step-by-Step Migration Checklist

### Week 1: Foundation
- [ ] Update package.json to Phaser 3
- [ ] Create new project structure
- [ ] Set up build system (Webpack/Vite)
- [ ] Convert game config
- [ ] Convert InitScene

### Week 2: Core Scenes
- [ ] Convert MenuScene
- [ ] Convert PlayScene structure
- [ ] Convert WinScene, LooseScene, CreditScene

### Week 3: Game Components
- [ ] Refactor Character class
- [ ] Refactor Enemy classes
- [ ] Refactor Platform system
- [ ] Refactor CollisionManager

### Week 4: Input & Polish
- [ ] Refactor KeyboardController
- [ ] Refactor GamepadController
- [ ] Refactor VirtualJoystickController
- [ ] Refactor AudioManager
- [ ] Test all input methods

### Week 5: Testing & Optimization
- [ ] Test all game states
- [ ] Fix physics issues
- [ ] Optimize performance
- [ ] Cross-browser testing
- [ ] Mobile device testing

## Breaking Changes to Watch For

1. **No more `game.world`** → Use `this.scale.width/height`
2. **No more `game.time.desiredFps`** → Use `fps: 30` in config
3. **Animation API completely changed** → Use `this.anims.create()`
4. **Groups work differently** → Use `this.physics.add.group()` or `staticGroup()`
5. **Input events changed** → Use `this.input.on()` instead of `game.input.onDown.add()`
6. **Scale manager API changed** → Use `this.scale` methods
7. **Sound API changed** → Use `this.sound.add()` and `play()`

## Performance Improvements in Phaser 3

- ✅ Better WebGL rendering
- ✅ Improved physics performance
- ✅ Better memory management
- ✅ Scene management system
- ✅ Built-in object pooling
- ✅ Better mobile performance

## Additional Recommendations

1. **Use TypeScript** (optional but recommended)
   - Better type safety
   - Better IDE support
   - Easier refactoring

2. **Use a bundler** (Webpack/Vite)
   - ES6 modules
   - Code splitting
   - Better asset management

3. **Add unit tests** (Jest/Mocha)
   - Test game logic
   - Test collision detection
   - Test input handling

4. **Use Phaser 3 plugins**
   - Virtual Joystick plugin
   - Health Bar plugin
   - Other community plugins

## Resources

- [Phaser 3 Documentation](https://photonstorm.github.io/phaser3-docs/)
- [Phaser 3 Examples](https://phaser.io/examples)
- [Phaser 3 Migration Guide](https://github.com/photonstorm/phaser3-docs/blob/master/source/migration-guide.md)
- [Phaser 3 Forum](https://phaser.discourse.group/)

## Example: Complete Scene Refactor

See `REFACTORING_EXAMPLES.md` for complete code examples of refactored scenes and components.

