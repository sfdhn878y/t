<template>
  <div class="page">
    <div class="box">
      <h2>Create Drive</h2>
      <form @submit.prevent="createDrive">
        <input v-model="title" placeholder="Title" required />
        <input v-model="skills" placeholder="Skills" />
        <input v-model="salary" placeholder="Salary" />
        <input v-model="location" placeholder="Location" />
        <input v-model="eligibility" placeholder="Eligibility" />
        <input type="date" v-model="deadline" />
        <textarea v-model="description" placeholder="Description"></textarea>
        <button>Create</button>
      </form>
      <button class="back-btn" @click="$router.push('/company_dashboard')">
        Back to Dashboard
      </button>
    </div>
  </div>
</template>

<script>
import api from "../services/api";

export default {
  data() {
    return {
      title: "",
      description: "",
      skills: "",
      salary: "",
      location: "",
      eligibility: "",
      deadline: ""
    };
  },
  methods: {
    createDrive() {
      api.post("/company/create_drive", this.$data)
        .then(() => {
          alert("Drive created");
          this.$router.push("/company_dashboard");
        });
    }
  }
};
</script>

<style scoped>
.page { min-height: 100vh; display: flex; justify-content: center; align-items: center; background: linear-gradient(135deg,#e0e7ff,#f8fafc);}
.box { width: 400px; background:white; padding:30px; border-radius:16px; box-shadow:0 20px 40px rgba(30,64,175,0.2);}
input, textarea {
  width:100%; margin-top:10px; padding:10px; border-radius:10px; border:1px solid #c7d2fe;
}
button {
  width:100%; margin-top:15px; padding:10px; background:#2563eb; color:white; border:none; border-radius:10px;
}
</style>