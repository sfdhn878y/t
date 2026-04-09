<template>
  <div class="page">
    <div class="box">
      <h2>Login</h2>

      <form @submit.prevent="loginUser">
        <label>Email</label>
        <input type="email" v-model="email" required />

        <label>Password</label>
        <input type="password" v-model="password" required />

        <button>Login</button>
      </form>

      <p class="link">
        New user?
        <router-link to="/register">Register</router-link>
      </p>
    </div>
  </div>
</template>

<script>
import api from "../services/api";

export default {
  data() {
    return {

      email: "",      // user email input
      password: ""    // user password input

    };
  },

  methods: {
    loginUser() {
      // basic check
      if (!this.email || !this.password) {
        alert("Please enter email and password");
        return;
      }
      // send login request to backend
      api.post("/login", {
        email: this.email,
        password: this.password
      })
      .then(response => {
        console.log("login success", response.data);

        //SAVE TOKEN
        localStorage.setItem("token", response.data.token);
        localStorage.setItem("role", response.data.role);

        if (response.data.role === "company") {
          this.$router.push("/company_dashboard");
        } else if (response.data.role === "student") {
          this.$router.push("/student-dashboard");
        } else if (response.data.role === "admin") {
          this.$router.push("/admin");
        }
      })
      .catch(error => {
        console.log("login error", error);

        // backend sent an error message
        if (error.response && error.response.data) {
          alert(error.response.data.msg);
        } 
        else {
          // server not running / network issue
          alert("Server not reachable. Is Flask running?");
        }
      });
    }
  }
};
</script>
<style scoped>
/* Full screen background */
.page {
  min-height: 100vh;
  width: 100%;
  background: linear-gradient(135deg, #e0e7ff, #f8fafc);
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Login card */
.box {
  width: 380px;
  background: #ffffff;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0 20px 40px rgba(30, 64, 175, 0.2);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
    Roboto, Helvetica, Arial, sans-serif;
}

/* Title */
h2 {
  text-align: center;
  margin-bottom: 26px;
  color: #1e3a8a;
  font-weight: 600;
}

/* Labels */
label {
  color: #1e40af;
  display: block;
  margin-top: 14px;
  font-size: 14px;
  font-weight: 500;
}

/* Inputs */
input {
  width: 100%;
  padding: 11px 12px;
  margin-top: 6px;
  border-radius: 10px;
  border: 1px solid #c7d2fe;
  font-size: 14px;
  transition: all 0.2s ease;
}

input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.25);
}

/* Button */
button {
  width: 100%;
  margin-top: 26px;
  padding: 12px;
  background: linear-gradient(135deg, #2563eb, #1e40af);
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(30, 64, 175, 0.35);
}

/* Link */
.link {
  margin-top: 20px;
  text-align: center;
  font-size: 14px;
  color: #475569;
}

.link a {
  color: #2563eb;
  font-weight: 500;
  text-decoration: none;
}

.link a:hover {
  text-decoration: underline;
}
</style>
