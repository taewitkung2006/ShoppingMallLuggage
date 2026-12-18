
<template>
  <div class="app-layout">
    <main class="app-container">
      <slot />
    </main>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body,
#__nuxt {
  min-height: 100%;
  font-family: Arial, "Noto Sans Thai", sans-serif;
}

body {
  background: #17191d;
}

.app-layout {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 30px;
  background: #eef1f6;
}

.app-container {
  width: 100%;
  max-width: 1440px;
  min-height: 100vh;
  background: #f3f6fb;
  position: relative;
  overflow: hidden;
}

/* Mobile */
@media (max-width: 768px) {
  .app-layout {
    padding: 0;
    background: #f3f6fb;
  }

  .app-container {
    min-height: 100dvh;
    width: 100%;
    max-width: 100%;
  }
}
</style>
