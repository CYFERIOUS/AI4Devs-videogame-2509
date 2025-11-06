# Phaser 3 Refactoring Examples

This document contains complete refactored examples showing how to convert Phaser 2 code to Phaser 3.

## Example 1: Main Game Entry Point

### Before (z-main.js)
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

game.state.add("init", Init.Main);
game.state.add("story", Story.Main);
game.state.add("menu", Menu.Main);
game.state.add("play", Play.Main);
game.state.add("loose", Loose.Main);
game.state.add("win", Win.Main);
game.state.add("credit", Credit.Main);

game.state.start("init");
```

### After (src/main.js)
```javascript
import { InitScene } from './scenes/InitScene.js';
import { StoryScene } from './scenes/StoryScene.js';
import { MenuScene } from './scenes/MenuScene.js';
import { PlayScene } from './scenes/PlayScene.js';
import { LooseScene } from './scenes/LooseScene.js';
import { WinScene } from './scenes/WinScene.js';
import { CreditScene } from './scenes/CreditScene.js';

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
  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH
  },
  scene: [InitScene, StoryScene, MenuScene, PlayScene, LooseScene, WinScene, CreditScene]
};

const game = new Phaser.Game(config);
```

## Example 2: Play Scene

### Before (z-initStates.js + z-game.js)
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

// z-game.js
var Zgame = (function (...) {
  function preload(){
    game.physics.startSystem(Phaser.Physics.P2JS);
    game.physics.startSystem(Phaser.Physics.ARCADE);
    game.time.desiredFps = 30;
    // ... preload assets
  }
  
  function create(){
    Stage.initStages();
    loadGlobal();
    cursors = game.input.keyboard.createCursorKeys();
    jumpButton = game.input.keyboard.addKey(Phaser.Keyboard.SPACEBAR);
  }
  
  function update(){
    CollideManager.general();
    Platform.blockUpdater();
    // ... update logic
  }
  
  return { preload, create, update };
})();
```

### After (src/scenes/PlayScene.js)
```javascript
import { StageManager } from '../managers/StageManager.js';
import { CollisionManager } from '../managers/CollisionManager.js';
import { Character } from '../classes/Character.js';
import { PlatformManager } from '../managers/PlatformManager.js';
import { KeyboardController } from '../input/KeyboardController.js';
import { GamepadController } from '../input/GamepadController.js';
import { VirtualJoystickController } from '../input/VirtualJoystickController.js';

export class PlayScene extends Phaser.Scene {
  constructor() {
    super({ key: 'PlayScene' });
    this.stageSelector = 1;
    this.isMobile = false;
  }

  preload() {
    // Assets are loaded in InitScene or a dedicated LoadScene
    // This method can be empty if assets are preloaded
  }

  create() {
    // Initialize managers
    this.stageManager = new StageManager(this);
    this.collisionManager = new CollisionManager(this);
    this.platformManager = new PlatformManager(this);
    
    // Initialize stages
    this.stageManager.initStages();
    this.loadGlobal();
    
    // Setup input
    this.setupInput();
    
    // Initialize timer
    this.timer = this.time.addEvent({
      delay: 1000,
      callback: this.updateTimer,
      callbackScope: this,
      loop: true
    });
  }

  setupInput() {
    // Detect input method
    if (this.input.gamepad && this.input.gamepad.total > 0) {
      this.inputController = new GamepadController(this, this.character);
    } else if (this.isMobile) {
      this.inputController = new VirtualJoystickController(this, this.character);
    } else {
      this.inputController = new KeyboardController(this, this.character);
    }
  }

  loadGlobal() {
    this.stageManager.loadStage(this.stageSelector);
  }

  update() {
    // Update collisions
    this.collisionManager.update();
    
    // Update platforms
    this.platformManager.update();
    
    // Update input
    if (this.inputController) {
      this.inputController.update();
    }
    
    // Stage-specific updates
    this.updateStageLogic();
  }

  updateStageLogic() {
    switch (this.stageSelector) {
      case 1:
        this.updateStage1();
        break;
      case 2:
        this.updateStage2();
        break;
      case 3:
        this.updateStage3();
        break;
    }
  }

  updateStage1() {
    this.platformManager.activeEmissionLevel1();
    this.collisionManager.stageOne();
    // Update emitter positions
    if (this.emitter1 && this.sickBoy) {
      this.emitter1.y = this.sickBoy.y;
    }
    if (this.emitter2 && this.peresozin) {
      this.emitter2.y = this.peresozin.y;
    }
  }

  updateTimer() {
    // Timer logic
  }
}
```

