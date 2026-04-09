<template>
  <div>
    <!-- Navbar -->
    <nav class="nav">
      <h2 class="logo" @click="$router.push('/')">JobPortal</h2>

      <div class="nav-links">
        <!-- if NOT logged in -->
        <template v-if="!isLoggedIn">
          <button @click="$router.push('/login')">Login</button>
          <button @click="$router.push('/register')">Register</button>
        </template>

        <!-- if logged in -->
        <template v-else>
          <button @click="goDashboard">Dashboard</button>
          <button @click="logout">Logout</button>
        </template>
      </div>
    </nav>

    <!-- Page content -->
    <router-view />
  </div>
</template>

<script>
export default {
  name: "App",

  data() {
    return {
      // simple check (no fancy stuff)
      token: localStorage.getItem("token")
    };
  },

  computed: {
    isLoggedIn() {
      return !!this.token;
    }
  },

  methods: {
    logout() {
      localStorage.removeItem("token");
      this.token = null;
      this.$router.push("/login");
    },

    goDashboard() {
      // basic routing logic (you can improve later)
      this.$router.push("/student_dashboard");
    }
  },

  mounted() {
    // update token if refreshed
    this.token = localStorage.getItem("token");
  }
};
</script>

<style scoped>
.nav {
  width: 100%;
  height: 60px;
  background: #3b6edc;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  box-sizing: border-box;
  color: white;
}

.logo {
  cursor: pointer;
}

.nav-links {
  display: flex;
  gap: 10px;
}

button {
  padding: 6px 12px;
  background: white;
  color: #3b6edc;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
</style>