<template>
  <div class="omok-game">
    <div class="container">
      <h1 class="text-center mb-4">오목게임</h1>
      
      <div class="game-info mb-3">
        <div class="row">
          <div class="col-md-4">
            <p class="mb-1">현재 플레이어: <span :class="currentPlayer === 'black' ? 'text-dark' : 'text-white'">{{ currentPlayer === 'black' ? '흑돌' : '백돌' }}</span></p>
          </div>
          <div class="col-md-4 text-center">
            <button 
              @click="undoMove" 
              class="btn btn-warning btn-sm me-2"
              :disabled="gameHistory.length === 0 || gameOver"
              title="한수 무르기"
            >
              ↶ 한수 무르기
            </button>
            <button @click="resetGame" class="btn btn-primary btn-sm">게임 재시작</button>
          </div>
          <div class="col-md-4 text-end">
            <p class="mb-1">수순: {{ gameHistory.length }}</p>
          </div>
        </div>
      </div>

      <div class="game-board-container">
        <div class="game-board" ref="gameBoard">
          <!-- 그리드 라인 그리기 -->
          <div class="grid-lines">
            <!-- 가로선 -->
            <div 
              v-for="i in boardSize" 
              :key="`h${i}`"
              class="horizontal-line"
              :style="{ top: (i-1) * 30 + 20 + 'px' }"
            ></div>
            <!-- 세로선 -->
            <div 
              v-for="i in boardSize" 
              :key="`v${i}`"
              class="vertical-line"
              :style="{ left: (i-1) * 30 + 20 + 'px' }"
            ></div>
          </div>
          
          <!-- 교차점에 클릭 가능한 포인트 (단일 레이어) -->
          <div class="intersection-points">
            <template v-for="(row, rowIndex) in board">
              <div 
                v-for="(cell, colIndex) in row" 
                :key="rowIndex + '-' + colIndex" 
                class="intersection-point"
                :class="{ 'has-stone': cell !== null }"
                :style="{
                  left: (colIndex * 30 + 20 - 15) + 'px',
                  top: (rowIndex * 30 + 20 - 15) + 'px'
                }"
                @click="placeStone(rowIndex, colIndex)"
              >
                <div 
                  v-if="cell === 'black'" 
                  class="stone black-stone"
                ></div>
                <div 
                  v-if="cell === 'white'" 
                  class="stone white-stone"
                ></div>
              </div>
            </template>
          </div>
        </div>
      </div>

      <div v-if="gameOver" class="game-over mt-3">
        <div class="alert alert-success text-center">
          <h4>게임 종료!</h4>
          <p>{{ winner === 'black' ? '흑돌' : '백돌' }}이 승리했습니다!</p>
          <button @click="resetGame" class="btn btn-primary">다시 시작</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'OmokGame',
  data() {
    return {
      board: [],
      currentPlayer: 'black',
      gameOver: false,
      winner: null,
      boardSize: 15,
      gameHistory: [] // 게임 히스토리 추가
    }
  },
  mounted() {
    this.initBoard()
  },
  methods: {
    initBoard() {
      this.board = Array(this.boardSize).fill(null).map(() => Array(this.boardSize).fill(null))
      this.currentPlayer = 'black'
      this.gameOver = false
      this.winner = null
      this.gameHistory = [] // 히스토리 초기화
    },
    
    placeStone(row, col) {
      console.log('클릭됨:', row, col, '현재 플레이어:', this.currentPlayer)
      console.log('클릭 위치 스타일:', {
        left: (col * 30 + 20) + 'px',
        top: (row * 30 + 20) + 'px'
      })
      
      if (this.gameOver || this.board[row][col] !== null) {
        console.log('이미 돌이 놓여있거나 게임 종료됨')
        return
      }
      
      // 현재 상태를 히스토리에 저장
      this.saveGameState(row, col)
      
      this.board[row][col] = this.currentPlayer
      console.log('돌 놓음:', row, col, '플레이어:', this.currentPlayer)
      console.log('보드 상태:', this.board)
      
      if (this.checkWin(row, col)) {
        this.gameOver = true
        this.winner = this.currentPlayer
        console.log('승리!', this.currentPlayer)
        return
      }
      
      this.currentPlayer = this.currentPlayer === 'black' ? 'white' : 'black'
      console.log('다음 플레이어:', this.currentPlayer)
    },
    
    // 게임 상태를 히스토리에 저장
    saveGameState(row, col) {
      const gameState = {
        row: row,
        col: col,
        player: this.currentPlayer,
        boardSnapshot: JSON.parse(JSON.stringify(this.board)), // 보드 상태 복사
        previousPlayer: this.currentPlayer === 'black' ? 'white' : 'black'
      }
      this.gameHistory.push(gameState)
    },
    
    // 한수 무르기
    undoMove() {
      if (this.gameHistory.length === 0 || this.gameOver) {
        return
      }
      
      // 마지막 수 제거
      const lastMove = this.gameHistory.pop()
      
      // 보드를 이전 상태로 복원
      this.board[lastMove.row][lastMove.col] = null
      
      // 플레이어를 이전 플레이어로 변경
      this.currentPlayer = lastMove.player
      
      // 게임 종료 상태 해제
      this.gameOver = false
      this.winner = null
      
      console.log('한수 무르기 완료:', lastMove.row, lastMove.col)
    },
    
    checkWin(row, col) {
      const directions = [
        [0, 1],   // 가로
        [1, 0],   // 세로
        [1, 1],   // 대각선 ↘
        [1, -1]   // 대각선 ↙
      ]
      
      const player = this.board[row][col]
      
      for (const [dx, dy] of directions) {
        let count = 1
        
        // 정방향으로 확인
        for (let i = 1; i < 5; i++) {
          const newRow = row + dx * i
          const newCol = col + dy * i
          if (this.isValidPosition(newRow, newCol) && this.board[newRow][newCol] === player) {
            count++
          } else {
            break
          }
        }
        
        // 역방향으로 확인
        for (let i = 1; i < 5; i++) {
          const newRow = row - dx * i
          const newCol = col - dy * i
          if (this.isValidPosition(newRow, newCol) && this.board[newRow][newCol] === player) {
            count++
          } else {
            break
          }
        }
        
        if (count >= 5) {
          return true
        }
      }
      
      return false
    },
    
    isValidPosition(row, col) {
      return row >= 0 && row < this.boardSize && col >= 0 && col < this.boardSize
    },
    
    resetGame() {
      this.initBoard()
    }
  }
}
</script>

