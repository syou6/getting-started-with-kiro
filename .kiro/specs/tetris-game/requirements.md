# Requirements Document

## Introduction

ブラウザで動作するクラシックなTetrisゲームを実装します。HTML5 Canvas、CSS、JavaScriptを使用して、シンプルで楽しめるゲーム体験を提供します。プレイヤーは落下するテトリミノを操作し、横一列を揃えてラインを消去しながらスコアを競います。

## Glossary

- **Tetris_Game**: ブラウザ上で動作するテトリスゲームシステム全体
- **Game_Board**: テトリミノが配置される10列×20行のプレイフィールド
- **Tetromino**: 4つの正方形ブロックで構成されるゲームピース（I, O, T, S, Z, J, L の7種類）
- **Cell**: Game_Board上の1つのマス（空またはブロックで占有）
- **Line**: Game_Boardの横一列（10セル）
- **Complete_Line**: 全てのセルがブロックで埋まったライン
- **Drop_Speed**: テトリミノが自動的に1セル落下する時間間隔（ミリ秒）
- **Score**: プレイヤーの得点
- **Level**: ゲームの難易度段階（レベルが上がるとDrop_Speedが速くなる）
- **Game_State**: ゲームの現在の状態（Playing, Paused, Game_Over）
- **Hard_Drop**: テトリミノを即座に最下部まで落下させる操作
- **Soft_Drop**: テトリミノの落下速度を一時的に速める操作

## Requirements

### Requirement 1

**User Story:** As a player, I want to see a game board where tetrominoes fall, so that I can play the classic Tetris game.

#### Acceptance Criteria

1. WHEN Tetris_Game starts, THE Game_Board SHALL display a 10-column by 20-row grid.
2. WHEN Tetris_Game starts, THE Tetris_Game SHALL spawn a random Tetromino at the top center of Game_Board.
3. WHILE Game_State is Playing, THE Tetris_Game SHALL move the current Tetromino down by one Cell at each Drop_Speed interval.
4. WHEN a Tetromino cannot move down further, THE Tetris_Game SHALL lock the Tetromino in place and spawn a new random Tetromino.

### Requirement 2

**User Story:** As a player, I want to control the falling tetromino with keyboard inputs, so that I can strategically place blocks.

#### Acceptance Criteria

1. WHEN the player presses the Left Arrow key, THE Tetris_Game SHALL move the current Tetromino one Cell to the left if the destination is valid.
2. WHEN the player presses the Right Arrow key, THE Tetris_Game SHALL move the current Tetromino one Cell to the right if the destination is valid.
3. WHEN the player presses the Up Arrow key, THE Tetris_Game SHALL rotate the current Tetromino 90 degrees clockwise if the resulting position is valid.
4. WHEN the player presses the Down Arrow key, THE Tetris_Game SHALL perform a Soft_Drop moving the Tetromino down one Cell if the destination is valid.
5. WHEN the player presses the Space key AND Game_State is Playing, THE Tetris_Game SHALL perform a Hard_Drop placing the Tetromino at the lowest valid position.

### Requirement 3

**User Story:** As a player, I want completed lines to be cleared and earn points, so that I can progress and achieve high scores.

#### Acceptance Criteria

1. WHEN one or more Complete_Lines exist after a Tetromino locks, THE Tetris_Game SHALL remove all Complete_Lines from Game_Board.
2. WHEN Complete_Lines are removed, THE Tetris_Game SHALL move all Cells above the removed lines down by the number of lines removed.
3. WHEN exactly 1 Complete_Line is cleared, THE Tetris_Game SHALL add 100 points to Score.
4. WHEN exactly 2 Complete_Lines are cleared simultaneously, THE Tetris_Game SHALL add 300 points to Score.
5. WHEN exactly 3 Complete_Lines are cleared simultaneously, THE Tetris_Game SHALL add 500 points to Score.
6. WHEN exactly 4 Complete_Lines are cleared simultaneously (Tetris), THE Tetris_Game SHALL add 800 points to Score.

### Requirement 4

**User Story:** As a player, I want the game difficulty to increase as I progress, so that the game remains challenging.

#### Acceptance Criteria

1. WHEN Tetris_Game starts, THE Tetris_Game SHALL set Level to 1 and Drop_Speed to 1000 milliseconds.
2. WHEN the total number of cleared lines reaches a multiple of 10, THE Tetris_Game SHALL increase Level by 1.
3. WHEN Level increases, THE Tetris_Game SHALL reduce Drop_Speed by 10 percent of the current value with a minimum of 100 milliseconds.

### Requirement 5

**User Story:** As a player, I want to pause and resume the game, so that I can take breaks without losing progress.

#### Acceptance Criteria

1. WHEN the player presses the P key AND Game_State is Playing, THE Tetris_Game SHALL change Game_State to Paused and display a pause indicator.
2. WHEN the player presses the P key AND Game_State is Paused, THE Tetris_Game SHALL change Game_State to Playing and hide the pause indicator.
3. WHILE Game_State is Paused, THE Tetris_Game SHALL ignore all movement and rotation inputs.
4. WHILE Game_State is Paused, THE Tetris_Game SHALL stop the automatic Tetromino drop timer.

### Requirement 6

**User Story:** As a player, I want to know when the game is over and be able to restart, so that I can try again for a better score.

#### Acceptance Criteria

1. WHEN a newly spawned Tetromino overlaps with existing blocks on Game_Board, THE Tetris_Game SHALL change Game_State to Game_Over.
2. WHEN Game_State changes to Game_Over, THE Tetris_Game SHALL display a game over message with the final Score.
3. WHEN the player clicks the Restart button AND Game_State is Game_Over, THE Tetris_Game SHALL reset Score to 0, Level to 1, clear Game_Board, and change Game_State to Playing.

### Requirement 7

**User Story:** As a player, I want to see game information displayed clearly, so that I can track my progress during gameplay.

#### Acceptance Criteria

1. WHILE Tetris_Game is running, THE Tetris_Game SHALL display the current Score in a visible location.
2. WHILE Tetris_Game is running, THE Tetris_Game SHALL display the current Level in a visible location.
3. WHILE Tetris_Game is running, THE Tetris_Game SHALL display a preview of the next Tetromino.
4. WHEN Score or Level changes, THE Tetris_Game SHALL update the displayed values within 100 milliseconds.

### Requirement 8

**User Story:** As a player, I want each tetromino type to have a distinct color, so that I can easily identify different pieces.

#### Acceptance Criteria

1. THE Tetris_Game SHALL render I-Tetromino in cyan color.
2. THE Tetris_Game SHALL render O-Tetromino in yellow color.
3. THE Tetris_Game SHALL render T-Tetromino in purple color.
4. THE Tetris_Game SHALL render S-Tetromino in green color.
5. THE Tetris_Game SHALL render Z-Tetromino in red color.
6. THE Tetris_Game SHALL render J-Tetromino in blue color.
7. THE Tetris_Game SHALL render L-Tetromino in orange color.

### Requirement 9

**User Story:** As a developer, I want to serialize and deserialize game state, so that game logic can be tested and potentially saved.

#### Acceptance Criteria

1. THE Tetris_Game SHALL provide a function to serialize Game_Board state to a JSON string.
2. THE Tetris_Game SHALL provide a function to deserialize a JSON string back to Game_Board state.
3. WHEN Game_Board state is serialized and then deserialized, THE resulting Game_Board SHALL be equivalent to the original.
