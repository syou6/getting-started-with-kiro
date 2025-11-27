# Tetris Game Design Document

## Overview

HTML5 Canvas、CSS、JavaScriptを使用してブラウザで動作するTetrisゲームを実装します。モジュラー設計により保守性と拡張性を確保し、オブジェクト指向プログラミングの原則に従います。シンプルな単一ファイル構成で、外部依存なしに動作します。

## Architecture

### System Structure

```
tetris-game/
├── index.html          # メインHTMLファイル
├── style.css           # スタイルシート
├── script.js           # ゲームロジック
└── tetris.test.js      # プロパティベーステスト
```

### Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Rendering**: HTML5 Canvas API
- **Event Handling**: DOM Event API
- **Animation**: requestAnimationFrame
- **Testing**: fast-check (プロパティベーステスト)

### Architecture Diagram

```mermaid
graph TB
    subgraph "User Interface"
        HTML[index.html]
        CSS[style.css]
        Canvas[Canvas Element]
    end
    
    subgraph "Game Engine"
        GE[GameEngine]
        GL[Game Loop]
    end
    
    subgraph "Core Components"
        GB[GameBoard]
        TM[Tetromino]
        GS[GameState]
    end
    
    subgraph "I/O"
        IH[InputHandler]
        RD[Renderer]
    end
    
    HTML --> Canvas
    CSS --> HTML
    Canvas --> RD
    
    GE --> GL
    GE --> GB
    GE --> TM
    GE --> GS
    GE --> RD
    
    IH --> GE
    RD --> Canvas
```

## Components and Interfaces

### 1. Tetromino Class

```javascript
class Tetromino {
  constructor(type)           // type: 'I'|'O'|'T'|'S'|'Z'|'J'|'L'
  getShape()                  // Returns 2D array of current shape
  getColor()                  // Returns color string
  rotate()                    // Rotates 90 degrees clockwise
  clone()                     // Returns deep copy
}
```

**Responsibilities:**
- テトリミノの形状と色の管理
- 回転ロジックの実装
- 7種類のテトリミノ定義

### 2. GameBoard Class

```javascript
class GameBoard {
  constructor(width = 10, height = 20)
  getCell(x, y)                           // Returns cell value
  setCell(x, y, value)                    // Sets cell value
  isValidPosition(tetromino, x, y)        // Collision detection
  placeTetromino(tetromino, x, y)         // Lock tetromino
  clearCompleteLines()                    // Returns number of cleared lines
  getBoard()                              // Returns 2D array copy
  toJSON()                                // Serialize to JSON string
  static fromJSON(json)                   // Deserialize from JSON string
}
```

**Responsibilities:**
- 10x20グリッドの状態管理
- 衝突検出
- ライン消去ロジック
- シリアライズ/デシリアライズ

### 3. GameState Class

```javascript
class GameState {
  constructor()
  getScore()                              // Returns current score
  getLevel()                              // Returns current level
  getLinesCleared()                       // Returns total lines cleared
  getDropSpeed()                          // Returns current drop speed (ms)
  getState()                              // Returns 'playing'|'paused'|'gameover'
  addScore(lines)                         // Add score based on lines cleared
  updateLevel()                           // Check and update level
  pause()                                 // Set state to paused
  resume()                                // Set state to playing
  gameOver()                              // Set state to gameover
  reset()                                 // Reset all values
}
```

**Responsibilities:**
- スコア、レベル、ライン数の管理
- 落下速度の計算
- ゲーム状態（Playing/Paused/GameOver）の管理

### 4. InputHandler Class

```javascript
class InputHandler {
  constructor(gameEngine)
  bindEvents()                            // Attach keyboard listeners
  unbindEvents()                          // Remove keyboard listeners
}
```

**Responsibilities:**
- キーボードイベントの処理
- ゲームコマンドへの変換

### 5. Renderer Class

```javascript
class Renderer {
  constructor(canvas, nextPieceCanvas)
  drawBoard(board)                        // Draw game board
  drawTetromino(tetromino, x, y)          // Draw current piece
  drawNextPiece(tetromino)                // Draw next piece preview
  drawUI(score, level)                    // Update score/level display
  drawPauseOverlay()                      // Draw pause screen
  drawGameOverOverlay(score)              // Draw game over screen
  clear()                                 // Clear canvas
}
```

**Responsibilities:**
- Canvas描画処理
- UI要素の更新
- オーバーレイ表示

### 6. GameEngine Class

```javascript
class GameEngine {
  constructor(canvas, nextPieceCanvas, scoreEl, levelEl)
  start()                                 // Start game
  update(timestamp)                       // Game loop update
  moveLeft()                              // Move tetromino left
  moveRight()                             // Move tetromino right
  rotate()                                // Rotate tetromino
  softDrop()                              // Soft drop
  hardDrop()                              // Hard drop
  togglePause()                           // Toggle pause state
  restart()                               // Restart game
}
```

**Responsibilities:**
- ゲームループの管理
- コンポーネント間の調整
- ゲームフローの制御

## Data Models

### Tetromino Shapes

```javascript
const TETROMINO_SHAPES = {
  I: { shape: [[1,1,1,1]], color: '#00f0f0' },           // Cyan
  O: { shape: [[1,1],[1,1]], color: '#f0f000' },         // Yellow
  T: { shape: [[0,1,0],[1,1,1]], color: '#a000f0' },     // Purple
  S: { shape: [[0,1,1],[1,1,0]], color: '#00f000' },     // Green
  Z: { shape: [[1,1,0],[0,1,1]], color: '#f00000' },     // Red
  J: { shape: [[1,0,0],[1,1,1]], color: '#0000f0' },     // Blue
  L: { shape: [[0,0,1],[1,1,1]], color: '#f0a000' }      // Orange
};
```

