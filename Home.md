# Welcome to the x-in-a-row wiki!

To get started with x-in-a-row, you can go to [xinarow](https://xinarow.shoghisimon.ca/), untick `Online`, and start playing gomoku locally.

## What is x-in-a-row?

x-in-a-row is a remake of the classic games Gomoku, tic-tac-toe, and connect 4. This game offers unparalleled customizability, allowing you to play with any board size, any number of pieces in a row to win, and any number of players. You can even play with friends online!

## How to play

The game is simple. Players take turns placing pieces on the board. The first player to get x pieces in a row wins. The row can be horizontal, vertical, or diagonal. If `gravity` is enabled, pieces will fall to the bottom of the board.

## Presets

The game comes with a few presets to get you started. Here are a list of presets I thought were relatively interesting and balanced:

- Tic Tac Toe: 3x3 board, 3 in a row to win, 2 players
- Connect 4: 7x6 board, 4 in a row to win, 2 players, gravity enabled
- Connect 5 - 3 players: 15x15 board, 5 in a row to win, 3 players, 2 turns per player
- Gomoku: 15x15 board, 5 in a row to win, 2 players
- Gomoku 10x10: 10x10 board, 5 in a row to win, 2 players
- Hex: 11x11 board, 5 in a row to win, 2 players (hexagonal board)
- Triangle: 11x11 board, 5 in a row to win, 2 players (triangular board)
- Infinite Connect 4: 3x3 board, 4 in a row to win, 2 players, gravity enabled, board expands when edge has two pieces
- Infinite Gomoku: 3x3 board, 5 in a row to win, 2 players, board expands when edge is reached
- Infinite Hex: 3x3 board, 5 in a row to win, 2 players, board expands when edge is reached
- Infinite Triangle: 3x3 board, 5 in a row to win, 2 players, board expands when edge is reached

## Settings

You can customize the game to your liking. Here's a list of all the settings you can change:

- Room name: The name of the room you create. This is used for online play.
- Presets: Choose from a list of presets to get started.
- Gravity: If enabled, pieces will fall to the bottom of the board. Behaves slightly differently depending on the board shape.
- Grid type: The shape of the board. Choose from square, hexagonal, or triangular (explained later).
- X in a row: The number of pieces in a row needed to win.
- Team Count: The number of teams playing. Each team has a different color.
- Team Size: The number of players per team.
- Turns per player: The number of turns each player gets per round. If set to 1, players take turns in order. If set to 2, players take turns in order, but each player gets two turns per round.
- Team Order: The order in which players get assigned to teams. Choose from random and join order. If set to join order, players will be assigned to teams in the order they join the room, starting with the player who created the room.
- Width and Height: The initial width and height of the board.
- Expand Length: The number of rows or columns the board expands by when the edge is reached. If gravity is enabled, the board will never expand downwards.
- Expand Density and `Density Percentage (instead of count)`:
  - Density: The number of pieces required to expand the board.
  - Density Percentage: If enabled, the density will be a percentage of the total number of cells on the board. If disabled, the density will be a fixed number.
- Online: If enabled, you can play with friends online. If disabled, you can only play locally.

## Board shapes

The game supports three different board shapes: square, hexagonal, and triangular. Here's a brief explanation of each:

### Square

The classic board shape. Nothing particularly interesting about it. Has 8 winning directions.

![image](https://github.com/user-attachments/assets/b8936de6-484f-4e22-90e7-790621b27791)

### Hexagonal

A hexagonal board. Diagonal lines don't really exist on this board. Has 6 winning directions. Has a unique feature when gravity is enable in that pieces may appear to "stick" if one of the two cells below is occupied.

![image](https://github.com/user-attachments/assets/420b683c-d496-4370-8747-5da5ec8a6e61)

### Triangular

A triangular board. Diagonal lines are quite peculiar on this board, as they can be in three different directions making a total of 12 winning directions. It may be unintuitive at first, but it's quite fun once you get the hang of it.

![image](https://github.com/user-attachments/assets/7711de0e-3307-4c0f-8c2d-ee6a6dc81f30)

![image](https://github.com/user-attachments/assets/0786374f-19f1-4d31-8e91-74165bf08d75)


## Online play

You can play with friends online by enabling the `Online` setting. Here's how it works:

1. Set your name at the top of the page.
2. Create a room with a unique name.
3. Share the room name with your friends.
4. Under `Join Game`, enter the room name and click `Join`. You can also click `Search` and it will list all available rooms.
5. Once everyone has joined, the game will start automatically.

Online mode also has a chat feature. You can chat with other players in the room by typing in the chat box at the bottom right of the page.

### Commands

There are a few commands you can use in the chat:

- `/teams`: Reminds you of the current team assignments and colors.
- `/options`: Shows the current game settings. A bit ugly as it just prints out the JSON object.
- `/metalpipe`: If the current player is taking too long, you can type this command to give them a friendly reminder.

## Conclusion

That's all there is to x-in-a-row. I hope you enjoy playing this game as much as I enjoyed making it.
