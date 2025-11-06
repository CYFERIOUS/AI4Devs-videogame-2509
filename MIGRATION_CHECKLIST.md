# Phaser 2 → Phaser 3 Quick Migration Checklist

## API Changes Quick Reference

### Game Initialization
| Phaser 2 | Phaser 3 |
|----------|----------|
| `var game = new Phaser.Game(config)` | `const game = new Phaser.Game(config)` |
| `renderer: Phaser.AUTO` | `type: Phaser.AUTO` |
| `game.world.width` | `this.scale.width` or `scene.scale.width` |
| `game.world.height` | `this.scale.height` or `scene.scale.height` |
| `game.world.centerX` | `this.scale.width / 2` |
| `game.world.centerY` | `this.scale.height / 2` |

### States → Scenes
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.state.add("name", StateClass)` | `class MyScene extends Phaser.Scene` |
| `game.state.start("name")` | `this.scene.start('SceneName')` |
| `game.state.start("name", true, true)` | `this.scene.restart()` |
| `preload()`, `create()`, `update()`, `render()` | Same methods, but in Scene class |

### Sprites
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.add.sprite(x, y, key)` | `this.add.sprite(x, y, key)` |
| `sprite.anchor.set(0.5, 0.5)` | `sprite.setOrigin(0.5, 0.5)` |
| `sprite.scale.setTo(2, 2)` | `sprite.setScale(2, 2)` |
| `sprite.scale.x = -1` | `sprite.setFlipX(true)` |
| `sprite.z = 5` | `sprite.setDepth(5)` |
| `sprite.alpha = 0.5` | `sprite.setAlpha(0.5)` |

### Physics
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.physics.startSystem(Phaser.Physics.ARCADE)` | Configure in game config: `physics: { default: 'arcade' }` |
| `game.physics.arcade.enable(sprite)` | `this.physics.add.existing(sprite)` |
| `sprite.body.gravity.y = 400` | `sprite.body.setGravityY(400)` |
| `sprite.body.velocity.x = 100` | `sprite.body.setVelocityX(100)` |
| `sprite.body.velocity.y = -250` | `sprite.body.setVelocityY(-250)` |
| `sprite.body.bounce.y = 0.2` | `sprite.body.setBounceY(0.2)` |
| `sprite.body.collideWorldBounds = true` | `sprite.body.setCollideWorldBounds(true)` |
| `sprite.body.immovable = true` | Use static group or `sprite.body.setImmovable(true)` |
| `game.physics.arcade.collide(a, b)` | `this.physics.add.collider(a, b)` |
| `game.physics.arcade.collide(a, b, callback)` | `this.physics.add.collider(a, b, callback)` |
| `game.physics.arcade.moveToPointer(sprite, speed)` | `this.physics.moveTo(sprite, pointer.x, pointer.y, speed)` |
| `game.physics.arcade.moveToXY(sprite, x, y, speed)` | `this.physics.moveTo(sprite, x, y, speed)` |

### Groups
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.add.group()` | `this.add.group()` |
| `group.enableBody = true` | `this.physics.add.group()` (for physics) |
| `group.create(x, y, key)` | `group.create(x, y, key)` |
| Static platforms: `group` + `body.immovable` | `this.physics.add.staticGroup()` |

### Animations
| Phaser 2 | Phaser 3 |
|----------|----------|
| `sprite.animations.add('run', [0,1,2], 12, true)` | `this.anims.create({ key: 'run', frames: [...], frameRate: 12, repeat: -1 })` |
| `sprite.animations.add('run', frames, 12, true)` | `this.anims.create({ key: 'run', frames: this.anims.generateFrameNumbers('key', { start: 0, end: 2 }), frameRate: 12, repeat: -1 })` |
| `sprite.play('run')` | `sprite.play('run')` |
| `sprite.animations.play('run', true)` | `sprite.play('run', true)` |

### Input
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.input.keyboard.createCursorKeys()` | `this.input.keyboard.createCursorKeys()` |
| `game.input.keyboard.addKey(Phaser.Keyboard.SPACEBAR)` | `this.input.keyboard.addKey('SPACE')` |
| `key.isDown` | `key.isDown` |
| `Phaser.Keyboard.isDown(keyCode)` | `this.input.keyboard.checkDown(key, duration)` |
| `game.input.onDown.add(callback)` | `this.input.on('pointerdown', callback)` |
| `game.input.mousePointer.x` | `this.input.activePointer.x` |
| `sprite.inputEnabled = true` | `sprite.setInteractive()` |
| `sprite.events.onInputDown.add(callback)` | `sprite.on('pointerdown', callback)` |
| `sprite.input.pointerOver()` | `sprite.input.hitTestPointer(this.input.activePointer)` |

### Gamepad
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.input.gamepad.start()` | `this.input.gamepad.once('connected', ...)` |
| `game.input.gamepad.pad1` | `this.input.gamepad.gamepads[0]` |
| `pad1.connected` | `pad.isConnected` |
| `pad1.isDown(Phaser.Gamepad.BUTTON_0)` | `pad.A` (or check pad.buttons array) |

