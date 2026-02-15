# Tic-Tac-Toe
### A simple Tic Tac Toe game built using HTML, CSS, and JavaScript.
##### This project demonstrates DOM manipulation, event handling, and basic game logic implementation.


### Features
##### *3x3 interactive game board*
##### *Two-player mode (X vs O)*
##### *Win detection logic*
##### *Option to restart the game*
##### *Prevents overwriting already selected boxes*


### Tech Stack
##### *HTML5 – Structure*
##### *CSS3 – Styling*
##### *JavaScript – Game logic*

### Project Structure
    tictactoe/
    ├── tictactoe.html
    ├── tictactoe.css
    ├── tictactoe.js
    └── README.md


### How the Game Works
##### 1. The game starts with player X.
##### 2. Players take turns clicking empty boxes.
##### 3. After each move:
- The board updates.
- The game checks for a winner.

##### 4. If a player wins:
- A message is displayed.
- User is asked if they want to play again.

##### 5. If "Cancel" is selected:
- All buttons are disabled.

### Game Logic Explanation
*cp* → Stores current player ("X" or "O")  
*points[]* → Tracks board positions  
*play()* → Handles click events  
*assignPoint()* → Updates board state  
*checkWinner()* → Checks all winning combinations  
*makeParty()* → Shows celebration + restart logic 


### Winning Conditions Checked
- 3 Horizontal rows  
- 3 Vertical columns  
- 2 Diagonals  

Total: 8 winning combinations

### Future Improvements
##### 1. Improve UI with animations
##### 2. Make fully responsive
##### 3. Add Reset button instead of page reload
##### 4. Single Player Mode


### Deployed Link: 
