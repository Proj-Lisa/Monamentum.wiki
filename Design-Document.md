# Monamentum

In the 2D platformer Monamentum, players enjoy the flexibility of movement and nuanced velocity of the fairy girl Mona. A friendly, neighborhood heroine, young Mona makes rounds in her modern fantasy city to keep the amusingly incompetent quasi-Villain McMurphy out of trouble. Chief inspirations:
* Metroid
* Sonic

## Mechanix

Movement is the main heart of the game. Giving the player a freedom of movement with a low skill floor, but high skill ceiling be the source of engagement of the game.

### Controls
* Move Left: A / LEFT
* Move Right: D / RIGHT
* Jump: W / SPACE
* Slide: S / DOWN
>  While not moving, Mona instead looks down (eg, camera pans down)
* Dash: SHIFT
>  While not moving, Mona instead looks up (eg, camera pans up) (while holding; tap for taunt...?)

### Running
**Acceleration**: Mona is swift and responsive but needs help getting to max speed
* From rest and changing direction: Quick
* Increasing speed: Slow
* Max Speed: Mona constantly accelerates towards a normal max, but has no limit. After surpassing her limit with boosts, she slows down to her unaided max speed.

**Terrain changes**: Mona gains speed going down, but needs help getting over higher obstacles.
* Declines: Mona gains speed running downhill
* Ramps: Mona loses speed running uphill. Completing objectives will help line up speed boosts to advance (see Game Loop)


**Falling**: Mona cannot fly, so she still has limited options in the air.
* Fall damage: None
* Aerial control: Minimal
* Fall speed: Fast
* Tumble: If Mona Slides upon landing, she conserves some speed (more from greater heights)

### Jumping
**Default**: Mona's initial jump is fast and responsive, but not high on its own. Mona must combine and time elements to get verticality.
* Hangtime: The greater her speed, the longer Mona stays at the max height of her jump
* Sweetspot Follow-Up: If Mona jumps upon landing from a jump, her second jump has a greater max height

**Input Combos**: Slide and Dash affect Jump.
* Long: [Dash] + [Jump] = Mona jumps with much greater horizontal distance
* High: [Slide] + [Jump] = Mona jumps with much greater vertical height

**Sweetspot Ramp Jump**: If Mona jumps at the end of a ramp, she gains a boost (see Sweetspot Ramp Slide)
* Default is ramp's angle
* Long: straight out
* High: straight up

**Wall**: If Mona Sweetspot Jumps on a wall, she reverses direction and gains a reduced distance jump
* Long-Wall Jump: greater horizontal distance than a normal Wall Jump
> States: (1) Mona slips slowly down the wall while sliding. (2) If Mona does not jump, she slips faster before (3) falling off.
* High-Wall Jump: greater vertical distance than a normal Wall Jump
> States: (1) Mona does not slip hanging to the wall. However, Mona (1) quickly loses height in her jump (reduced to none) and (2) falls off soon.

### Slide
**Maximize speed increase down declines**: Primary use is to increase speed, when used on declines.
* If used up a ramp, speed decreases quickly to a standstill.

**Sweetspot Ramp Drop**: If Mona times a slide at the end of a ramp, she swings down with a speed boost (see Sweetspot Ramp Jump)
* Early: slows down the most and turns trajectory down,
* Perfect: fastest with a down-and-forward angle
* Late: minimal effect

**Dive**: holding in the air = faster acceleration
(does not auto-tumble)

**Contextual Inputs**
* Grab: passing by certain environment objects
* Attack: if into grounded targets
* Dodge: if when hit by a high attack

> While Sliding, Mona cannot Dash

### Dash
Air:

**Contextual Inputs**
* Grab: passing by certain person objects
* Attack: if into aerial targets
* Dodge: if when hit by a grounded attack

> While Dashing, Mona cannot Slide

# Game Loop
Explore > Get Faster > Advance

## Missions
Levels wrap so Mona can free run
To advance, Mona finds quest givers who spawn MacGuffins
Collect MacGuffins to complete missions
Complete missions to spawn boost orbs and change level layouts
Completing a minimum amount of missions means enough orbs and level changes provide Mona enough speed to leave the level and advance
> example: Mona goes to crowded coffee shop -> Collect 3 coffee ingredients -> line goes down, no longer blocks stairs -> Mona can access a different floor, but still needs to complete another mission to spawn boost orbs there

### Fetch Quest

### Time Trials
faster than McMurphy

### Collectathon
- Macguffin scattered
- Micro level design
- Ending Tied to mini objective
- One main objective that requires min collectibles
- smaller objectives scattered around which requires the same collectibles
(Connecting highway + Speed limits)?

Orbs: collection increases speed; they respawn



# World Design
## Level
## Enemies/Obstacles
- Villain: le bowser (Set us up the bomb) (race for macguffin)
- Art idea - (temp) Peppa the pig with swag

# Art Direction
## Theme
- Modern Elements + Fantasy
## Setting
- Wizard City 

# Narrative
## Backstory

# Engine
## Godot
(Elaborate more about godot and how to set it up! - Sarthak)
