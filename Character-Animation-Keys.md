# Overview
This is a full list of every animation key which a character can use. If you would like to learn more about implementing these animation keys, please read up on the [[JSON Format]] which is used to implement these animations.

# Contexts
Contexts are an important system which is used to add extra variations to the existing animations, based on the current context.
These are added as a prefix to the desired animations name, if you dont want to add a context, just use the base animations name

## Example
`"Idle"` = no context, generic, use when theres no matching context.

`"WaterIdle"` = Idle, when specifically in water.

## List of `State` Contexts

### `"Star"`
Used when the player is invincible, from a StarMan

### `"Water"`
Used when the player is underwater

### `"Wing"`
Used when the player has the wing powerup

## List of `Jump` Contexts

### `"Fling"`
Used for when the player gets flinged with the fling gizmo.

### `"Spring"`
Used when jumping off a Spring.

### `"Run"`
Used when running at the max speed.

### `"Jog"`
Used in-between `Walk` and `Run`.

### `"Star"`
Used when the player is invincible.

## List of `Power-Up` Contexts

### `"Small"`
Used when having collected no powerups

### `"Big"`
Used when having collected the `Super Mushroom` powerup

### `"Fire"`
Used when having collected the `Fire Flower` powerup

### `"Superball"`
Used when having collected the `Superball Flower` powerup

## Animations
## Important/Essential Animations
These animations are usually required to create a character without bugged animation behavior, and have no fallbacks. It is _HIGHLY_ recommended that your character has these animations, at the bare minimum.

### Idle
Plays when the character is standing still on the ground.
> Uses 'State' Context.

### Crouch
Plays when the character is crouched by holding **Down**.
> Uses 'State' Context.

### Move
Plays when the character is moving in anyway, and is additionally used specifically for pipe cutscenes.
> Uses 'State' Context.

### Jump
Plays when the character is airborne and rising.
> Uses 'State' Context.

### Skid
Plays when the character attempts to move in the opposite direction on the ground after accumulating enough speed. Additionally leaves behind particles when skidding.
> Uses 'State' Context.

### Climb
Plays when the character is grabbing onto a vine or otherwise climbable object.
> Uses NO Context.

### DieFall
Plays when your character dies.
> Uses NO Context.

### FaceForward
Used in the character selection screen.
> Uses NO Context.

### Pose
Plays in the character selection screen when the character is selected.
> Uses NO Context.

### Grow
Plays when the character grabs a power-up such as a Super Mushroom, Fire Flower or Superball Flower.
> Uses `Power-Up` Context.

### Attack
Plays when the character is throwing a fireball/superball after picking up a Fire/Superball Flower when pressing **Action**.
> **NOTE:** Only required for Fire/Superball.

> Uses NO Context.

### AirAttack
Plays when the character is airborne and throwing a fireball/superball after picking up a Fire/Superball Flower when pressing **Action**.
> **NOTE:** Only required for Fire/Superball.

> Uses 'State' Context.

### SwimAttack
Plays when the character is swimming and throwing a fireball/superball after picking up a Fire/Superball Flower when pressing **Action**.
> **NOTE:** Only required for Fire/Superball.

> Uses 'State' Context.

### SwimIdle
Plays when the character is in swimmable water and isn't grounded, but isn't performing any particular actions.

### SwimUp
Plays when the character is in swimmable water and rising from pressing **Jump**.

## Optional Animations
Aside from the basic animations which most characters have, there are several optional animations which can be added as well. Below is a list of every animation key for the player character, and what situations it appears in, along with its fallback.

A fallback animation simply determine what animation will play in its place if the animation it is trying to use is not defined. If the fallback isn't present, then it'll use its fallback if possible.

> In the case where you want different sprites to show up depending on if the player is facing the Left side, then use the `Left` animation key at the start of a given animation, an example would be `LeftStarRunJump`.

