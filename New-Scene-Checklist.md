# Objects that every scene should have
## GameManager 
(Prefab/**GameManager.prefab**)

<img src="https://user-images.githubusercontent.com/77520670/109405723-5459cc00-79d8-11eb-87cf-1a1ca047caac.png" height="300">

*Figure 1: GameManager in the Unity Inspector*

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

Contains all UI menus and elements that the player will see.

## MainMenu 
(Prefab/UI/**MainMenu.prefab**)

The main menu, which the user interfaces with to be able to start a game.

## EventSystem 
(Auto-generated alongside the creation of any UI elements.)

Required for Unity's UI system.