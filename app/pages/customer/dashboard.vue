<script setup>
definePageMeta({
  layout: 'default'
})
</script>

<template>
  <div class="dashboard">
    <h1>หน้าหลักลูกค้า</h1>
    <p>ยินดีต้อนรับเข้าสู่ระบบรับฝากของ</p>

    <button @click="navigateTo('/login')">
      ออกจากระบบ
    </button>
  </div>
</template>

<style scoped>
.dashboard {
  padding: 30px;
  color: #263c56;
}

button {
  margin-top: 20px;
  padding: 12px 25px;
  background: #263c56;
  color: white;
  border: none;
  border-radius: 8px;
}
</style>