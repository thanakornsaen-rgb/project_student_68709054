<template>
  <div class="container my-5">
    <div class="card shadow-lg border-0 rounded-4">
      
      <!-- Header -->
      <div class="card-header bg-dark text-white rounded-top-4">
        <h4 class="mb-0">📚 ข้อมูลนักเรียน</h4>
      </div>

      <div class="card-body">

        <!-- Loading -->
        <div v-if="loading" class="text-center py-4">
          <div class="spinner-border text-primary"></div>
          <p class="mt-2">กำลังโหลดข้อมูล...</p>
        </div>

        <!-- Error -->
        <div v-else-if="error" class="alert alert-danger text-center">
          {{ error }}
        </div>

        <!-- Table -->
        <div v-else class="table-responsive">
          <table class="table table-hover align-middle text-center">
            <thead class="table-dark">
              <tr>
                <th>ลำดับที่</th>
                <th>ชื่อ</th>
                <th>นามสกุล</th>
                <th>เบอร์โทร</th>
                <th>อีเมล</th>
                <th>คณะ</th>
              </tr>
            </thead>

            <tbody>
              <tr v-for="item in students" :key="item.id">
                <td class="fw-bold text-primary">{{ item.id }}</td>

                <td>{{ item.first_name }}</td>
                <td>{{ item.last_name }}</td>

                <td>
                  <span class="badge bg-info text-dark px-3 py-2">
                    {{ item.phone }}
                  </span>
                </td>

                <td class="text-muted">
                  {{ item.email }}
                </td>

                <td>
                  <span class="badge bg-success px-3 py-2">
                    {{ item.faculty }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const students = ref([])
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const res = await fetch('http://localhost/project_student_68709054/php_api/show_students.php')

    if (!res.ok) throw new Error()

    students.value = await res.json()
  } catch (err) {
    error.value = 'โหลดข้อมูลไม่สำเร็จ'
  } finally {
    loading.value = false
  }
})
</script>