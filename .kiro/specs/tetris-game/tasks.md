# Implementation Plan

- [ ] 1. Set up project structure and base files
  - Create tetris-game directory with index.html, style.css, script.js
  - Set up HTML structure with canvas elements and UI containers
  - Add basic CSS layout for game board and info panel
  - Set up package.json with fast-check for testing
  - _Requirements: 1.1, 7.1, 7.2, 7.3_

- [ ] 2. Implement Tetromino class
  - [ ] 2.1 Create Tetromino class with shape definitions
    - Define 7 tetromino types (I, O, T, S, Z, J, L) with shapes and colors
    - Implement constructor, getShape(), getColor(), clone() methods
    - _Requirements: 8.1-8.7_

  - [ ]* 2.2 Write property test for Tetromino color mapping
    - **Property 12: Tetromino Color Mapping**
    - **Validates: Requirements 8.1-8.7**

  - [ ] 2.3 Implement Tetromino rotation
    - Implement rotate() method for 90-degree clockwise rotation
    - Handle rotation for all tetromino types
    - _Requirements: 2.3_

  - [ ]* 2.4 Write property test for rotation cycle
    - **Property 2: Tetromino Rotation Cycle**
    - **Validates: Requirements 2.3**

- [ ] 3. Implement GameBoard class
  - [ ] 3.1 Create GameBoard class with grid management
    - Initialize 10x20 grid
    - Implement getCell(), setCell(), getBoard() methods
    - _Requirements: 1.1_

  - [ ]* 3.2 Write property test for board dimensions
    - **Property 1: Board Dimensions Invariant**
    - **Validates: Requirements 1.1**

  - [ ] 3.3 Implement collision detection
    - Implement isValidPosition() method
    - Check boundaries and existing blocks
    - _Requirements: 2.1, 2.2, 2.4_

  - [ ]* 3.4 Write property test for valid movement
    - **Property 3: Valid Movement Preservation**
    - **Validates: Requirements 2.1, 2.2, 2.4**

  - [ ] 3.5 Implement tetromino placement
    - Implement placeTetromino() method
    - Lock tetromino cells into board
    - _Requirements: 1.4_

  - [ ] 3.6 Implement line clearing
    - Implement clearCompleteLines() method
    - Detect and remove complete lines
    - Shift rows down after clearing
    - _Requirements: 3.1, 3.2_

  - [ ]* 3.7 Write property test for line clearing
    - **Property 5: Line Clearing Completeness**
    - **Validates: Requirements 3.1**

  - [ ] 3.8 Implement serialization
    - Implement toJSON() method
    - Implement static fromJSON() method
    - _Requirements: 9.1, 9.2_

  - [ ]* 3.9 Write property test for serialization round-trip
    - **Property 13: GameBoard Serialization Round-Trip**
    - **Validates: Requirements 9.1, 9.2, 9.3**

- [ ] 4. Checkpoint
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Implement GameState class
  - [ ] 5.1 Create GameState class
    - Implement score, level, lines, state management
    - Implement getters and reset() method
    - _Requirements: 4.1, 5.1, 5.2, 6.3_

  - [ ] 5.2 Implement score calculation
    - Implement addScore() with score table (100/300/500/800)
    - _Requirements: 3.3, 3.4, 3.5, 3.6_

  - [ ]* 5.3 Write property test for score calculation
    - **Property 6: Score Calculation Correctness**
    - **Validates: Requirements 3.3, 3.4, 3.5, 3.6**

  - [ ] 5.4 Implement level progression
    - Implement updateLevel() based on lines cleared
    - _Requirements: 4.2_

  - [ ]* 5.5 Write property test for level progression
    - **Property 7: Level Progression**
    - **Validates: Requirements 4.2**

  - [ ] 5.6 Implement drop speed calculation
    - Implement getDropSpeed() with 10% reduction per level
    - Minimum 100ms cap
    - _Requirements: 4.3_

  - [ ]* 5.7 Write property test for drop speed
    - **Property 8: Drop Speed Calculation**
    - **Validates: Requirements 4.3**

  - [ ] 5.8 Implement pause/resume
    - Implement pause(), resume(), gameOver() methods
    - _Requirements: 5.1, 5.2, 6.1_

  - [ ]* 5.9 Write property test for reset consistency
    - **Property 11: Reset State Consistency**
    - **Validates: Requirements 6.3**

