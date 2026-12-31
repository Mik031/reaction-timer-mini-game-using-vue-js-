
<template>
  <div class="result">
    <p class="label">Your reaction time</p>

    <h2>{{ score }} ms</h2>

    <p v-if="score < 250" class="rank fast">
      You are too fast. Are you cheating...? 😂
    </p>

    <p v-else-if="score < 500" class="rank normal">
      You are normal. Try faster... 😎
    </p>

    <p v-else class="rank slow">
      You are an old man. Slow hands haha... 🐢
    </p>
  </div>
</template>

<script>
export default {
  props: ["score"],
};
</script>

<style scoped>
.result {
  margin-top: 40px;
  padding: 30px 40px;
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 20px;
  text-align: center;

  animation: fadeIn 0.4s ease;
}

.label {
  color: #94a3b8;
  font-size: 16px;
}

h2 {
  color: #60a5fa;
  font-size: 48px;
  margin: 15px 0;
}

.rank {
  font-size: 18px;
  font-weight: bold;
}

.fast {
  color: #22c55e;
}

.normal {
  color: #eab308;
}

.slow {
  color: #ef4444;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