<style lang="scss" scoped>
.omok-game {
  padding: 20px 0;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.game-board-container {
  display: flex;
  justify-content: center;
  margin: 20px 0;
}

.game-board {
  background: #DEB887;
  border: 3px solid #654321;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  position: relative;
  width: 470px;
  height: 470px;
}

.grid-lines {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.horizontal-line {
  position: absolute;
  width: calc(100% - 40px);
  height: 1px;
  background: #654321;
  left: 20px;
}

.vertical-line {
  position: absolute;
  width: 1px;
  height: calc(100% - 40px);
  background: #654321;
  top: 20px;
}

.intersection-points {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 2;
  pointer-events: none;
}

.intersection-point {
  width: 30px;
  height: 30px;
  position: absolute;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid transparent;
  background: transparent;
  z-index: 5;
  pointer-events: auto;
  
  &:hover {
    border: 1px solid rgba(255, 0, 0, 0.8);
    background: rgba(255, 0, 0, 0.2);
  }
  
  &.has-stone {
    cursor: not-allowed;
    background: transparent;
  }
}

.stone {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
  position: absolute;
  z-index: 20;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  
  &.black-stone {
    background: radial-gradient(circle at 30% 30%, #666, #000);
    border: 1px solid #333;
  }
  
  &.white-stone {
    background: radial-gradient(circle at 30% 30%, #fff, #ccc);
    border: 1px solid #999;
  }
}

.game-info {
  background: #999999;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
  
  .btn {
    font-weight: 500;
    
    &:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }
  }
  
  .btn-warning {
    background: #ffc107;
    border-color: #ffc107;
    color: #212529;
    
    &:hover:not(:disabled) {
      background: #e0a800;
      border-color: #d39e00;
    }
  }
  
  p {
    margin: 0;
    font-weight: 500;
    
    &.text-dark {
      color: #212529 !important;
    }
    
    &.text-white {
      color: #fff !important;
      text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.7);
    }
  }
}

.game-over {
  .alert {
    background: rgba(255, 255, 255, 0.95);
    border: none;
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.2);
  }
}

h1 {
  color: white;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  font-weight: bold;
}

@media (max-width: 768px) {
  .game-board {
    width: 350px;
    height: 350px;
    padding: 15px;
  }
  
  .intersection-point {
    width: 18px;
    height: 18px;
  }
  
  .stone {
    width: 16px;
    height: 16px;
  }
}
</style>