## Example 3: Character Class

### Before (characters.js)
```javascript
var Characters = (function (Emittor, Audios) {
  var mainCharacter = function (bot) {
    this.speed = 10;
    this.robot = game.add.sprite(game.world.centerX, 130, bot);
    game.physics.arcade.enable(this.robot);
    this.robot.anchor.set(0.8, 0.8);
    this.robot.animations.add('idle', [0,1,2], 12, true);
    this.robot.animations.add('run', [10,11,12,13,14,15,16], 12, true);
    this.robot.animations.add('turbo', [20,21,22,23,24,25,26,27], 12, true);
    this.robot.body.collideWorldBounds = true;
    this.robot.body.bounce.y = 0.2;
    this.robot.body.gravity.y = 400;
    this.robot.z = 5;
    return this.robot;
  };

  function moveLeft() {
    this.robot.x -= speed;
    this.robot.body.checkCollision.left = true;
    collideLeft();
    this.robot.body.enable = true;
    this.robot.play("run");
    this.robot.scale.x = -1;
  }

  function jumpEst() {
    if (game.time.now > jumpTimer) {
      this.robot.play('run');
      this.robot.body.velocity.y = -250;
      this.jumpTimer = game.time.now + 750;
    }
  }

  return {
    createCharacters: preloadImagesCharacters,
    setMainCharacter: mainCharacter,
    moveRobot: moveCharacter
  };
})(Emittor, Audios);
```

### After (src/classes/Character.js)
```javascript
export class Character {
  constructor(scene, characterKey) {
    this.scene = scene;
    this.characterKey = characterKey;
    this.speed = 10;
    this.jumpTimer = 0;
    this.jumpCooldown = 750;
    
    this.create();
    this.setupAnimations();
  }

  create() {
    // Create sprite
    this.robot = this.scene.add.sprite(
      this.scene.scale.width / 2,
      130,
      this.characterKey
    );

    // Enable physics
    this.scene.physics.add.existing(this.robot);
    this.robot.body.setCollideWorldBounds(true);
    this.robot.body.setBounceY(0.2);
    this.robot.body.setGravityY(400);
    
    // Set origin (replaces anchor)
    this.robot.setOrigin(0.8, 0.8);
    
    // Set depth (replaces z)
    this.robot.setDepth(5);
  }

  setupAnimations() {
    const anims = this.scene.anims;
    
    // Idle animation
    anims.create({
      key: `${this.characterKey}-idle`,
      frames: anims.generateFrameNumbers(this.characterKey, { start: 0, end: 2 }),
      frameRate: 12,
      repeat: -1
    });

    // Run animation
    anims.create({
      key: `${this.characterKey}-run`,
      frames: anims.generateFrameNumbers(this.characterKey, { start: 10, end: 16 }),
      frameRate: 12,
      repeat: -1
    });

    // Turbo animation
    anims.create({
      key: `${this.characterKey}-turbo`,
      frames: anims.generateFrameNumbers(this.characterKey, { start: 20, end: 27 }),
      frameRate: 12,
      repeat: -1
    });
  }

  moveLeft() {
    this.robot.x -= this.speed;
    this.robot.body.checkCollision.left = true;
    this.robot.body.enable = true;
    this.robot.play(`${this.characterKey}-run`, true);
    this.robot.setFlipX(true);
  }

  moveRight() {
    this.robot.x += this.speed;
    this.robot.body.checkCollision.right = true;
    this.robot.body.enable = true;
    this.robot.play(`${this.characterKey}-run`, true);
    this.robot.setFlipX(false);
  }

  jump() {
    const now = this.scene.time.now;
    if (now > this.jumpTimer) {
      this.robot.play(`${this.characterKey}-run`, true);
      this.robot.body.setVelocityY(-250);
      this.jumpTimer = now + this.jumpCooldown;
    }
  }

  turbo() {
    this.robot.play(`${this.characterKey}-turbo`, true);
    this.robot.body.checkCollision.down = false;
    this.robot.body.checkCollision.up = false;
  }

  idle() {
    this.robot.play(`${this.characterKey}-idle`, true);
    this.robot.body.checkCollision.down = true;
    this.robot.body.checkCollision.up = true;
    this.robot.body.setVelocityX(0);
  }

  moveToPointer(pointer, speed = 700) {
    this.scene.physics.moveToObject(this.robot, pointer, speed);
    this.updateFacing(pointer.x);
  }

  moveToXY(x, y, speed = 2000) {
    this.scene.physics.moveTo(this.robot, x, y, speed);
    this.updateFacing(x);
  }

  updateFacing(targetX) {
    if (targetX > this.robot.x) {
      this.robot.setFlipX(false);
    } else {
      this.robot.setFlipX(true);
    }
  }

  onCollideLeft(callback) {
    if (this.robot.body.touching.left) {
      callback();
    }
  }

  onCollideRight(callback) {
    if (this.robot.body.touching.right) {
      callback();
    }
  }
}
```