- [ ] 6. Implement Renderer class
  - [ ] 6.1 Create Renderer class
    - Set up canvas context
    - Implement clear() method
    - _Requirements: 7.1_

  - [ ] 6.2 Implement board rendering
    - Implement drawBoard() method
    - Draw grid lines and placed blocks
    - _Requirements: 7.1_

  - [ ] 6.3 Implement tetromino rendering
    - Implement drawTetromino() method
    - Draw current falling piece
    - _Requirements: 7.1_

  - [ ] 6.4 Implement UI rendering
    - Implement drawNextPiece() for preview
    - Implement drawPauseOverlay() and drawGameOverOverlay()
    - _Requirements: 7.2, 7.3_

- [ ] 7. Implement InputHandler class
  - [ ] 7.1 Create InputHandler class
    - Implement bindEvents() and unbindEvents()
    - Handle arrow keys, space, and P key
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 5.1, 5.2_

- [ ] 8. Implement GameEngine class
  - [ ] 8.1 Create GameEngine class structure
    - Initialize all components
    - Implement start() and restart() methods
    - _Requirements: 1.2, 6.3_

  - [ ] 8.2 Implement game loop
    - Use requestAnimationFrame
    - Handle automatic drop based on drop speed
    - _Requirements: 1.3_

  - [ ] 8.3 Implement movement methods
    - Implement moveLeft(), moveRight(), softDrop()
    - Validate positions before moving
    - _Requirements: 2.1, 2.2, 2.4_

  - [ ] 8.4 Implement hard drop
    - Implement hardDrop() method
    - Find lowest valid position
    - _Requirements: 2.5_

  - [ ]* 8.5 Write property test for hard drop
    - **Property 4: Hard Drop Lowest Position**
    - **Validates: Requirements 2.5**

  - [ ] 8.6 Implement rotation with validation
    - Implement rotate() with position validation
    - _Requirements: 2.3_

  - [ ] 8.7 Implement pause toggle
    - Implement togglePause() method
    - _Requirements: 5.1, 5.2_

  - [ ]* 8.8 Write property test for pause isolation
    - **Property 9: Pause State Isolation**
    - **Validates: Requirements 5.3**

  - [ ] 8.9 Implement game over detection
    - Check spawn position for collision
    - Trigger game over state
    - _Requirements: 6.1, 6.2_

  - [ ]* 8.10 Write property test for game over detection
    - **Property 10: Game Over Detection**
    - **Validates: Requirements 6.1**

  - [ ] 8.11 Implement line clearing integration
    - Call clearCompleteLines after placement
    - Update score and level
    - _Requirements: 3.1, 3.2, 4.2_

- [ ] 9. Checkpoint
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. Styling and polish
  - [ ] 10.1 Implement CSS styling
    - Style game board with dark background
    - Style info panel with score and level display
    - Add responsive layout
    - _Requirements: 7.1, 7.4_

  - [ ] 10.2 Add visual feedback
    - Style pause and game over overlays
    - Add restart button styling
    - _Requirements: 5.1, 6.2_

- [ ] 11. Final integration and testing
  - [ ] 11.1 Wire up all components
    - Initialize game on page load
    - Connect restart button
    - _Requirements: 1.1, 6.3_

  - [ ]* 11.2 Run all property tests
    - Verify all 13 properties pass
    - _Requirements: All_

- [ ] 12. Final Checkpoint
  - Ensure all tests pass, ask the user if questions arise.
