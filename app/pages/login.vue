<script setup>
import { ref } from 'vue'

definePageMeta({
  layout: 'default'
})

const userType = ref('customer')
const phone = ref('')
const password = ref('')
const rememberMe = ref(false)
const showPassword = ref(false)

const login = async () => {
  if (!phone.value || !password.value) {
    alert('กรุณากรอกข้อมูลให้ครบถ้วน')
    return
  }

  // Login สำหรับ Customer
  if (userType.value === 'customer') {
    alert('เข้าสู่ระบบลูกค้าสำเร็จ')
    await navigateTo('/customer/dashboard')
  }

  // Login สำหรับ Admin
  else if (userType.value === 'staff') {
    alert('เข้าสู่ระบบผู้ดูแลระบบสำเร็จ')
    await navigateTo('/admin/dashboard')
  }
}

const goRegister = () => {
  navigateTo('/register')
}

const forgotPassword = () => {
  navigateTo('/forgot-password')
}
</script>

<template>
  <div class="login-page">

    <section class="hero">

      <div class="hero-overlay"></div>

      <div class="hero-content">

        <div class="logo">
          <svg
            width="34"
            height="34"
            viewBox="0 0 24 24"
            fill="none"
            stroke="white"
            stroke-width="1.5"
          >
            <rect x="5" y="3" width="14" height="18" rx="2" />
            <path d="M9 7h6M9 11h6M9 15h2" />
            <circle cx="15" cy="15" r="1" />
          </svg>
        </div>

        <h1>
          ระบบรับฝากของ<br />
          ในห้างสรรพสินค้า
        </h1>

        <p>
          สะดวก ปลอดภัย ให้คุณช้อปปิ้งได้เต็มที่
        </p>

      </div>

    </section>

    <section class="login-card">

      <div class="user-tabs">

        <button
          :class="{ active: userType === 'customer' }"
          @click="userType = 'customer'"
        >
          ลูกค้า (Customer)
        </button>

        <button
          :class="{ active: userType === 'staff' }"
          @click="userType = 'staff'"
        >
          เจ้าหน้าที่ (Staff)
        </button>

      </div>

      <div class="form-group">

        <label>เบอร์โทรศัพท์ หรือ อีเมล (Phone / Email)</label>

        <input
          v-model="phone"
          type="text"
          placeholder="กรอกเบอร์โทรศัพท์ หรือ อีเมล"
        />
      </div>

      <div class="form-group">

        <label>รหัสผ่าน (Password)</label>

        <div class="password-box">

          <input
            v-model="password"
            :type="showPassword ? 'text' : 'password'"
            placeholder="กรอกรหัสผ่าน"
          />

          <button
            type="button"
            class="eye-button"
            @click="showPassword = !showPassword"
          >
            <svg
              v-if="!showPassword"
              width="18"
              height="18"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.7"
            >
              <path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7-10-7-10-7Z"/>
              <circle cx="12" cy="12" r="3"/>
            </svg>

            <svg
              v-else
              width="18"
              height="18"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.7"
            >
              <path d="m3 3 18 18"/>
              <path d="M10.6 10.6a2 2 0 0 0 2.8 2.8"/>
              <path d="M9.9 5.2A10.8 10.8 0 0 1 12 5c6.5 0 10 7 10 7a14 14 0 0 1-3 3.7"/>
              <path d="M6.2 6.2C3.5 8 2 12 2 12s3.5 7 10 7c1.5 0 2.8-.3 4-.8"/>
            </svg>
          </button>

        </div>

      </div>

      <div class="form-options">

        <label class="remember">

          <input
            type="checkbox"
            v-model="rememberMe"
          />

          <span>จดจำการเข้าสู่ระบบ</span>

        </label>

        <button
          class="forgot-button"
          @click="forgotPassword"
        >
          ลืมรหัสผ่าน?
        </button>

      </div>

      <button
        class="login-button"
        @click="login"
      >
        เข้าสู่ระบบ (Log In)
      </button>

      <div class="register-section">

        <p>ยังไม่มีบัญชีผู้ใช้งาน?</p>

        <button @click="goRegister">
          สมัครสมาชิกใหม่ (Register)
        </button>

      </div>

    </section>

    <footer class="login-footer">

      <div class="security-icon">
        <svg
          width="16"
          height="16"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.5"
        >
          <path d="M12 22s8-4 8-11V5l-8-3-8 3v6c0 7 8 11 8 11Z"/>
          <path d="m9 12 2 2 4-4"/>
        </svg>
      </div>

      <p>
        ข้อมูลของคุณได้รับการดูแลอย่างปลอดภัย
      </p>

    </footer>

  </div>
