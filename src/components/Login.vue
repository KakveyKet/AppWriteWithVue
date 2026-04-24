<template>
  <div>
    <h1>Appwrite Login</h1>
    <input v-model="email" placeholder="Email" />
    <input type="password" v-model="password" placeholder="Password" />
    <button @click="login">Login</button>
  </div>
</template>

<script>
import { ref } from 'vue'
import { account } from '@/lib/appwrite' // Import Appwrite's account API

export default {
  name: 'LoginPage',
  setup() {
    const email = ref('')
    const password = ref('')

    // Login function using email and password
    const login = async () => {
      try {
        // Updated to use the correct Appwrite v11+ SDK method
        await account.createEmailPasswordSession(email.value, password.value)
        console.log('Login successful')
        // Redirect to another page or handle post-login logic
      } catch (error) {
        console.error('Login failed:', error) // This will provide a detailed error message
      }
    }

    return {
      email,
      password,
      login
    }
  }
}
</script>