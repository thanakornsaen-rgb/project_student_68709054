<template>
  <div class="container my-5">

    <!-- Hero Section -->
    <div class="hero text-center text-white p-5 rounded-4 shadow-lg">

      <!-- Icon -->
      <div class="mb-3">
        <i class="bi bi-mortarboard-fill display-3"></i>
      </div>

      <!-- Title -->
      <h1 class="fw-bold display-4">
        Welcome
      </h1>

      <!-- Subtitle -->
      <p class="lead mt-3">
        ระบบจัดการข้อมูลนักเรียน 🎓
      </p>

      <!-- Button -->
      <div class="mt-4">
        <button class="btn btn-light btn-lg px-5 rounded-pill fw-bold btn-register">
          <a class="nav-link active" aria-current="page" href="/register">➕ ลงทะเบียนนักเรียน</a>
        </button>
      </div>

    </div>

  </div>
</template>

<style scoped>
/* พื้นหลัง gradient */
.hero {
  background: linear-gradient(135deg, #4e73df, #1cc88a);
}

/* ปุ่ม animation */
.btn-register {
  transition: all 0.3s ease;
}

.btn-register:hover {
  transform: scale(1.05);
  box-shadow: 0 8px 20px rgba(0,0,0,0.2);
}
</style>