</template>

<style scoped>
.login-page {
  min-height: 844px;
  width: 100%;
  background: #f3f6fb;
  position: relative;
  padding-bottom: 35px;
}

.hero {
  height: 265px;
  position: relative;
  background-image: url('/images/Lion.jpg');
  background-size: cover;
  background-position: center;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  text-align: center;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: rgba(14, 25, 38, 0.68);
}

.hero-content {
  position: relative;
  z-index: 1;
  padding-top: 10px;
}

.logo {
  width: 58px;
  height: 58px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.16);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 12px;
  border: 1px solid rgba(255,255,255,0.3);
}

.hero h1 {
  font-size: 23px;
  line-height: 1.5;
  font-weight: 700;
  margin-bottom: 8px;
}

.hero p {
  font-size: 12px;
  color: #e0e5ec;
}

.login-card {
  position: relative;
  z-index: 2;
  width: calc(100% - 36px);
  margin: -28px auto 0;
  background: white;
  border-radius: 22px;
  padding: 18px 18px 22px;
  box-shadow: 0 8px 25px rgba(31, 48, 70, 0.08);
}

.user-tabs {
  display: flex;
  gap: 5px;
  padding: 5px;
  background: #f0f3f8;
  border-radius: 12px;
  margin-bottom: 20px;
}

.user-tabs button {
  width: 50%;
  border: none;
  padding: 11px 5px;
  border-radius: 9px;
  background: transparent;
  color: #7a8799;
  font-size: 12px;
  cursor: pointer;
}

.user-tabs button.active {
  background: white;
  color: #263c56;
  font-weight: 700;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}

.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  font-size: 12px;
  color: #263c56;
  font-weight: 600;
  margin-bottom: 8px;
}

.form-group input {
  width: 100%;
  height: 46px;
  border: 1px solid #e0e7f0;
  border-radius: 10px;
  padding: 0 13px;
  outline: none;
  font-size: 12px;
  color: #263c56;
  background: white;
  font-family: inherit;
}

.form-group input:focus {
  border-color: #263c56;
  box-shadow: 0 0 0 3px rgba(38,60,86,0.08);
}

.form-group input::placeholder {
  color: #a3adbb;
}

.password-box {
  position: relative;
}

.password-box input {
  padding-right: 42px;
}

.eye-button {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  border: none;
  background: transparent;
  color: #728198;
  cursor: pointer;
  display: flex;
  align-items: center;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 5px 0 22px;
}

.remember {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 11px;
  color: #718096;
  cursor: pointer;
}

.remember input {
  width: 15px;
  height: 15px;
  accent-color: #263c56;
}

.forgot-button {
  border: none;
  background: transparent;
  color: #263c56;
  font-size: 11px;
  font-weight: 700;
  cursor: pointer;
}

.login-button {
  width: 100%;
  height: 48px;
  background: #263c56;
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: 0.2s;
}

.login-button:hover {
  background: #344f70;
}

.login-button:active {
  transform: scale(0.98);
}

.register-section {
  text-align: center;
  margin-top: 20px;
}

.register-section p {
  font-size: 11px;
  color: #8b98a9;
  margin-bottom: 7px;
}

.register-section button {
  background: transparent;
  border: none;
  color: #263c56;
  font-weight: 700;
  font-size: 12px;
  cursor: pointer;
}

.login-footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 35px;
  color: #8b98a9;
}

.login-footer p {
  font-size: 10px;
}

.security-icon {
  color: #8292a7;
}

@media (max-width: 480px) {
  .login-page {
    min-height: 100vh;
  }

  .hero {
    height: 245px;
  }

  .login-card {
    margin-top: -25px;
  }
}

/* Desktop */
@media (min-width: 769px) {
  .login-page {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 40px 20px;
  }

  .hero {
    width: 100%;
    max-width: 650px;
    height: 280px;
    border-radius: 20px 20px 0 0;
  }

  .login-card {
    width: 100%;
    max-width: 650px;
    margin: -25px auto 0;
    padding: 30px 40px;
  }

  .hero h1 {
    font-size: 28px;
  }

  .login-footer {
    margin-top: 25px;
  }
}

/* Mobile */
@media (max-width: 768px) {
  .login-page {
    min-height: 100dvh;
    padding-bottom: 25px;
  }

  .hero {
    width: 100%;
    height: 245px;
    border-radius: 0;
  }

  .login-card {
    width: calc(100% - 36px);
    padding: 18px;
  }
}

</style>