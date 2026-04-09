<template>
    <div class="page">
      <div class="box">
        <h2>Create Company Profile</h2>
  
        <form @submit.prevent="createProfile">
          <input v-model="company_name" placeholder="Company Name" required />
          <input v-model="industry" placeholder="Industry" />
          <input v-model="website" placeholder="Website" />
          <input v-model="location" placeholder="Location" />
          <input v-model="company_size" placeholder="Company Size" />
  
          <button>Create Profile</button>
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
        company_name: "",
        industry: "",
        website: "",
        location: "",
        company_size: ""
      };
    },
    methods: {
      createProfile() {
        api.post("/company/create_profile", this.$data)
          .then(() => {
            alert("Profile created");
            this.$router.push("/company_dashboard");
          });
      }
    }
  };
  </script>
  <style scoped>
  .page { min-height:100vh; display:flex; justify-content:center; align-items:center; background:linear-gradient(135deg,#e0e7ff,#f8fafc);}
  .box { width:400px; background:white; padding:30px; border-radius:16px;}
  input {
    width:100%; margin-top:10px; padding:10px; border-radius:10px; border:1px solid #c7d2fe;
  }
  button {
    width:100%; margin-top:15px; padding:10px; background:#2563eb; color:white; border:none; border-radius:10px;
  }
  </style>