## Example 4: Collision Manager

### Before (objectCollider.js)
```javascript
var CollideManager = (function () {
  var generalCollide = function () {
    var hitPlatform1 = game.physics.arcade.collide(robot, platforms);
    var hitPlatform2 = game.physics.arcade.collide(dog, platforms);
  };

  var collideStage1 = function() {
    var hitPlatform3 = game.physics.arcade.collide(emitter1, platforms, Platform.collideBlockLeft);
    var hitPlatform4 = game.physics.arcade.collide(emitter2, platforms, Platform.collideBlockRight);
    var hitPlatform5 = game.physics.arcade.collide(emitter1, robot, Characters.lColliding);
    var hitPlatform6 = game.physics.arcade.collide(emitter2, robot, Characters.rColliding);
    // ... more collisions
  };

  return {
    general: generalCollide,
    stageOne: collideStage1,
    stageTwo: collideStage2,
    stageThree: collideStage3
  };
})();
```

### After (src/managers/CollisionManager.js)
```javascript
export class CollisionManager {
  constructor(scene) {
    this.scene = scene;
    this.colliders = [];
  }

  setupGeneralCollisions() {
    // General collisions that apply to all stages
    this.scene.physics.add.collider(
      this.scene.character.robot,
      this.scene.platformManager.platforms
    );
    
    this.scene.physics.add.collider(
      this.scene.dog,
      this.scene.platformManager.platforms
    );
  }

  setupStage1() {
    // Clear previous colliders
    this.clearColliders();

    // Emitter-platform collisions
    this.addCollider(
      this.scene.emitter1,
      this.scene.platformManager.platforms,
      () => this.scene.platformManager.collideBlockLeft()
    );

    this.addCollider(
      this.scene.emitter2,
      this.scene.platformManager.platforms,
      () => this.scene.platformManager.collideBlockRight()
    );

    // Emitter-character collisions
    this.addCollider(
      this.scene.emitter1,
      this.scene.character.robot,
      () => this.scene.character.onCollideLeft(() => this.onRobotHitLeft())
    );

    this.addCollider(
      this.scene.emitter2,
      this.scene.character.robot,
      () => this.scene.character.onCollideRight(() => this.onRobotHitRight())
    );

    // Enemy-platform collisions
    this.addCollider(this.scene.peresozin, this.scene.platformManager.platforms);
    this.addCollider(this.scene.sickBoy, this.scene.platformManager.platforms);

    // Emitter-emitter collisions
    this.addCollider(this.scene.emitter1, this.scene.emitter2);

    // Dog-emitter collisions
    this.addCollider(
      this.scene.dog,
      this.scene.emitter1,
      () => this.scene.dog.onBounce()
    );
    this.addCollider(
      this.scene.dog,
      this.scene.emitter2,
      () => this.scene.dog.onBounce()
    );
  }

  setupStage2() {
    this.clearColliders();
    // Similar pattern for stage 2
  }

  setupStage3() {
    this.clearColliders();
    // Similar pattern for stage 3
  }

  addCollider(obj1, obj2, callback = null) {
    const collider = this.scene.physics.add.collider(obj1, obj2, callback);
    this.colliders.push(collider);
    return collider;
  }

  clearColliders() {
    this.colliders.forEach(collider => {
      if (collider && collider.active) {
        collider.destroy();
      }
    });
    this.colliders = [];
  }

  onRobotHitLeft() {
    // Handle left collision
    this.scene.audioManager.playRobotHit();
    // Update emitter particles
    if (this.scene.emitter1) {
      this.scene.emitter1.forEachAlive(particle => {
        particle.body.setAccelerationX(-80);
        particle.body.setAccelerationY(30);
        particle.body.setVelocityX(-80);
      });
    }
    this.scene.character.robot.body.setVelocityX(-80);
  }

  onRobotHitRight() {
    // Handle right collision
    this.scene.audioManager.playRobotHit();
    // Update emitter particles
    if (this.scene.emitter2) {
      this.scene.emitter2.forEachAlive(particle => {
        particle.body.setAccelerationX(80);
        particle.body.setAccelerationY(30);
        particle.body.setVelocityX(80);
      });
    }
    this.scene.character.robot.body.setVelocityX(80);
  }

  update() {
    // Any per-frame collision checks can go here
  }
}
```

