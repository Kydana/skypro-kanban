<template>
   <div class="wrapper">
    <div class="container-signup">
      <div class="modal">
        <div class="modal__block">
          <div class="modal__ttl">
            <h2>Регистрация</h2>
          </div>

          <form class="modal__form-login" @submit.prevent="handleSubmit">
            <input
              class="modal__input"
              type="text"
              v-model="name"
              placeholder="Имя"
              @input="errorMessage = ''"
              required
            >
            <input
              class="modal__input"
              type="text"
              v-model="email"
              placeholder="Эл. почта"
              @input="errorMessage = ''"
              required
            >
            <input
              class="modal__input"
              type="password"
              v-model="password"
              placeholder="Пароль"
              @input="errorMessage = ''"
              required
            >

            <p v-if="errorMessage" class="modal__error" style="color: #f84d4d; font-size: 12px; margin-top: 8px; text-align: center;">
              {{ errorMessage }}
            </p>

            <button class="modal__btn-enter _hover01" type="submit" :disabled="isLoading">
              {{ isLoading ? 'Загрузка...' : 'Зарегистрироваться' }}
            </button>

            <div class="modal__form-group">
              <p>
                Уже есть аккаунт?
                <span class="modal__link" @click="goToSignIn">Войдите здесь</span>
              </p>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { signUp } from '@/services/auth';

const router = useRouter();

const name = ref('');
const email = ref('');
const password = ref('');
const errorMessage = ref('');
const isLoading = ref(false);

// Открываем окошко входа
const goToSignIn = () => {
  router.push('/sign-in');
};

const handleSubmit = async () => {
  errorMessage.value = '';
  const trimmedName = name.value.trim();
  const trimmedLogin = email.value.trim();
  const trimmedPassword = password.value.trim();

  if (!trimmedName || !trimmedLogin || !trimmedPassword) {
    errorMessage.value = 'Заполните все обязательные поля';
    return;
  }

  isLoading.value = true;

  try {
    const userData = await signUp({
      name: trimmedName,
      login: trimmedLogin,
      password: trimmedPassword,
    });

    localStorage.setItem('user', JSON.stringify(userData));
    localStorage.setItem('token', userData.token);

    router.push('/');
  } catch (error) {
    errorMessage.value = error.message || 'Ошибка при регистрации';
  } finally {
    isLoading.value = false;
  }
};
</script>

<style scoped>
.container-signin {
  display: block;
  width: 100vw;
  min-height: 100vh;
  margin: 0 auto;
}

._hover01:hover {
  background-color: #33399b;
}

.modal {
  width: 100%;
  height: 100%;
  min-width: 320px;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.modal__block {
  display: block;
  margin: 0 auto;
  background-color: #FFFFFF;
  max-width: 368px;
  width: 100%;
  padding: 50px 60px;
  border-radius: 10px;
  border: 0.7px solid #D4DBE5;
  box-shadow: 0px 4px 67px -12px rgba(0, 0, 0, 0.13);
}
.modal__ttl h2 {
  text-align: center;
  font-size: 20px;
  font-weight: 700;
  line-height: 30px;
  letter-spacing: -0.6px;
  margin-bottom: 20px;
}
.modal__form-login {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.modal__form-login input:first-child {
  margin-bottom: 7px;
}
.modal__input {
  width: 100%;
  min-width: 100%;
  border-radius: 8px;
  border: 0.7px solid rgba(148, 166, 190, 0.4);
  outline: none;
  padding: 10px 8px;
  margin: 7px;
}
.modal__input::placeholder {
  font-family: "Roboto", sans-serif;
  font-weight: 400;
  font-size: 14px;
  line-height: 21px;
  letter-spacing: -0.28px;
  color: #94A6BE;
}
.modal__btn-enter {
  width: 100%;
  height: 30px;
  background-color: #565EEF;
  border-radius: 4px;
  margin-top: 20px;
  margin-bottom: 20px;
  border: none;
  outline: none;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  line-height: 21px;
  font-weight: 500;
  letter-spacing: -0.14px;
  color: #FFFFFF;
}
.modal__btn-enter a {
  width: 100%;
  height: 100%;
  color: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal__form-group {
  text-align: center;
}
.modal__form-group p,
.modal__form-group a {
  color: rgba(148, 166, 190, 0.4);
  font-size: 14px;
  font-weight: 400;
  line-height: 150%;
  letter-spacing: -0.14px;
}
.modal__form-group a {
  text-decoration: underline;
}

.modal__link {
  cursor: pointer;
  outline: none;
}

@media screen and (max-width: 375px) {
  .modal {
    background-color: #FFFFFF;
  }
  .modal__block {
    max-width: 368px;
    width: 100%;
    padding: 0 16px;
    border-radius: none;
    border: none;
    box-shadow: none;
  }
  .modal__btn-enter {
    height: 40px;
  }
}
</style>
