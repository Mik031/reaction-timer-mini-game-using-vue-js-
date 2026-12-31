
<template>
  <div
    v-if="showBlock"
    class="block"
    @click="stopTimer"
  >
    Click Me!
  </div>
</template>

<script>
export default {
  props: ["delay"],

  emits: ["endGame"],

  data() {
    return {
      showBlock: false,
      startTime: null,
    };
  },

  mounted() {
    setTimeout(() => {
      this.showBlock = true;
      this.startTimer();
    }, this.delay);
  },

  methods: {
    startTimer() {
      this.startTime = performance.now();
    },

    stopTimer() {
      const endTime = performance.now();

      const reactionTime = Math.round(
        endTime - this.startTime
      );

      this.$emit("endGame", reactionTime);
    },
  },
};
</script>

<style scoped>
.block {
  width: 400px;
  height: 220px;
  margin: 40px auto;
  background: #22c55e;
  border-radius: 20px;

  display: flex;
  justify-content: center;
  align-items: center;

  color: #052e16;
  font-size: 28px;
  font-weight: bold;
  cursor: pointer;

  box-shadow: 0 0 40px rgba(34, 197, 94, 0.4);

  animation: appear 0.2s ease-out;
  transition: transform 0.1s;
}

.block:hover {
  background: #4ade80;
}

.block:active {
  transform: scale(0.96);
}

@keyframes appear {
  from {
    opacity: 0;
    transform: scale(0.7);
  }

  to {
    opacity: 1;
    transform: scale(1);
  }
}

@media (max-width: 600px) {
  .block {
    width: 90%;
    height: 180px;
  }
}
</style>
