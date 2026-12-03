<template>
  <div class="wrapper">
    <ExitModal
      v-if="showExitModal"
      @close="showExitModal = false"
    />

    <NewCardModal
      v-if="isNewCardOpen"
      @close="isNewCardOpen = false"
      @update-tasks="handleUpdateTasks"
    />

    <TaskModal
      v-if="isTaskModalOpen"
      :task="selectedTask"
      @close="isTaskModalOpen = false"
      @save="onSaveTask"
      @delete="onDeleteTask"
    />

    <BaseHeader
      @open-exit-modal="showExitModal = true"
      @open-new-card-modal="isNewCardOpen = true"
    />

    <TaskDesk>
      <TaskColumn
        v-for="column in columns"
        :key="column.status"
        :title="column.title"
      >

        <!-- <div v-if="getTasksByStatus(column.status).length === 0" class="empty-message">
          Задач нет
        </div> -->

        <div v-if="getTasksByStatus(column.status).length === 0" class="empty-message">
          ПРОВЕРКА: колонка живая
        </div>

        <template v-else>
          <Task
            v-for="task in getTasksByStatus(column.status)"
            :key="task.id"
            :task="task"
            :categoryName="task.topic"
            :categoryColor="getColorByTopic(task.topic)"
            :title="task.title"
            :date="task.date"
            @open="openTask(task)"
          />
        </template>
      </TaskColumn>
    </TaskDesk>
    <RouterView />
  </div>
</template>

<script>
import { onMounted, ref } from "vue";
import BaseHeader from '@/components/Header/BaseHeader.vue';
import ExitModal from '@/components/PopExit/ExitModal.vue';
import NewCardModal from '@/components/PopNewCard/NewCardModal.vue';
import TaskModal from '@/components/PopBrowse/TaskModal.vue';
import TaskDesk from '@/components/Main/TaskDesk.vue';
import TaskColumn from '@/components/Column/TaskColumn.vue';
import Task from '@/components/Card/Task.vue';
import { fetchTasks } from "@/services/api";

import '@/assets/css/main.css';

export default {
  name: 'HomeView',
  components: {
    BaseHeader,
    ExitModal,
    NewCardModal,
    TaskModal,
    TaskDesk,
    TaskColumn,
    Task,
  },
  setup() {
    const showExitModal = ref(false);
    const isNewCardOpen = ref(false);

    //  Модалка задачи
    const isTaskModalOpen = ref(false);
    const selectedTask = ref(null);

    const openTask = (task) => {
      selectedTask.value = task;
      isTaskModalOpen.value = true;
    };

    const allTasks = ref([]);
    const loading = ref(false);
    const error = ref('');

    const getWords = async () => {
      try {
        loading.value = true;
        const data = await fetchTasks({
          token: 'bgc0b8awbwas6g5g5k5o5s5w606g37w3cc3bo3b83k39s3co3c83c03ck',
        });
        if (data) {
          allTasks.value = Array.isArray(data) ? data : data.tasks || [];
        }
      } catch (err) {
        error.value = err.message
      } finally {
        loading.value = false;
      }
    };

    onMounted(getWords);

    // Сохранение: заменяем задачу в общем массиве по id —
    // новый статус сам переставит карточку в нужную колонку
    const onSaveTask = (updatedTask) => {
      const index = allTasks.value.findIndex((t) => t.id === updatedTask.id);
      if (index !== -1) {
        allTasks.value.splice(index, 1, updatedTask);
      }
      isTaskModalOpen.value = false;
    };

    // Удаление
    const onDeleteTask = (task) => {
      allTasks.value = allTasks.value.filter((t) => t.id !== task.id);
      isTaskModalOpen.value = false;
    };

    const handleUpdateTasks = (updatedTasks) => {
      allTasks.value = updatedTasks;
    };

    const columns = [
      { status: "Без статуса", title: "Без статуса" },
      { status: "Нужно сделать", title: "Нужно сделать" },
      { status: "В работе", title: "В работе" },
      { status: "Тестирование", title: "Тестирование" },
      { status: "Готово", title: "Готово" }
    ];

    const getTasksByStatus = (status) => {
      return allTasks.value.filter((task) => task.status === status);
    };

    const getColorByTopic = (topic) => {
      const colors = {
        "Web Design": "orange",
        Research: "green",
        Copywriting: "purple"
      };
      return colors[topic] || "orange";
    };

    return {
      showExitModal,
      isNewCardOpen,
      isTaskModalOpen,
      selectedTask,
      openTask,
      onSaveTask,
      onDeleteTask,
      handleUpdateTasks,
      loading,
      error,
      columns,
      getTasksByStatus,
      getColorByTopic,
    };
  },
}
</script>

<style scoped>
.empty-message {
  padding: 20px;
  text-align: center;
  color: #94A6BE;
  font-size: 14px;
  background: #ffffff;
  border: 1px dashed #94A6BE;
  border-radius: 8px;
  margin-bottom: 12px;
  min-height: 100px;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
