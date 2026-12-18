
<script setup>
import { ref } from 'vue'

definePageMeta({
  layout: 'default'
})

const phone = ref('')
const submitted = ref(false)

const resetPassword = () => {
  if (!phone.value.trim()) {
    alert('กรุณากรอกเบอร์โทรศัพท์หรืออีเมล')
    return
  }

  submitted.value = true
}
</script>

<template>
  <div class="forgot-page">

    <!-- Icon -->
    <div class="icon-box">
      <svg
        width="38"
        height="38"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.6"
      >
        <rect x="5" y="3" width="14" height="18" rx="2"/>
        <path d="M9 8h6M9 12h6"/>
        <path d="M10 16h4"/>
      </svg>
    </div>

    <!-- Title -->
    <h1>ลืมรหัสผ่าน?</h1>

    <p class="description">
      ไม่ต้องกังวล! กรุณากรอกเบอร์โทรศัพท์<br />
      หรืออีเมลที่ใช้สมัครสมาชิก
      เพื่อดำเนินการตั้งรหัสผ่านใหม่
    </p>

    <!-- Form -->
    <div class="form-group">
      <label>เบอร์โทรศัพท์ หรือ อีเมล</label>

      <input
        v-model="phone"
        type="text"
        placeholder="กรอกเบอร์โทรศัพท์ หรือ อีเมล"
      />
    </div>

    <!-- Submit -->
    <button
      class="submit-button"
      @click="resetPassword"
    >
      ส่งคำขอตั้งรหัสผ่านใหม่
    </button>

    <!-- Success -->
    <div v-if="submitted" class="success-box">
      <p>ส่งคำขอเรียบร้อยแล้ว</p>
      <small>
        หากข้อมูลตรงกับบัญชีที่ลงทะเบียนไว้
        จะมีขั้นตอนสำหรับตั้งรหัสผ่านใหม่ให้ดำเนินการต่อ
      </small>
    </div>

    <!-- Back Login -->
    <NuxtLink to="/login" class="back-link">
      ← กลับไปหน้าเข้าสู่ระบบ
    </NuxtLink>

  </div>
</template>

<style scoped>
.forgot-page {
  min-height: 844px;
  padding: 65px 25px 35px;
  background: #f3f6fb;
  text-align: center;
  color: #263c56;
}

.icon-box {
  width: 85px;
  height: 85px;
  border-radius: 50%;
  background: #e4ebf5;
  color: #263c56;
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 0 auto 25px;
}

h1 {
  font-size: 25px;
  margin-bottom: 15px;
}

.description {
  font-size: 13px;
  color: #7a8799;
  line-height: 1.8;
  margin-bottom: 35px;
}

.form-group {
  text-align: left;
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  margin-bottom: 9px;
}

.form-group input {
  width: 100%;
  height: 48px;
  border: 1px solid #dfe6ef;
  border-radius: 10px;
  padding: 0 13px;
  outline: none;
  font-size: 13px;
  background: white;
  font-family: inherit;
}

.form-group input:focus {
  border-color: #263c56;
}

.submit-button {
  width: 100%;
  height: 48px;
  border: none;
  border-radius: 10px;
  background: #263c56;
  color: white;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.submit-button:hover {
  background: #344f70;
}

.success-box {
  margin-top: 20px;
  padding: 15px;
  background: #e7f5ed;
  border-radius: 10px;
  color: #26734d;
  text-align: left;
}

.success-box p {
  font-size: 13px;
  font-weight: bold;
  margin-bottom: 5px;
}

.success-box small {
  font-size: 11px;
  line-height: 1.6;
}

.back-link {
  display: inline-block;
  margin-top: 30px;
  color: #263c56;
  font-size: 13px;
  font-weight: 600;
  text-decoration: none;
}

@media (max-width: 480px) {
  .forgot-page {
    min-height: 100vh;
  }
}
</style>
