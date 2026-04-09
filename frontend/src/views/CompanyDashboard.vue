<template>
  <div class="page">
    <div class="box">
      <h2>Company Dashboard</h2>

      <!-- COMPANY INFO -->
      <div class="card">
        <p><b>{{ data.company_name || "No Name" }}</b></p>
        <p>{{ data.industry || "No Industry" }}</p>
        <p>{{ data.website || "No Website" }}</p>
      </div>

      <!-- ACTION BUTTONS -->
      <div class="button-row">
        <button @click="$router.push('/company/profile')">Company Profile</button>
        <button @click="$router.push('/company/drives')">Manage Drives</button>
      </div>

      <!-- ANALYTICS -->
      <h3>Analytics</h3>
      <div class="stats">
        <div class="stat-card">
          <p>Total Jobs</p>
          <h4>{{ stats.total_jobs || 0 }}</h4>
        </div>
        <div class="stat-card">
          <p>Applications</p>
          <h4>{{ stats.total_applications || 0 }}</h4>
        </div>
        <div class="stat-card">
          <p>Shortlisted</p>
          <h4>{{ stats.shortlisted || 0 }}</h4>
        </div>
        <div class="stat-card">
          <p>Selected</p>
          <h4>{{ stats.selected || 0 }}</h4>
        </div>
        <div class="stat-card">
          <p>Rejected</p>
          <h4>{{ stats.rejected || 0 }}</h4>
        </div>
      </div>

      <!-- REPORT BUTTON -->
      <button @click="downloadReport" :disabled="reportLoading">
        {{ reportLoading ? reportStatusMsg : "Download Report" }}
      </button>

      <!-- DRIVES -->
      <h3>Your Drives</h3>
      <div v-for="d in data.drives" :key="d.id" class="card">
        <p><b>{{ d.title }}</b></p>
        <p>Applicants: {{ d.applicants_count }}</p>
        <p>Status: {{ d.is_close ? "Closed" : "Open" }}</p>
        <div class="button-row">
          <button @click="goToApplicants(d.id)">Applicants</button>
        </div>
      </div>

      <button @click="$router.push('/company/create-drive')">Create Drive</button>
      <button class="logout-btn" @click="logout">Logout</button>
    </div>
  </div>
</template>

<script>
import api from "../services/api";

export default {
  data() {
    return {
      data: { drives: [] },
      stats: {},

      // report stuff
      reportLoading: false,
      reportStatusMsg: "Generating...",
      pollInterval: null,
    };
  },

  mounted() {
    api
      .get("/company/get_profile")
      .then(() => {
        this.fetchDashboard();
      })
      .catch(() => {
        this.$router.push("/company/profile");
      });
  },

  beforeUnmount() {
    // clear polling if user leaves page
    if (this.pollInterval) {
      clearInterval(this.pollInterval);
      this.pollInterval = null;
    }
  },

  methods: {

    // ================= DASHBOARD =================
    fetchDashboard() {
      api.get("/company/dashboard")
        .then((res) => {
          this.data = res.data;
        })
        .catch(() => {
          alert("Error loading dashboard");
        });

      api.get("/company/reports")
        .then((res) => {
          this.stats = res.data;
        })
        .catch(() => {
          console.log("stats error");
        });
    },

    goToApplicants(id) {
      this.$router.push(`/company/applications/${id}`);
    },

    // ================= REPORT =================

    async downloadReport() {

      // prevent double click
      if (this.reportLoading) return;

      this.reportLoading = true;
      this.reportStatusMsg = "Generating...";

      try {

        // step 1 -> start celery task
        const res = await api.get("/admin/generate-report");

        const taskId = res.data.task_id;

        if (!taskId) {
          alert("Task not created properly");
          this.reportLoading = false;
          return;
        }

        // just in case previous interval exists
        if (this.pollInterval) {
          clearInterval(this.pollInterval);
          this.pollInterval = null;
        }

        // step 2 -> start polling
        this.startPolling(taskId);

      } catch (err) {
        console.log(err);
        alert("Failed to start report");
        this.reportLoading = false;
      }
    },

    // polling function (human style naming 😄)
    startPolling(taskId) {

      this.pollInterval = setInterval(async () => {

        try {

          const res = await api.get(`/admin/report-status/${taskId}`);

          const status = res.data.status;
          const downloadUrl = res.data.download_url;

          // ===== DONE =====
          if (status === "done") {

            clearInterval(this.pollInterval);
            this.pollInterval = null;

            this.reportLoading = false;
            this.reportStatusMsg = "Download Report";

            // open file
            window.open(`http://127.0.0.1:5000${downloadUrl}`, "_blank");
          }

          // ===== FAILED =====
          else if (status === "failed") {

            clearInterval(this.pollInterval);
            this.pollInterval = null;

            this.reportLoading = false;
            alert("Report failed. Check backend logs.");
          }

          // ===== STILL RUNNING =====
          else {
            this.reportStatusMsg = "Please wait...";
          }

        } catch (err) {

          clearInterval(this.pollInterval);
          this.pollInterval = null;

          this.reportLoading = false;
          alert("Error while checking report status");
        }

      }, 2000); // every 2 sec
    },

    // ================= LOGOUT =================
    logout() {
      localStorage.clear();
      this.$router.push("/login");
    },
  },
};
</script>

<style scoped>
.page {
  min-height: 100vh;
  width: 100%;
  background: #f1f5f9;
  padding: 20px;
}

.box {
  width: 100%;
  max-width: 1200px;
  margin: auto;
  background: white;
  padding: 25px;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

h2 {
  color: #1e3a8a;
}

h3 {
  margin-top: 20px;
  color: #1e40af;
}

/* cards */
.card {
  background: #f1f5f9;
  padding: 12px;
  margin-top: 10px;
  border-radius: 10px;
}

/* stats grid */
.stats {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-top: 10px;
}

.stat-card {
  flex: 1;
  min-width: 120px;
  background: #e0f2fe;
  padding: 10px;
  border-radius: 10px;
  text-align: center;
}

/* buttons */
button {
  width: 100%;
  margin-top: 10px;
  padding: 10px;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
}

button:hover {
  transform: translateY(-2px);
}

.button-row {
  display: flex;
  gap: 10px;
}

.logout-btn {
  background: #ef4444;
}
</style>