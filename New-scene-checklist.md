# Table of contents
- [Objects that every scene should have](#objects-that-every-scene-should-have)
  * [GameManager](#gamemanager)
  * [NetworkingManager](#networkingmanager)
  * [UI](#ui)
  * [MainMenu](#mainmenu)
  * [EventSystem](#eventsystem)

# Objects that every scene should have
<img src=https://user-images.githubusercontent.com/77520670/109405900-a6e7b800-79d9-11eb-8004-a275f4ef6713.png height="100">

*Figure 1: Example of all game objects that a scene should have*

## GameManager 
(Prefab/**GameManager.prefab**)

<img src="https://user-images.githubusercontent.com/77520670/109405723-5459cc00-79d8-11eb-87cf-1a1ca047caac.png" height="300">

*Figure 2: GameManager in the Unity Inspector*

This game object is in charge of storing global game state and definitions, and UI element references. Here are references that need to be assigned through the inspector:
- InventoryManager
  - References **UI** object's **InventoryUI**
  - References **UI** object's **HotbarUI**
- InteractionManager
  - References **UI** object's **InteractionText**
- PlayerManager
  - References **UI** object

## NetworkingManager
(Prefab/**NetworkingManager.prefab**)

In charge of networking and multiplayer functionality. Needed for MLAPI.

## UI 
(Prefab/UI/**UI.prefab**)

Contains all UI menus and elements that the player will see. Should be disabled on start.

## MainMenu 
(Prefab/UI/**MainMenu.prefab**)

The main menu, which the user interfaces with to be able to start a game.

## EventSystem 
(Auto-generated alongside the creation of any UI elements.)

Required for Unity's UI system.