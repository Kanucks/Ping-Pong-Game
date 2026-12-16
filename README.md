# Ping-Pong-Game
Simple Pong
A single-file Pong game built with HTML, CSS, JavaScript, and the browser Canvas API. Play against a computer-controlled opponent in a classic two-paddle rally. No libraries, build tools, or server are required.
Run the game
1. Save pong game.html to your computer.
2. Open the file in a modern web browser such as Chrome, Firefox, Edge, or Safari.
3. The game starts automatically.
Controls
Move the left paddle using either:
- Your mouse, by moving it over the game canvas.
- The Up and Down arrow keys.
The right paddle is controlled by the computer.
How to play
Keep the ball from passing your paddle and try to make it pass your opponent's paddle. The score is shown at the top of the play area. The ball resets and serves in a new direction after each point. Paddle hits change the ball's angle based on where it strikes and gradually increase its speed, up to a maximum.

The game currently displays the score but does not enforce a winning score or provide a restart button; it continues until you close or refresh the page.
Project details
The 800 × 500 game canvas and all styling and game logic are contained in pong game.html. The right paddle follows the ball with a simple computer opponent routine. The score and game state exist only while the page is open and are not saved.
Requirements
Any current desktop browser with JavaScript enabled. Internet access is not needed.