### Game Board State

```javascript
// 10x20 grid, 0 = empty, string = color
const board = Array(20).fill(null).map(() => Array(10).fill(0));
```

### Score Table

```javascript
const SCORE_TABLE = {
  1: 100,   // Single
  2: 300,   // Double
  3: 500,   // Triple
  4: 800    // Tetris
};
```



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Board Dimensions Invariant
*For any* newly created GameBoard, the board SHALL have exactly 10 columns and 20 rows.
**Validates: Requirements 1.1**

### Property 2: Tetromino Rotation Cycle
*For any* Tetromino, rotating it 4 times clockwise SHALL return it to its original shape.
**Validates: Requirements 2.3**

### Property 3: Valid Movement Preservation
*For any* Tetromino at a valid position on GameBoard, moving left/right/down SHALL either result in a new valid position or leave the position unchanged.
**Validates: Requirements 2.1, 2.2, 2.4**

### Property 4: Hard Drop Lowest Position
*For any* Tetromino and GameBoard state, after a hard drop, the Tetromino SHALL be at the lowest valid y-position where isValidPosition returns true and isValidPosition for y+1 returns false.
**Validates: Requirements 2.5**

### Property 5: Line Clearing Completeness
*For any* GameBoard state, after calling clearCompleteLines, no complete lines (rows where all cells are non-zero) SHALL remain on the board.
**Validates: Requirements 3.1**

### Property 6: Score Calculation Correctness
*For any* number of lines cleared (1-4), the score added SHALL match the score table: 1→100, 2→300, 3→500, 4→800.
**Validates: Requirements 3.3, 3.4, 3.5, 3.6**

### Property 7: Level Progression
*For any* total lines cleared count, the level SHALL equal floor(lines / 10) + 1.
**Validates: Requirements 4.2**

### Property 8: Drop Speed Calculation
*For any* level n, the drop speed SHALL equal max(100, 1000 * 0.9^(n-1)) milliseconds.
**Validates: Requirements 4.3**

### Property 9: Pause State Isolation
*For any* GameBoard and Tetromino position, while Game_State is Paused, movement operations SHALL not change the Tetromino position.
**Validates: Requirements 5.3**

### Property 10: Game Over Detection
*For any* GameBoard where the spawn position overlaps with existing blocks, spawning a new Tetromino SHALL trigger Game_Over state.
**Validates: Requirements 6.1**

### Property 11: Reset State Consistency
*For any* game state, after reset, Score SHALL be 0, Level SHALL be 1, and GameBoard SHALL be empty.
**Validates: Requirements 6.3**

### Property 12: Tetromino Color Mapping
*For any* Tetromino type, the color SHALL match the defined color scheme (I→cyan, O→yellow, T→purple, S→green, Z→red, J→blue, L→orange).
**Validates: Requirements 8.1-8.7**

### Property 13: GameBoard Serialization Round-Trip
*For any* valid GameBoard state, serializing to JSON and then deserializing SHALL produce an equivalent GameBoard.
**Validates: Requirements 9.1, 9.2, 9.3**

## Error Handling

### Invalid Input Handling

```javascript
// Ignore invalid key inputs
function handleKeyDown(event) {
  const validKeys = ['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown', ' ', 'p', 'P'];
  if (!validKeys.includes(event.key)) return;
  
  // Ignore inputs during game over (except restart)
  if (gameState.getState() === 'gameover') return;
  
  // Ignore movement during pause
  if (gameState.getState() === 'paused' && event.key !== 'p' && event.key !== 'P') return;
}
```

### Boundary Validation

```javascript
// Prevent out-of-bounds access
isValidPosition(tetromino, x, y) {
  const shape = tetromino.getShape();
  for (let row = 0; row < shape.length; row++) {
    for (let col = 0; col < shape[row].length; col++) {
      if (shape[row][col]) {
        const boardX = x + col;
        const boardY = y + row;
        
        // Check boundaries
        if (boardX < 0 || boardX >= this.width) return false;
        if (boardY < 0 || boardY >= this.height) return false;
        
        // Check collision with existing blocks
        if (this.board[boardY][boardX] !== 0) return false;
      }
    }
  }
  return true;
}
```

## Testing Strategy

### Property-Based Testing Framework

**Library**: fast-check (JavaScript property-based testing library)

**Configuration**: Each property test runs minimum 100 iterations.

### Property Tests

Each correctness property will be implemented as a property-based test using fast-check:

```javascript
// Example: Property 13 - Round-trip serialization
// **Feature: tetris-game, Property 13: GameBoard Serialization Round-Trip**
test('GameBoard serialization round-trip', () => {
  fc.assert(
    fc.property(arbitraryGameBoard(), (board) => {
      const json = board.toJSON();
      const restored = GameBoard.fromJSON(json);
      return boardsEqual(board, restored);
    }),
    { numRuns: 100 }
  );
});
```

### Unit Tests

Unit tests cover specific examples and edge cases:

- Empty board initialization
- Each tetromino type creation
- Boundary collision detection
- Game over at top row
- Score calculation for each line count

### Test File Structure

```
tetris-game/
├── script.js           # Main game code
└── tetris.test.js      # All tests (unit + property)
```

### Test Execution

```bash
npm test              # Run all tests
npm test -- --watch   # Watch mode for development
```