## Example 5: Platform Manager

### Before (platform.js)
```javascript
var Platform = (function (...) {
  var buildGroup = function() {
    platforms = game.add.group();
    platforms.enableBody = true;
    var ground = platforms.create(0, game.world.height - 32, 'ground');
    ground.scale.x = 800;
    ground.body.immovable = true;
  };

  var createPlatforms = function(tiles, pos, base, pila) {
    for (var i = 0; i < tiles; i++) {
      ledge3 = platforms.create(placeX, 200 + (35 * i), pila);
      ledge3.width = enemiesFloor;
      ledge3.body.immovable = true;
      ledge3.body.bounce.setTo(0.5, 0.5);
    }
  };

  return {
    groupPlatforms: buildGroup,
    createPlatforms: createPlatforms
  };
})();
```

### After (src/managers/PlatformManager.js)
```javascript
export class PlatformManager {
  constructor(scene) {
    this.scene = scene;
    this.platforms = null;
    this.blockContainerRight = [];
    this.blockContainerLeft = [];
  }

  createGroup() {
    // Create static physics group
    this.platforms = this.scene.physics.add.staticGroup();

    // Create ground
    const ground = this.platforms.create(
      0,
      this.scene.scale.height - 32,
      'ground'
    );
    ground.setScale(800, 1);
    ground.setName('piso0');

    // Create house floors
    const houseFloor2 = 450;
    const ledge2 = this.platforms.create(
      this.scene.scale.width / 2 - (houseFloor2 / 2),
      350,
      'piso2'
    );
    ledge2.setSize(houseFloor2, ledge2.height);
    ledge2.setName('piso2');
    ledge2.setAlpha(0);

    const houseFloor1 = 650;
    const ledge1 = this.platforms.create(
      this.scene.scale.width / 2 - (houseFloor1 / 2),
      510,
      'piso1'
    );
    ledge1.setSize(houseFloor1, ledge1.height);
    ledge1.setName('piso1');
    ledge1.setAlpha(0);
  }

  createPlatforms(tiles, pos, base, pila) {
    const enemiesFloor = base;
    const placeX = pos === 0 ? 0 : (pos - enemiesFloor);

    for (let i = 0; i < tiles; i++) {
      const platform = this.platforms.create(
        placeX,
        200 + (35 * i),
        pila
      );
      platform.setSize(enemiesFloor, platform.height);
      platform.setBounce(0.5, 0.5);

      if (placeX === 0) {
        platform.setName(`pila${i}`);
        this.blockContainerLeft.push(platform);
      } else {
        platform.setName(`pola${i}`);
        this.blockContainerRight.push(platform);
      }
    }
  }

  applyGravityRight(count) {
    for (let i = 0; i < count && i < this.blockContainerRight.length; i++) {
      const platform = this.blockContainerRight[i];
      platform.y += 2 + platform.height;
    }
    this.blockContainerRight.splice(0, count);
  }

  applyGravityLeft(count) {
    for (let i = 0; i < count && i < this.blockContainerLeft.length; i++) {
      const platform = this.blockContainerLeft[i];
      platform.y += 2 + platform.height;
    }
    this.blockContainerLeft.splice(0, count);
  }

  collideBlockLeft(emitter, platform) {
    // Handle collision logic
  }

  collideBlockRight(emitter, platform) {
    // Handle collision logic
  }

  update() {
    // Update platform logic
  }
}
```

## Example 6: Input Controllers

### Before (keyboard.js)
```javascript
var Keyboard = (function () {
  var controlK = function() {
    if (cursors.left.isDown) {
      Characters.moveRobot("moveLeft");
    }
    if (cursors.right.isDown) {
      Characters.moveRobot("moveRight");
    }
    if (jumpButton.isDown) {
      Characters.moveRobot("jumpEst");
    }
  };

  return { controlK: controlK };
})();
```

