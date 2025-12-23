# Ultimate Tic-Tac-Toe

A fast-paced, chess-inspired take on the classic Ultimate Tic-Tac-Toe game with time controls.

## What is Ultimate Tic-Tac-Toe?

Ultimate Tic-Tac-Toe is a strategic variant of tic-tac-toe played on a 3x3 grid of tic-tac-toe boards (9 boards total). The twist: where you play determines where your opponent must play next!

## How to Play

### Game Rules

1. **Starting**: Click "Start Game" to begin. The first player (X) can play in any cell of any board.

2. **The Ultimate Rule**: The cell you choose determines which board your opponent must play on next.
   - If you play in the top-left cell of a board, your opponent must play somewhere in the top-left board
   - The active board will have a glowing orange border and "PLAY HERE!" indicator

3. **Winning a Board**: Win a mini-board by getting three in a row (horizontal, vertical, or diagonal)

4. **Winning the Game**: Win the overall game by winning three mini-boards in a row

5. **Board Full Exception**: If the board your opponent sends you to is already won or full, you can play in any available board

### Time Controls (Chess-Inspired)

Choose from three time control modes:

- **Bullet**: 5 seconds per turn (ultra-fast!)
- **Blitz**: 10 seconds per turn (fast-paced)
- **Rapid**: 15 seconds per turn (default, more relaxed)

**Important**: If you run out of time, you automatically lose the game!

## Features

- **Visual Indicators**:
  - Active boards glow with an orange pulsing animation
  - Inactive boards are dimmed and grayed out
  - Timer turns red and blinks when ≤3 seconds remain

- **Game Over Screen**:
  - Clear display of winner/loser
  - Different messages for regular wins and timeout losses
  - "Play Again" button for quick rematches

- **Smart Timer**:
  - Resets after each move
  - Automatically applies selected time control
  - No timer running on page load

## How to Run

Simply open `index.html` in any modern web browser. No server or build process required!

```bash
# Open directly
open index.html

# Or with Python
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## What to Watch Out For

### Strategic Considerations

1. **Think Ahead**: Consider not just winning the current board, but where you're sending your opponent next
2. **Time Pressure**: In Bullet mode, you have only 5 seconds - plan your moves quickly!
3. **Corner Strategy**: Controlling corner boards often gives you more winning combinations
4. **Sacrifice Boards**: Sometimes it's worth losing a board to send your opponent to a favorable position

### Common Mistakes

- **Forgetting the Ultimate Rule**: Always remember where you're sending your opponent
- **Ignoring the Timer**: Keep an eye on the countdown, especially in Bullet/Blitz modes
- **Tunnel Vision**: Don't focus only on one board - watch the overall game state
- **Last-Second Moves**: The timer blinks red at 3 seconds - don't wait too long!

## Technical Details

- Pure HTML/CSS/JavaScript (no dependencies)
- Responsive design (works on mobile and desktop)
- CSS animations for smooth visual feedback
- Local state management (no backend required)

## Game Modes

| Mode   | Time per Turn | Best For              |
|--------|---------------|-----------------------|
| Bullet | 5 seconds     | Quick reflex games    |
| Blitz  | 10 seconds    | Fast strategic play   |
| Rapid  | 15 seconds    | Thoughtful gameplay   |

## Tips for Success

1. **Practice in Rapid mode** first to learn the strategy
2. **Watch the active board indicator** - it pulses orange when it's your turn
3. **Plan your moves during opponent's turn** to save time
4. **Use the "Play Again" feature** to quickly start rematches
5. **Try different time controls** to find your preferred pace

## License

This project is open source and available for anyone to use and modify.

## Contributing

Feel free to fork this repository and submit pull requests for improvements!
