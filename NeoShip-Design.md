# Welcome to the NeoShip wiki!
***
NeoShip aims to be an ambient flying game where you fly around the neon 3D-primitive levels, collecting different powerups to help you in your journey and to ultimately upgrade your ship.

# Game Design Document
***
## Mantra
An ambient flying game where you fly around within different neon levels to ultimately land on the green landing pad while trying to avoid obstacles and collect gems and fuel cans to help upgrade your ship and maintain your fuel levels respectively.

## Genre
- Ambient
- Casual
- Indie

## Theme
- Neon

## Player Experience
- Skilled Pilot
- Collecting pickups

## Mechanics Summary
- Players have to navigate their way through different levels while trying to avoid the ground and obstacles.
- They need to maintain their fuel levels by collecting fuel cans placed within the world to do so otherwise they will crash to the ground.
- They need to collect different gems to increase the amount of currency to spend within the upgrade store. So that they can increase the level of attributes such as armor (***Increases the number of times hit per level***) and max fuel (***Increase the maximum fuel capacity of the rocket***)

## Features
1. Rocket Ship
   - Rotate
   - Thrust
   - Recuperating System (Animated and built using Code)
   - Gems
   - Armor Level
     - 1 = Can take up to two hits per level before exploding
     - 2 = Can take up to three hits per level before exploding
     - 3 = Can take up to four hits per level before exploding
     - 4 = Can take up to five hits per level before exploding
     - 5 = Can take up to six hits per level before exploding
   - Max Fuel Capacity
     - Base Level = 1000 units fuel capacity
     - With every level upgrade +500 units to max fuel capacity
     - Upto 5 levels of upgrade.

2. Obstacles
   - Oscillating Obstacles (Using a ***Sinusoidal oscillation*** system built using Code)

3. Power-Ups
   - Four types of Gems
     - Amber (***Adds 100 to currency***)
     - Saphire (***Adds 125 to currency***)
     - Emerald (***Adds 150 to currency***)
     - Ruby (***Adds 200 to currecny***)
   - Fuel Cans (***Adds 200 to current fuel levels***)

4. Level Specific Objects
   - Fuel bar
   - Armor Display
   - Gems Display

5. Music
   - Music fade applied through animations

6. Upgrade Menu
   - Rotating 3D Object display
   - Armor upgrade (***Cost of which scales according to current armor level***)
   - Fuel Capacity upgrade (***Cost of which scales according to current armor level***)

## Assets Used
1. 3D_Models
   - Gems (***Amber, Saphire, Emerald, Ruby***)
   - Fuel Can
   - Rocket Ship (Created using Unity 3D primitives)

2. Animations
   - Music Fade In
   - Music Fade Out
   - Rocket Recuperating. 
   - Fuel Can Rotate
   - Gems Rotate
   - Splash Screen Neon Rocket flickering
   - Title Text Fade In. 
   - Obstacle Oscillation (Animated using ***Sinusoidal oscillator*** built within code)

3. Audio
   - Engine Thrust
   - Splash Screen Audio
   - Lights flickering audio in the start menu
   - Button SFX
   - Upgrade complete
   - Upgrade Denied
   - Background Music - 1
   - Background Music - 2 (Fades in when player reaches game over screen)
   - Gem pickup audio
   - Fuel can pickup audio
   - Landing confirmation audio
   - Impact audio
   - Explosion audio

4. Particle Effects
   - Engine Thrust (using ***Shuriken*** particle system)
   - Explosion (using ***Shuriken*** particle system)
   - Landing Confirmation (using ***Shuriken*** particle system)
   - Fuel Can pickup ripple effect (using ***Shuriken*** particle system)
   - Smoke effect on Impact (using ***Shuriken*** particle system)
   - Fireworks display on confirmed upgrade (using ***VFX Graph***)

5. Sprites
   - Fuel Bar
   - Fuel Pump
   - Neon Arrows
   - Upgrade Panel
   - Upgrade Buttons
   - Attribute level indication bar
   - Gem sprite for Gem Display in upgrade store
   - Glowing Rings for ripple effect
   - Smoke sprite for smoke particle effect.

## Game Windows
- Splash Screen
- Start Menu
- Upgrade Store
- Level 1-7 
- Pause Menu
- Game Over Screen