### Sound
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.load.audio('key', ['file.mp3', 'file.ogg'])` | `this.load.audio('key', ['file.mp3', 'file.ogg'])` |
| `game.sound.play('key')` | `this.sound.add('key').play()` |
| `sound.loopFull(0.6)` | `this.sound.add('key', { loop: true, volume: 0.6 }).play()` |
| `sound.stop()` | `sound.stop()` |

### Particles/Emitters
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.add.emitter(x, y, maxParticles)` | `this.add.particles(x, y, textureKey, config)` |
| `emitter.makeParticles(key, frames, quantity, ...)` | Configure in particles config object |
| `emitter.start(explode, lifespan, frequency)` | `emitter.start()` or configure in config |
| `emitter.setXSpeed(min, max)` | `emitter.setSpeedX({ min, max })` |
| `emitter.setYSpeed(min, max)` | `emitter.setSpeedY({ min, max })` |
| `emitter.gravity = 150` | `gravityY: 150` in config |
| `emitter.bounce.setTo(0.5, 1)` | `bounce: 0.5` in config |

### Scale/Display
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.scale.fullScreenScaleMode = Phaser.ScaleManager.EXACT_FIT` | `scale: { mode: Phaser.Scale.FIT }` in config |
| `game.scale.startFullScreen()` | `this.scale.startFullscreen()` |
| `game.scale.isFullScreen` | `this.scale.isFullscreen` |

### Text
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.add.text(x, y, 'text', style)` | `this.add.text(x, y, 'text', style)` |
| Style: `{ fontSize: '32px' }` | Style: `{ fontSize: '32px', fontFamily: 'Arial' }` |
| `text.setText('new text')` | `text.setText('new text')` |

### Time
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.time.desiredFps = 30` | `fps: { target: 30 }` in config |
| `game.time.now` | `this.time.now` |
| `game.time.events.add(delay, callback)` | `this.time.delayedCall(delay, callback)` |
| `game.time.events.loop(delay, callback)` | `this.time.addEvent({ delay, callback, loop: true })` |

### Camera
| Phaser 2 | Phaser 3 |
|----------|----------|
| `game.camera.x` | `this.cameras.main.x` |
| `game.camera.y` | `this.cameras.main.y` |
| `game.camera.follow(sprite)` | `this.cameras.main.startFollow(sprite)` |

## Common Patterns

### Creating a Scene
```javascript
export class MyScene extends Phaser.Scene {
  constructor() {
    super({ key: 'MyScene' });
  }

  preload() {
    // Load assets
  }

  create() {
    // Initialize
  }

  update() {
    // Game loop
  }
}
```

### Passing Data Between Scenes
```javascript
// Start scene with data
this.scene.start('NextScene', { data: 'value' });

// Receive data
init(data) {
  this.myData = data.data;
}
```

### Physics Group
```javascript
// Static group (for platforms)
this.platforms = this.physics.add.staticGroup();
this.platforms.create(x, y, 'platform');

// Dynamic group (for moving objects)
this.enemies = this.physics.add.group();
this.enemies.create(x, y, 'enemy');
```

### Collision Callbacks
```javascript
this.physics.add.collider(
  sprite1,
  sprite2,
  (obj1, obj2) => {
    // Collision callback
  }
);
```

### Animation Creation
```javascript
this.anims.create({
  key: 'run',
  frames: this.anims.generateFrameNumbers('spriteKey', {
    start: 0,
    end: 6
  }),
  frameRate: 12,
  repeat: -1  // -1 for infinite
});
```

## Migration Priority Order

1. ✅ **Game Config** - Update main game configuration
2. ✅ **Scenes** - Convert states to scenes (one at a time)
3. ✅ **Physics** - Update physics calls
4. ✅ **Sprites** - Update sprite creation and properties
5. ✅ **Groups** - Convert groups to Phaser 3 format
6. ✅ **Collisions** - Update collision detection
7. ✅ **Input** - Update input handling
8. ✅ **Animations** - Convert animation system
9. ✅ **Audio** - Update sound system
10. ✅ **Particles** - Convert emitters to particles

## Testing Checklist

After migrating each component:

- [ ] Scene loads without errors
- [ ] Sprites render correctly
- [ ] Physics works as expected
- [ ] Collisions detect properly
- [ ] Input responds correctly
- [ ] Animations play smoothly
- [ ] Audio plays correctly
- [ ] Mobile touch works (if applicable)
- [ ] Gamepad works (if applicable)
- [ ] Performance is acceptable

## Common Pitfalls

1. **Forgetting `this.` prefix** - All Phaser 3 methods need `this.` in scenes
2. **Using `game.` instead of `this.`** - No global game object in Phaser 3
3. **Wrong physics group type** - Use `staticGroup()` for platforms
4. **Animation key conflicts** - Use unique keys or prefix with sprite name
5. **Not destroying colliders** - Clean up colliders when changing scenes
6. **Scale vs World** - Use `this.scale.width` not `game.world.width`
7. **Input events** - Use `on()` instead of `add()` for events
8. **Particle config** - Particles use config object, not method chaining

## Need Help?

- Check `REFACTORING_GUIDE.md` for detailed explanations
- Check `REFACTORING_EXAMPLES.md` for complete code examples
- Visit [Phaser 3 Docs](https://photonstorm.github.io/phaser3-docs/)
- Check [Phaser 3 Examples](https://phaser.io/examples)

