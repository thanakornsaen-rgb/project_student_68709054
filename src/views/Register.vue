<template>
  <div class="container my-5">
    <div class="d-flex justify-content-center align-items-center vh-100">
      <div class="card shadow p-4" style="width: 400px; border-radius: 15px;">

        <h3 class="text-center mb-4">Register</h3>

        <form @submit.prevent="addStudent">

          <div class="mb-3">
            <label class="form-label">ชื่อ</label>
            <input type="text" class="form-control" v-model="form.first_name" placeholder="ชื่อ" required>
          </div>

          <div class="mb-3">
            <label class="form-label">นามสกุล</label>
            <input type="text" class="form-control" v-model="form.last_name" placeholder="นามสกุล" required>
          </div>

          <div class="mb-3">
            <label class="form-label">เบอร์โทรศัพท์</label>
            <input type="text" class="form-control" v-model="form.phone" placeholder="เบอร์โทรศัพท์" required>
          </div>

          <div class="mb-3">
            <label class="form-label">อีเมล</label>
            <input type="text" class="form-control" v-model="form.email" placeholder="อีเมล" required>
          </div>

          <div class="mb-3">
            <label class="form-label">คณะ</label>
            <select class="form-select" v-model="form.faculty" required>
              <option value="" disabled>เลือกคณะ</option>
              <option value="วิทยาศาสตร์">วิทยาศาสตร์</option>
              <option value="วิศวกรรมศาสตร์">วิศวกรรมศาสตร์</option>
              <option value="บุคคล">บริหารธุรกิจ</option>
              <option value="เทคโนโลยีสารสนเทศ">เทคโนโลยีสารสนเทศ</option>
              <option value="ครุศาสตร์">ครุศาสตร์</option>
            </select>
          </div>

          <button type="submit" class="btn btn-dark w-100">
            บันทึก
          </button>

        </form>

        <!-- แสดงผล -->
        <div v-if="message" class="alert mt-3" :class="status === 'success' ? 'alert-success' : 'alert-danger'">
          {{ message }}
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: {
        first_Name: '',
        last_Name: '',
        phone: '',
        email: '',
        faculty: ''
      },
      message: '',
      status: ''
    }
  },
  methods: {
    async addStudent() {
      try {
        const res = await fetch('http://localhost/project_student_68709054/php_api/add_student.php', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(this.form)
        });

        const result = await res.json();

        this.message = result.message;
        this.status = result.status;

        // เคลียร์ฟอร์ม
        if (result.status === 'success') {
          this.form = {
            first_Name: '',
            last_Name: '',
            phone: '',
            email: '',
            faculty: ''
          };
        }

      } catch (error) {
        this.message = 'เชื่อมต่อ API ไม่สำเร็จ';
        this.status = 'error';
      }
    }
  }
}
</script>