<template>
  <div class="page">
    <div class="box">
      <h2>My Applications</h2>

      <div v-for="a in apps" :key="a.id" class="card">
        <p><b>{{ a.job_title }}</b></p>
        <p>{{ a.company }}</p>

        <p>Status: {{ a.status }}</p>

        <p v-if="a.status === 'Rejected' && a.feedback" class="reject">
          Rejected: {{ a.feedback }}
        </p>

        <div v-if="a.status === 'Shortlisted'" class="shortlist">
          <p>Interview: {{ a.interview_datetime }}</p>
          <p>Mode: {{ a.interview_mode }}</p>

          <a
            v-if="a.interview_link"
            :href="a.interview_link"
            target="_blank"
          >
            Join Interview
          </a>
        </div>

        <p v-if="a.status === 'Selected'" class="selected">
          You are Selected
        </p>

        <p v-if="a.remarks && a.status !== 'Selected'">
          {{ a.remarks }}
        </p>
      </div>

      <button class="back-btn" @click="$router.push('/student-dashboard')">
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
      apps: []
    };
  },

  mounted() {
    api.get("/student/applications")
      .then(res => {
        this.apps = res.data;
      });
  }
};
</script>

<style scoped>
.page {
  display:flex;
  justify-content:center;
  align-items:center;
  min-height:100vh;
  background:linear-gradient(135deg,#e0e7ff,#f8fafc);
}

.box {
  width:420px;
  background:white;
  padding:30px;
  border-radius:16px;
}

.card {
  background:#f1f5f9;
  padding:12px;
  margin-top:12px;
  border-radius:10px;
}

.reject {
  color:red;
  font-weight:600;
}

.shortlist {
  background:#e0f2fe;
  padding:8px;
  border-radius:8px;
  margin-top:5px;
}

.selected {
  color:green;
  font-weight:700;
}

.back-btn {
  width:100%;
  margin-top:15px;
  padding:10px;
  background:#2563eb;
  color:white;
  border:none;
  border-radius:10px;
}
</style>