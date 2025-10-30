<template>
  <div id="app">
    <UserLogin v-if="!isLoggedIn" @loginSuccess="isLoggedIn = true" />
    <UserDashboard v-else @logout="isLoggedIn = false" />
  </div>
</template>

<script>
import UserLogin from './components/UserLogin.vue'; //SOAL: Definisikan variabel import
import UserDashboard from './components/UserDashboard.vue'; //SOAL: Definisikan variabel import

export default {
  name: 'App',
  components: {
    UserLogin, // SOAL: panggil components yang akan digunakan
    UserDashboard
  },
  data() {
    return {
      isLoggedIn: false
    };
  }
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>
