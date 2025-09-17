<template>
  <div>
    <h2>Child Component</h2>
    <p>Count nhận từ cha: {{ count }}</p>
  </div>
</template>

<script setup>
import { onMounted, onUpdated, onUnmounted } from "vue";
import { defineProps } from "vue";

// Nhận props từ component cha
const props = defineProps({
  count: Number
});

// lifecycle hooks
onMounted(() => {
  console.log("🔵 Child component đã Mounted (hiển thị DOM).");
});

onUpdated(() => {
  console.log("🟢 Child component Updated (DOM được cập nhật).");
});

onUnmounted(() => {
  console.log("🔴 Child component đã bị Unmounted (gỡ khỏi DOM).");
});
</script>
