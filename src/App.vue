
<template>
  <div class="game-container">
    <h1>How fast can you catch me?</h1>

    <p class="subtitle">
      Test your reaction speed!
    </p>

    <button
      @click="start"
      :disabled="isPlaying"
    >
      {{ end ? "Play Again" : "Start Game" }}
    </button>

    <!-- Show Block only while playing -->
    <Block
      v-if="isPlaying"
      :delay="delay"
      @endGame="endGame"
    />

    <!-- Show Result only after game ends -->
    <Result
      v-else-if="end"
      :score="score"
    />

    <p v-else class="instruction">
      Click Start Game and wait for the green block.
    </p>
  </div>
</template>

<script>
import Block from "./components/Block.vue";
import Result from "./components/Result.vue";

export default {
  name: "App",

  components: {
    Block,
    Result,
  },

  data() {
    return {
      isPlaying: false,
      delay: null,
      score: 0,
      end: false,
    };
  },

  methods: {
    start() {
      this.end = false;
      this.score = 0;
      this.isPlaying = true;

      this.delay = 2000 + Math.random() * 5000;
    },

    endGame(score) {
      this.score = score;
      this.isPlaying = false;
      this.end = true;
    },
  },
};
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0f172a;
  color: white;
}

.game-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 20px;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

.subtitle {
  color: #94a3b8;
  margin-bottom: 30px;
}

button {
  background: #3b82f6;
  color: white;
  border: none;
  padding: 14px 35px;
  border-radius: 12px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

button:hover:not(:disabled) {
  background: #2563eb;
  transform: translateY(-3px);
}

button:disabled {
  background: #475569;
  cursor: not-allowed;
}

.instruction {
  margin-top: 30px;
  color: #94a3b8;
}

@media (max-width: 600px) {
  h1 {
    font-size: 1.8rem;
  }
}
</style>
