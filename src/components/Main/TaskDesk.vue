<template>
  <main class="main">
		<div class="container">
      <div class="main__block">
        <div v-if="isLoading" class="loader-container">
          <div class="loader-text" aria-label="Загрузка"></div>
          <p>Данные загружаются</p>
        </div>

        <div v-else-if="!hasTasks" class="empty-state">
          <p>Задач нет</p>
        </div>

        <div v-else class="main__content">
          <TaskColumn title="Без статуса">
            <TaskCard v-for="task in noStatusTasks" :key="task.id" :task="task" />
          </TaskColumn>

          <TaskColumn title="Нужно сделать">
            <TaskCard v-for="task in todoTasks" :key="task.id" :task="task" />
          </TaskColumn>

          <TaskColumn title="В работе">
            <TaskCard v-for="task in inProgressTasks" :key="task.id" :task="task" />
          </TaskColumn>

          <TaskColumn title="Тестирование">
            <TaskCard v-for="task in testingTasks" :key="task.id" :task="task" />
          </TaskColumn>

          <TaskColumn title="Готово">
            <TaskCard v-for="task in doneTasks" :key="task.id" :task="task" />
          </TaskColumn>
        </div>
      </div>
    </div>
	</main>
</template>

<script>
import { ref, onMounted, computed } from "vue"
import { fetchTasks } from "@/services/api"
import TaskColumn from "@/components/Column/TaskColumn.vue"
import TaskCard from "@/components/Card/Task.vue"

export default {
  name: 'TaskDesk',
  components: {
    TaskColumn,
    TaskCard,
  },
  setup() {
    const isLoading = ref(true)
    const tasksData = ref([])

    const getThemeColor = (topic) => {
      const themeMap = {
        'Web Design': 'orange',
        Research: 'green',
        Copywriting: 'purple',
      }
      return themeMap[topic] || 'orange'
    }

    const statusMap = {
      'Без статуса': 'no-status',
      'Нужно сделать': 'todo',
      'В работе': 'in-progress',
      'Тестирование': 'testing',
      'Готово': 'done',
    }

    const adaptTasks = (taskList) => {
      return taskList.map((task) => ({
        id: task._id,
        title: task.title,
        category: task.topic,
        theme: getThemeColor(task.topic),
        date: task.date,
      }))
    }

    const hasTasks = computed(() => tasksData.value.length > 0)

    const noStatusTasks = computed(() =>
      adaptTasks(
        tasksData.value.filter((task) => statusMap[task.status] === 'no-status'),
      ),
    )
    const todoTasks = computed(() =>
      adaptTasks(
        tasksData.value.filter((task) => statusMap[task.status] === 'todo'),
      ),
    )
    const inProgressTasks = computed(() =>
      adaptTasks(
        tasksData.value.filter(
          (task) => statusMap[task.status] === 'in-progress',
        ),
      ),
    )
    const testingTasks = computed(() =>
      adaptTasks(
        tasksData.value.filter((task) => statusMap[task.status] === 'testing'),
      ),
    )
    const doneTasks = computed(() =>
      adaptTasks(
        tasksData.value.filter((task) => statusMap[task.status] === 'done'),
      ),
    )

    const loadTasks = async () => {
      isLoading.value = true
      try {
        const token = localStorage.getItem('token')
        if (!token) {
          window.location.href = '/login'
          return
        }
        tasksData.value = await fetchTasks({ token })
      } catch (error) {
        if (error.cause?.response?.status === 401) {
          localStorage.removeItem('token')
          localStorage.removeItem('user')
          window.location.href = '/login'
        } else {
          console.error(error.message)
        }
      } finally {
        isLoading.value = false
      }
    }

    // const loadTasks = async () => {
    //   isLoading.value = true
    //   try {
    //     tasksData.value = await fetchTasks()
    //   } catch (error) {
    //     // При ошибке авторизации возвращаем на логин
    //     if (error.status === 401) {
    //       localStorage.removeItem('token')
    //       localStorage.removeItem('user')
    //       window.location.href = '/login'
    //     }
    //   } finally {
    //     isLoading.value = false
    //        }
    // }

    onMounted(loadTasks)

    return {
      isLoading,
      hasTasks,
      noStatusTasks,
      todoTasks,
      inProgressTasks,
      testingTasks,
      doneTasks,
    }
  },
}

</script>

<style scoped>
.loader-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 50vh;
  width: 100%;
}

.loader-text {
  font-size: 24px;
  font-weight: 600;
  color: #94A6BE;
  letter-spacing: 0.5px;
}
.main {
  width: 100%;
  background-color: #EAEEF6;
}
.main__block {
  width: 100%;
  margin: 0 auto;
  padding: 25px 0 49px;
}
.main__content {
  width: 100%;
  display: flex;
}

@keyframes loader-spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@keyframes loader-text-pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.45;
  }
}

.empty-state {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 300px;
  font-size: 18px;
  font-weight: 500;
  color: var(--color-text-secondary);
}

@media screen and (max-width: 1200px) {
  .main__block {
    width: 100%;
    margin: 0 auto;
    padding: 40px 0 64px;
  }

  .main__content {
    display: block;
  }
}
</style>
