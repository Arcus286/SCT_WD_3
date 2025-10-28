# Tic-Tac-Toe Game

A clean, simple, and responsive web-based Tic-Tac-Toe game built with vanilla HTML, CSS, and JavaScript. This project is a great example of using fundamental web technologies to create an interactive game with game state, win/draw logic, and DOM manipulation.

*(**Note:** You should replace the image link above with a real screenshot of your project. You can drag and drop an image into this README file on GitHub to upload it.)*

## Features

* **Classic 3x3 Grid**: Standard Tic-Tac-Toe gameplay.
* **Two Players**: Players "O" and "X" take alternating turns.
* **Win Detection**: The game automatically detects all 8 winning conditions (horizontal, vertical, and diagonal).
* **Draw Detection**: The game declares a draw if all 9 boxes are filled and no winner is found.
* **Game Status Messages**: A message container appears to announce the winner or a draw.
* **Responsive Design**: The game board and text scale gracefully using `vmin` units to fit any screen size, from mobile to desktop.
* **Reset Options**:
    * **Reset Game**: A button is always visible to restart the game at any point.
    * **New Game**: A button appears on the win/draw screen to start a new game.

## Technologies Used

* **HTML5**: Provides the basic structure of the game, including the game board and buttons.
* **CSS3**: Used for all styling, including the layout (Flexbox), colors, and responsive scaling.
* **JavaScript (ES6+)**: Powers all the game logic, including:
    * Handling user clicks (Event Listeners)
    * Tracking game state (whose turn it is, move count)
    * Checking for win or draw conditions
    * Manipulating the DOM to show moves and game-over messages

## How to Play

No installation or build steps are required.

1.  **Clone the repository:**

2.  **Navigate to the project folder:**

3.  **Open the game:**
    Simply open the `index.html` file in any modern web browser.

Player "O" always starts first.