### After (src/input/KeyboardController.js)
```javascript
export class KeyboardController {
  constructor(scene, character) {
    this.scene = scene;
    this.character = character;
    this.setupKeys();
  }

  setupKeys() {
    this.cursors = this.scene.input.keyboard.createCursorKeys();
    this.spaceKey = this.scene.input.keyboard.addKey('SPACE');
    this.wKey = this.scene.input.keyboard.addKey('W');
    
    // Optional: Add key combinations
    this.shiftKey = this.scene.input.keyboard.addKey('SHIFT');
  }

  update() {
    const { cursors, shiftKey } = this;

    // Horizontal movement
    if (cursors.left.isDown) {
      this.character.moveLeft();
    } else if (cursors.right.isDown) {
      this.character.moveRight();
    }

    // Jump
    if (Phaser.Input.Keyboard.JustDown(this.spaceKey) || 
        Phaser.Input.Keyboard.JustDown(this.wKey)) {
      this.character.jump();
    }

    // Turbo mode
    if (shiftKey.isDown) {
      this.character.turbo();
    } else {
      this.character.idle();
    }

    // Mouse/pointer movement
    if (this.scene.input.activePointer.isDown) {
      const pointer = this.scene.input.activePointer;
      this.character.moveToPointer(pointer);
    }
  }
}
```

## Example 7: Emitter/Particles

### Before (emitter.js)
```javascript
var Emittor = (function () {
  var addEmitter = function (initialX, initialY, xfast, yfast, nomos, bounce, enemyName) {
    emitter = game.add.emitter(initialX, initialY, 1);
    emitter.name = nomos;
    emitter.enableBody = true;
    emitter.makeParticles(enemyName, [0,1,2,3,4], 1, true, true);
    emitter.start(false, 8000, 400);
    emitter.setXSpeed(xfast, yfast);
    emitter.setYSpeed(xfast, yfast);
    emitter.gravity = 150;
    emitter.bounce.setTo(bounce, 1);
    emitter.setAll("body.collideWorldBounds", true);
    game.physics.arcade.enable(emitter);
    return emitter;
  };

  return { emitor: addEmitter };
})();
```

### After (src/classes/ParticleEmitter.js)
```javascript
export class ParticleEmitter {
  constructor(scene, x, y, particleKey, config = {}) {
    this.scene = scene;
    this.x = x;
    this.y = y;
    this.particleKey = particleKey;
    this.config = {
      name: config.name || 'emitter',
      speedX: config.speedX || { min: -300, max: 300 },
      speedY: config.speedY || { min: -30, max: 30 },
      gravity: config.gravity || 150,
      bounce: config.bounce || 0.5,
      lifespan: config.lifespan || 8000,
      quantity: config.quantity || 400,
      frames: config.frames || [0, 1, 2, 3, 4],
      ...config
    };

    this.create();
  }

  create() {
    this.emitter = this.scene.add.particles(
      this.x,
      this.y,
      this.particleKey,
      {
        frame: this.config.frames,
        speed: {
          x: this.config.speedX,
          y: this.config.speedY
        },
        scale: { start: 1, end: 0 },
        lifespan: this.config.lifespan,
        quantity: this.config.quantity,
        gravityY: this.config.gravity,
        bounce: this.config.bounce,
        collideWorldBounds: true
      }
    );

    this.emitter.setName(this.config.name);
  }

  setXSpeed(min, max) {
    this.emitter.setSpeedX({ min, max });
  }

  setYSpeed(min, max) {
    this.emitter.setSpeedY({ min, max });
  }

  setPosition(x, y) {
    this.emitter.setPosition(x, y);
  }

  start() {
    this.emitter.start();
  }

  stop() {
    this.emitter.stop();
  }

  destroy() {
    this.emitter.destroy();
  }
}
```

## Example 8: Menu Scene

### Before (z-initStates.js)
```javascript
var Menu = {};
Menu.Main = function(game){};
Menu.Main.prototype = {
  preload: function(){
    CMenu.preloadMenu();
  },
  create: function(){
    CMenu.createMenu();
  },
  update: function(){
    CMenu.instructions();
    CMenu.overDad();
  }
};
```

