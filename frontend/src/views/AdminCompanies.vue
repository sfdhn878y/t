<template>
    <div class="page">
      <div class="box">
        <h2>Companies</h2>
        <div v-for="c in companies" :key="c.id" class="card">
          <p><b>{{ c.name }}</b></p>
          <p>{{ c.email }}</p>
          <p>Status: {{ c.is_approved ? "Approved" : "Rejected" }}</p>
  
          <div class="button-row">
            <button @click="approve(c.id)">Approve</button>
            <button @click="reject(c.id)">Reject</button>
          </div>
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
      return { companies: [] };
    },
  
    mounted() {
      api.get("/admin/companies").then(res => {
        this.companies = res.data;
      });
    },
  
    methods: {
      approve(id) {
        api.post(`/admin/company/${id}/approve`).then(() => location.reload());
      },
      reject(id) {
        api.post(`/admin/company/${id}/reject`).then(() => location.reload());
      }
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
  
  .button-row {
    display: flex;
    gap: 10px;
  }
  
  button {
    flex: 1;
    padding: 10px;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 10px;
  }
  </style>