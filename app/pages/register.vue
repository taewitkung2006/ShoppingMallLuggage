
<script setup>
definePageMeta({
  layout: 'default'
})
</script>

<template>
  <div class="register-page">
    <h1>สมัครสมาชิก</h1>
    <p>สร้างบัญชีเพื่อใช้บริการรับฝากของ</p>

    <input type="text" placeholder="ชื่อ-นามสกุล" />
    <input type="text" placeholder="เบอร์โทรศัพท์" />
    <input type="email" placeholder="อีเมล" />
    <input type="password" placeholder="รหัสผ่าน" />
    <input type="password" placeholder="ยืนยันรหัสผ่าน" />

    <button>สมัครสมาชิก</button>

    <p>
      มีบัญชีอยู่แล้ว?
      <NuxtLink to="/login">เข้าสู่ระบบ</NuxtLink>
    </p>
  </div>
</template>

<style scoped>
.register-page {
  padding: 35px 25px;
  text-align: center;
  color: #263c56;
}

h1 {
  margin-bottom: 10px;
}

p {
  font-size: 13px;
  margin: 15px 0;
}

input {
  width: 100%;
  padding: 14px;
  margin: 8px 0;
  border: 1px solid #ddd;
  border-radius: 10px;
}

button {
  width: 100%;
  padding: 14px;
  margin-top: 15px;
  background: #263c56;
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
}

a {
  color: #263c56;
  font-weight: bold;
  text-decoration: none;
}
</style>