### After (src/scenes/MenuScene.js)
```javascript
export class MenuScene extends Phaser.Scene {
  constructor() {
    super({ key: 'MenuScene' });
    this.selectedCharacter = null;
  }

  preload() {
    // Load menu assets
    this.load.image('background', 'images/backMenu.png');
    this.load.image('dad', 'images/dad.png');
    this.load.image('dadOver', 'images/dadOver.png');
    this.load.image('mom', 'images/mom.png');
    this.load.image('momOver', 'images/momOver.png');
    this.load.image('son', 'images/son.png');
    this.load.image('sonOver', 'images/sonOver.png');
    this.load.image('daughter', 'images/daughter.png');
    this.load.image('daughterOver', 'images/daughterOver.png');
    this.load.image('instructionsK', 'images/instructionsK.png');
    this.load.image('instructionsJ', 'images/instructionsJ.png');
    this.load.image('instructionsVJ', 'images/instructionsVJ.png');
  }

  create() {
    // Create background
    this.add.image(0, 0, 'background').setOrigin(0, 0);

    // Create character selection buttons
    this.createCharacterButtons();

    // Show instructions based on input method
    this.showInstructions();
  }

  createCharacterButtons() {
    const characters = [
      { key: 'dad', overKey: 'dadOver', x: 130, y: 150, name: 'dad' },
      { key: 'mom', overKey: 'momOver', x: 380, y: 150, name: 'mom' },
      { key: 'son', overKey: 'sonOver', x: 620, y: 150, name: 'son' },
      { key: 'daughter', overKey: 'daughterOver', x: 855, y: 150, name: 'daughter' }
    ];

    characters.forEach(char => {
      // Over sprite (hidden by default)
      const overSprite = this.add.image(char.x - 70, 15, char.overKey)
        .setAlpha(0)
        .setInteractive();

      // Main sprite
      const mainSprite = this.add.image(char.x, char.y, char.key)
        .setInteractive({ useHandCursor: true })
        .setData('name', char.name)
        .setData('overSprite', overSprite);

      // Hover effects
      mainSprite.on('pointerover', () => {
        mainSprite.setAlpha(0);
        overSprite.setAlpha(1);
      });

      mainSprite.on('pointerout', () => {
        mainSprite.setAlpha(1);
        overSprite.setAlpha(0);
      });

      // Click handler
      mainSprite.on('pointerdown', () => {
        this.selectedCharacter = mainSprite.getData('name');
        this.scene.start('PlayScene', { character: this.selectedCharacter });
      });
    });
  }

  showInstructions() {
    const centroid = this.scale.width / 2 - 250;
    let instructionKey = 'instructionsK';

    // Detect input method
    if (this.input.gamepad && this.input.gamepad.total > 0) {
      instructionKey = 'instructionsJ';
    } else if (this.sys.game.device.input.touch) {
      instructionKey = 'instructionsVJ';
    }

    this.add.image(centroid, 540, instructionKey);
  }
}
```

## Example 9: Scene Data Passing

### Passing data between scenes
```javascript
// In MenuScene
this.scene.start('PlayScene', { 
  character: 'dad',
  difficulty: 'normal'
});

// In PlayScene
init(data) {
  this.selectedCharacter = data.character || 'dad';
  this.difficulty = data.difficulty || 'normal';
}

create() {
  this.character = new Character(this, this.selectedCharacter);
  // ...
}
```

## Example 10: Audio Manager

### Before (audio.js)
```javascript
var Audios = (function () {
  var preloadAudio = function() {
    game.load.audio('comico', ['sounds/gameComic.mp3', 'sounds/gameComic.ogg']);
  };

  var stageAudio = function() {
    comico = game.sound.play('comico');
    comico.loopFull(0.6);
  };

  return { preloadAudio, stageAudio };
})();
```

### After (src/managers/AudioManager.js)
```javascript
export class AudioManager {
  constructor(scene) {
    this.scene = scene;
    this.sounds = new Map();
  }

  preload() {
    this.scene.load.audio('comico', [
      'sounds/gameComic.mp3',
      'sounds/gameComic.ogg'
    ]);
    // Load other sounds...
  }

  play(key, config = {}) {
    const soundConfig = {
      loop: config.loop || false,
      volume: config.volume || 1,
      ...config
    };

    if (!this.sounds.has(key)) {
      const sound = this.scene.sound.add(key, soundConfig);
      this.sounds.set(key, sound);
    }

    const sound = this.sounds.get(key);
    if (!sound.isPlaying) {
      sound.play(soundConfig);
    }
    return sound;
  }

  stop(key) {
    if (this.sounds.has(key)) {
      this.sounds.get(key).stop();
    }
  }

  stopAll() {
    this.sounds.forEach(sound => sound.stop());
  }

  setVolume(key, volume) {
    if (this.sounds.has(key)) {
      this.sounds.get(key).setVolume(volume);
    }
  }
}
```

These examples demonstrate the key patterns for migrating from Phaser 2 to Phaser 3. Use them as templates when refactoring your code.

