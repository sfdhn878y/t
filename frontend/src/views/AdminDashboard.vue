<template>
  <div class="page">

    <!-- top nav -->
    <div class="nav">
      <h2>Admin Dashboard</h2>

      <div class="nav-btns">
        <button @click="$router.push('/admin/companies')">Companies</button>
        <button @click="$router.push('/admin/drives')">Drives</button>
        <button @click="$router.push('/admin/applications')">Applications</button>
        <button class="logout" @click="logout">Logout</button>
      </div>
    </div>

    <!-- main box -->
    <div class="box">

      <!-- search -->
      <input
        v-model="query"
        @input="handleSearch"
        placeholder="Search students or companies..."
        class="search-box"
      />

      <!-- loading -->
      <div v-if="loading" class="center">Searching...</div>

      <!-- search results -->
      <div v-else-if="query.length > 0" class="results">

        <!-- students -->
        <h3>Students</h3>
        <div v-if="results.students.length === 0" class="empty">
          No students found
        </div>

        <div class="grid">
          <div v-for="s in results.students" :key="s.id" class="card">
            👨‍🎓 {{ s.name }}
          </div>
        </div>

        <!-- companies -->
        <h3>Companies</h3>
        <div v-if="results.companies.length === 0" class="empty">
          No companies found
        </div>

        <div class="grid">
          <div v-for="c in results.companies" :key="c.id" class="card">
            🏢 {{ c.name }}
          </div>
        </div>

      </div>

      <!-- dashboard stats -->
      <div v-else class="grid stats">
        <div class="card big">👨‍🎓 Students <br /> {{ data.total_students || 0 }}</div>
        <div class="card big">🏢 Companies <br /> {{ data.total_companies || 0 }}</div>
        <div class="card big">📅 Drives <br /> {{ data.total_drives || 0 }}</div>
      </div>

    </div>
  </div>
</template>

<script>
import api from "../services/api";

export default {
  data() {
    return {
      data: {},
      query: "",
      loading: false,

      // simple debounce timer
      timer: null,

      results: {
        students: [],
        companies: []
      }
    };
  },

  mounted() {
    // load dashboard numbers
    api.get("/admin/dashboard").then(res => {
      this.data = res.data;
    });
  },

  methods: {
    handleSearch() {
      clearTimeout(this.timer);

      // debounce so api not hit every key
      this.timer = setTimeout(() => {
        this.search();
      }, 400);
    },

    search() {
      if (!this.query.trim()) {
        this.results = { students: [], companies: [] };
        return;
      }

      this.loading = true;

      api
        .get(`/admin/search?q=${this.query}`)
        .then(res => {
          this.results = res.data;
        })
        .catch(() => {
          this.results = { students: [], companies: [] };
        })
        .finally(() => {
          this.loading = false;
        });
    },

    logout() {
      localStorage.removeItem("token");
      this.$router.push("/login");
    }
  }
};
</script>

<style scoped>

/* full page */
.page {
  min-height: 100vh;
  background: linear-gradient(135deg,#eef2ff,#f8fafc);
  padding: 20px;
}

/* nav bar */
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.nav-btns {
  display: flex;
  gap: 10px;
}

/* main container */
.box {
  background: white;
  padding: 20px;
  border-radius: 16px;
  max-width: 900px;
  margin: auto;
}

/* buttons */
button {
  padding: 8px 14px;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}

.logout {
  background: red;
}

/* search */
.search-box {
  width: 100%;
  padding: 12px;
  margin-bottom: 15px;
  border-radius: 10px;
  border: 1px solid #ddd;
}

/* grid layout */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 12px;
}

/* cards */
.card {
  background: #f1f5f9;
  padding: 12px;
  border-radius: 10px;
  transition: 0.2s;
}

.card:hover {
  transform: translateY(-3px);
}

/* bigger stat cards */
.big {
  text-align: center;
  font-weight: bold;
  font-size: 16px;
}

/* headings */
.results h3 {
  margin-top: 15px;
}

/* empty state */
.empty {
  color: #777;
  font-size: 14px;
  margin-bottom: 10px;
}

/* center text */
.center {
  text-align: center;
  padding: 20px;
}

</style>