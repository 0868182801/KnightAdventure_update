1. Gameplay & Goal: Control a knight using the arrow keys (or A/D) to move and Space to jump over spikes, pits, and enemies while collecting coins for score. The main objective is to find the golden key at the end of each stage to advance.
2. Levels & Challenge: Features 4 levels with increasing difficulty and a one-life rule (touching traps or enemies triggers an immediate loss and replay of the stage).
3. Systems & UI:
- Core C# scripts include PlayerController, GameManager, AudioManager, Enemy, PlayerCollision, and MovingPlatform.
- Includes a main menu (Play, Quit), a Game Over panel (Play Again, Main Menu), live score display, and high-score persistence via PlayerPrefs.
- Uses background music, sound effects (jump, coin pickup, game over), and pixel-art animations (idle, run, jump, spinning coins/keys).
- Current Limitations: PC-only, with no stage-progress saving or level selection (exiting resets progress back to Level 1).