### Bump
Plays when the character bumps their head on a block.
> Fallback: None. If not present, the player will not play any animation upon hitting a block with their head.

### FlagSlide
Plays when the character is sliding down the flagpole.
> Fallback: `Climb`.

### DieFreeze
Plays when the character is defeated, but before they start moving and fall down.
> Fallback: `DieFall`.

### Pipe
Plays when the character is entering a Pipe from above or below.
> Fallback: `Idle`.

### PipeWalk
Plays when the character is entering a Pipe from the side.
> Fallback: `Walk`.

### LevelTransition
Used in the level transition screen (Only Applies to the Small sprite)
> Fallback: `Idle`

### Stunned
Used when stunned by Bowser Jr.'s stomp attack
> Fallback: `Idle`

### Shrink
Used when the player takes damage, and shrinks
> Fallback: `Grow`

> Uses `Power-Up` Context.

### PoseDoor
Plays when the character is in front of the end-of-level castle. Upon reaching the door, the character will freeze in place and let their animation play out in full before continuing to walk into the castle.
> Fallback: None. If not present, the character will not freeze in front of the castle to perform any animation, and simply walk in like normal.

### PoseToad
Plays when the character is interacting with the Toads. Upon reaching Toad, the character will freeze in place and let their animation play out in full.
> Fallback: None. If not present, the character will simply stand idle.

### PosePeach
Plays when the character is interacting with Peach. Upon reaching Peach the character will freeze in place and let their animation play out in full.
> Fallback: None. If not present, the character will simply stand idle.

## Optional Animations that use `State` Context

### Walk
Plays when the character is walking on the ground.
> Example: `WaterWalk`

> Fallback: `Move`.

### Jog
Used as an inbetween, between Walking and Running, while holding the run button
> Example: `StarJog`

> Fallback: `Walk`.

### Run
Plays when the character is running on the ground.
> Example: `StarRun`

> Fallback: `Move`.

### Kick
Plays when a character kicks any sort of object, most notably shells and bob-ombs.
> Example: `WingKick`

> Fallback: None. If not present, the character will not perform the animation whatsoever.

### Push
Plays when the character is continuously holding a direction towards a solid wall.
> Example: `WaterPush`

> Fallback: None. If not present, the character will not perform the animation whatsoever.

### LookUp
Plays when the character is looking upwards by holding **Up**.
> Example: `StarLookUp`

> Fallback: None. If not present, pressing Up will have no effect, and this behavior will be ignored.

## Optional `Attack` Animations

### IdleAttack
Plays when the character is attacking while standing still.
> Fallback: `Attack`.

> Uses 'State' Context

### MoveAttack
Plays when the character is attacking while moving at all.
> Fallback: `IdleAttack`.

> Uses 'State' Context

### WalkAttack
Plays when the character is attacking while walking.
> Fallback: `MoveAttack`.

> Uses 'State' Context

### RunAttack
Plays when the character is attacking while running.
> Fallback: `MoveAttack`.

> Uses 'State' Context

### CrouchAttack
Plays when the character is attacking while crouched.
> Fallback: `IdleAttack`.

> Uses 'State' Context

### SkidAttack
Plays when the character is attacking while skidding.
> Fallback: `MoveAttack`.

> Uses 'State' Context

### FlyAttack
Plays when the character is flying with the Wing power-up.
> Fallback: `SwimAttack`.

> Uses 'State' Context

## Optional Animations that use `Jump` Context

### Fall
Plays when the character is airborne and descending.
> Example: `RunFall`.

> Fallback: `Move`

### Jump
Plays when the character is airborne and rising.
> Example: `StarJump`.

> Fallback: `Idle`.

### JumpFall
Plays when the character is airborne and descending, specifically from a jump.
> Example: `StarJumpFall`

> Fallback: `Jump`

### JumpBump
Plays when the character bumps their head on a block after a jump.
> Example: `RunJumpBump`

> Fallback: `Bump`.


