# Ball Runner Game

![Unity](https://img.shields.io/badge/Unity-6000.3.6f1-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)

A fast-paced, infinite runner style game built with Unity. The objective is to control a ball, navigate through an endless path of platforms, and collect gems to maximize your score.

## Gameplay

- Control the ball by tilting your device or using keyboard inputs.
- Stay on the platforms to survive.
- Collect gems to increase your score.
- The game gets progressively faster and more challenging.

## Getting Started

To run this project, you will need Unity version **2021.3.6f1** or newer.

1.  Clone this repository to your local machine.
2.  Open Unity Hub.
3.  Click on "Add" or "Open".
4.  Navigate to the cloned repository's folder and select it.
5.  Once the project is open in Unity, you can find the main scene in `Assets/Scenes/MainMenu.unity`.
6.  Press the Play button to start the game.

## Code Highlights

The core logic of the game is handled by the following scripts:

-   **Player.cs**: Manages player movement, collision detection, and scoring.
-   **GameManager.cs**: Controls the game state, including starting the game, tracking the score, and handling the game over condition.
-   **Platform.cs**: Handles the procedural generation of platforms, creating the infinite runner experience.
-   **CameraMovement.cs**: Ensures the camera follows the player smoothly.

This project demonstrates a solid foundation for a 3D infinite runner game, showcasing skills in player control, procedural generation, and game state management.
