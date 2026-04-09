<template>
  <div class="page">
    <div class="box">
      <h2>Register</h2>

      <form @submit.prevent="registerUser">
        <label>Name</label>
        <input v-model="name" required />

        <label>Email</label>
        <input type="email" v-model="email" required />

        <label>Password</label>
        <input type="password" v-model="password" required />

        <label>Role</label>
        <select v-model="role" required>
          <option value="">Select</option>
          <option value="student">Student</option>
          <option value="company">Company</option>
        </select>

        <button>Register</button>
      </form>

      <p class="link">
        Already have an account?
        <router-link to="/login">Login</router-link>
      </p>
    </div>
  </div>
</template>


<script>
import api from "../services/api";

export default {
  data() {
    return {
      name: "",
      email: "",
      password: "",
      role: ""
    };
  },
  methods: {
    registerUser() {
      api.post("/register", {
        name: this.name,
        email: this.email,
        password: this.password,
        role: this.role
      })
      .then(() => {
        alert("Registration successful. Please login.");
        this.$router.push("/login");
      })
      .catch(err => {
        alert(err.response.data.msg);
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

/* Card */
.box {
  width: 400px;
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
  display: block;
  margin-top: 14px;
  font-size: 14px;
  font-weight: 500;
  color: #1e40af;
}

/* Inputs & Select */
input,
select {
  width: 100%;
  padding: 11px 12px;
  margin-top: 6px;
  border-radius: 10px;
  border: 1px solid #c7d2fe;
  font-size: 14px;
  background: white;
  transition: all 0.2s ease;
}

input:focus,
select:focus {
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
  transition: transform 0.15s ease, box-shadow 0.15s ease;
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

