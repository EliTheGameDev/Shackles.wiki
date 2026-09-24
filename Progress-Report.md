# Shackles Progress Report
## 21/09/2026
* Created Sprites for the Master Swordsman, His Sword, and a Selection Circle
* Implemented the Sword Piece UI
* Implemented a Dash that quadruples your speed and grants invincibility for 500ms
* Added Beta Keybind Functionality
* Renamed Player's 'Jump Speed' to 'Jump Power'
* Created a 2nd Iteration of Sword Pieces that are 'As Pieces' rather than 'As Items'
* Created a load_image function to safely and effectively load images
* Added 'as_piece' to Sword Piece optional variable
* Added the following variables to the Player:
    * Base Jump Power (base_jump_power)
    * Propulsion Power (propulsion_power)
    * Propulsion Duration (propulsion_duration)
    * Propulsion Time (propulsion_time)
    * Base Move Speed (base_move_speed)
    * Dash Speed (dash_speed)
    * Dash Time (dash_time)
    * Dash Duration (dash_duration)
    * Dash Delay (dash_delay)
    * Is Dashing (is_dashing)

> Summary - Added the First Boss, and implemented the intended features of this update, and more

## 22/09/2026
* Just changed platforming
* Moved Origin Point variable to values.py

> Summary - Not much, just messing around and seting up for the day after

## 23/09/2026
* Floor level and Origin Point automatically adapts to level height
* Converted 'from values import *' in main.py to 'import values' to adapt to the new variable floor levels and origin points
* Added Known Bugs section to changelog.md
* Added Arrow Sprite
* Implemented Archer, Bow, and Projectile Classes
* Reduced Lag by limiting enemy spawning to nearby platforms
* Player now returns to origin point upon death
* Increased Enemy Cap
* Significantly reduced enemy spawn chance to emulate previous spawn rates at wider spawn areas
* Created Phantom Archer Sprite, and functionality for him and his bow (just a normal bow rn)
* Implemented Knockback

> Summary - Implemented the Archer and 2nd Boss, added knockback, and squashed some bugs

## 24/09/2026
* Updated Arrow and Sword hitboxes to fit image
* Arrow now faces down when prominently falling
* Chests are now 1-use
* Added a settings button to the main menu
* Fixed difficulty button in save creator
* Added a Return to Main Menu button to Settings
* Added keybind functions to convert between strings and 'pygame.K_...'
* Added loading and saving keybinds into and from config.json

> Summary - Just a whole bunch of utilities/QoL, and cleaning and setting up.