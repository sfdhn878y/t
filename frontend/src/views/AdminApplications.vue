<template>
    <div class="page">
      <div class="box">
        <h2>Applications</h2>
        <div v-for="a in apps" :key="a.id" class="card">
          <p><b>{{ a.student }}</b></p>
          <p>{{ a.company }}</p>
          <p>{{ a.job }}</p>
          <p>Status: {{ a.status }}</p>
        </div>
        <button class="back-btn" @click="$router.push('/admin')">
          Go Back to Dashboard
        </button>
      </div>
    </div>
  </template>
  
  <script>
  import api from "../services/api";
  
  export default {
    data() {
      return { apps: [] };
    },
  
    mounted() {
      api.get("/admin/applications").then(res => {
        this.apps = res.data;
      });
    }
  };
  </script>
  
  <style scoped>
  .page {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background: linear-gradient(135deg,#e0e7ff,#f8fafc);
  }
  
  .box {
    width: 400px;
    background: white;
    padding: 30px;
    border-radius: 16px;
  }
  
  .back-btn {
    width: 100%;
    margin-bottom: 10px;
    padding: 10px;
    background: #16a34a;
    color: white;
    border: none;
    border-radius: 10px;
  }
  
  .card {
    background: #f1f5f9;
    padding: 10px;
    margin-top: 10px;
    border-radius: 10px;
  }
  </style>