Scenes
Main.tscn
This is the core gameplay scene where the main tower defense mechanics take place.

Primary Elements:

Path for enemy movement.

Spawner that generates enemies at intervals.

Towers placed by the player.

GUI elements for wave count, health, and money.

MainMenu.tscn
The main menu that appears when the game starts.

Functions:

Starts the game.

Navigates to level select.

Possibly exits the game.

Level2.tscn
A secondary level layout, suggesting the game supports multiple maps.

Elements:

Custom enemy path.

Specific spawn locations.

Unique difficulty or enemy types.

LevelSelect.tscn
Allows players to choose from available levels.

Linked Script: level_select.gd

Functionality:

Button-based level loading.

Optional locked/unlocked state per level.

Scripts
level_select.gd
Handles level selection UI.

gdscript
Copy
Edit
func _on_Button_pressed():
    get_tree().change_scene_to_file("res://Main.tscn")
Loads the main scene when a button is pressed.

Can be expanded for multiple levels by adding more buttons and scene paths.

PathSpawner.gd
Responsible for spawning enemies at the beginning of the path.

Key Logic:

Timer-based enemy spawning.

Uses instance() to clone enemy scenes.

Adds them to the main scene and sets their initial path.

gdscript
Copy
Edit
func _on_Timer_timeout():
    var enemy = enemy_scene.instantiate()
    enemy.set_path(enemy_path)
    add_child(enemy)
path_spawner_2.gd
A variation or extension of PathSpawner.gd, potentially used for a different level or difficulty.

Same core mechanics: timed spawning, path assignment.

May differ in spawn rate, enemy types, or behaviors.

Gameplay Mechanics
Enemy Waves:

Enemies are spawned in intervals.

They follow a predefined path to the player's base.

Reaching the base reduces player health.

Towers:

Likely placed by clicking or dragging.

Automatically attack enemies within range.

May be upgradeable (not confirmed from current files).

Player Resources:

Currency to place towers.

Health that decreases with each enemy that reaches the base.

Possibly scores based on performance.

Victory/Defeat:

Game ends if health reaches zero.

Win condition likely tied to defeating all enemy waves.

Assets and UI
Icons and Sprites:

pixil-frame-0.png used for visual elements (e.g., towers or enemies).

Game Over Screen:

Game_Over.tscn likely shows defeat screen.