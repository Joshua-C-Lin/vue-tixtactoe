<template>
  <h2>Tic, Tac, Toe</h2>
  <h3 v-if="!winner">Current Player: {{ currentPlayer }}</h3>
  <h3 v-else-if="winner === 'draw'">DRAW</h3>
  <h3 v-else>Winner: {{ winner }}</h3>
  <button @click="resetGame">Reset Game</button>
  <div class="board">
    <div
      class="cube"
      v-for="(cell, index) in boards"
      :key="index"
      @click="handleClick(index)"
      :class="{ disabled: winner }"
    >
      <!-- X：兩條斜線繪製動畫 -->
      <svg
        v-if="cell === 'X'"
        class="symbol symbol-x"
        viewBox="0 0 100 100"
        xmlns="http://www.w3.org/2000/svg"
      >
        <line x1="15" y1="15" x2="85" y2="85" class="x-line" />
        <line x1="85" y1="15" x2="15" y2="85" class="x-line" />
      </svg>
      <!-- O：圓圈繪製動畫 -->
      <svg
        v-else-if="cell === 'O'"
        class="symbol symbol-o"
        viewBox="0 0 100 100"
        xmlns="http://www.w3.org/2000/svg"
      >
        <circle cx="50" cy="50" r="38" class="o-circle" />
      </svg>
    </div>
  </div>
</template>

<script>
import { ref } from "vue";

export default {
  name: "MainBoard",

  setup() {
    // 改成一維陣列，9 格依序對應 0～8
    const boards = ref(Array(9).fill(""));
    const currentPlayer = ref("O");
    const winner = ref(null);

    // 連線的組合：橫、直、斜
    const winLines = [
      [0, 1, 2],
      [3, 4, 5],
      [6, 7, 8], // 橫
      [0, 3, 6],
      [1, 4, 7],
      [2, 5, 8], // 直
      [0, 4, 8],
      [2, 4, 6], // 斜
    ];

    const checkWinner = (board) => {
      for (const [a, b, c] of winLines) {
        if (board[a] && board[a] === board[b] && board[a] === board[c]) {
          return board[a];
        }
      }
      return null;
    };

    const checkDraw = (board) => {
      return board.every((cell) => cell !== "");
    };

    const handleClick = (index) => {
      if (boards.value[index] || winner.value) return;

      boards.value[index] = currentPlayer.value;

      const win = checkWinner(boards.value);
      if (win) {
        winner.value = win;
        return;
      }
      if (checkDraw(boards.value)) {
        winner.value = "draw";
        return;
      }

      currentPlayer.value = currentPlayer.value === "O" ? "X" : "O";
    };

    const resetGame = () => {
      boards.value = Array(9).fill("");
      currentPlayer.value = "O";
      winner.value = null;
    };

    return {
      boards,
      currentPlayer,
      winner,
      handleClick,
      resetGame,
    };
  },
};
</script>

<style scoped>
.board {
  margin: 10px auto;
  display: flex;
  flex-wrap: wrap;
  width: 450px;
  height: 450px;
  box-sizing: border-box;
}

.cube {
  position: relative;
  width: 150px;
  height: 150px;
  border-right: 1px solid black;
  border-bottom: 1px solid black;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 48px;
  cursor: pointer;
}

/* 第一列補上邊、第一行補左邊，避免雙重邊框 */
.cube:nth-child(-n + 3) {
  border-top: 1px solid black;
}
.cube:nth-child(3n - 2) {
  border-left: 1px solid black;
}

.cube.disabled {
  cursor: default;
  pointer-events: none;
  opacity: 0.8;
}

/* 符號容器 */
.symbol {
  width: 70%;
  height: 70%;
  animation: symbol-pop 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

/* X：兩條線依序繪製 */
.symbol-x {
  overflow: visible;
}

.symbol-x .x-line {
  fill: none;
  stroke: #3498db;
  stroke-width: 6;
  stroke-linecap: round;
  stroke-dasharray: 99;
  stroke-dashoffset: 99;
  animation: draw-line 0.35s ease-out forwards;
}

.symbol-x .x-line:nth-child(2) {
  animation-delay: 0.15s;
}

/* O：圓圈繪製 */
.symbol-o .o-circle {
  fill: none;
  stroke: #e74c3c;
  stroke-width: 6;
  stroke-linecap: round;
  stroke-dasharray: 239;
  stroke-dashoffset: 239;
  animation: draw-circle 0.5s ease-out forwards;
}

@keyframes draw-line {
  to {
    stroke-dashoffset: 0;
  }
}

@keyframes draw-circle {
  to {
    stroke-dashoffset: 0;
  }
}

@keyframes symbol-pop {
  0% {
    transform: scale(0);
    opacity: 0;
  }
  70% {
    transform: scale(1.1);
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}
</style>
