<template>
  <div class="pop-new-card" id="popNewCard" style="display: block;">
		<div class="pop-new-card__container">
			<div class="pop-new-card__block">
				<div class="pop-new-card__content">
					<h3 class="pop-new-card__ttl">Создание задачи</h3>
					<a
            href="#"
            class="pop-new-card__close"
            @click.prevent="$emit('close')"
          >&#10006;</a>
					<div class="pop-new-card__wrap">
						<form
              class="pop-new-card__form form-new"
              id="formNewCard"
              action="#"
              @submit.prevent="handleSubmit"
            >
							<div class="form-new__block">
								<label for="formTitle" class="subttl">Название задачи</label>
								<input
                  class="form-new__input"
                  type="text"
                  name="name"
                  id="formTitle"
                  placeholder="Введите название задачи..."
                  autofocus
                  v-model="title"
                >
							</div>
							<div class="form-new__block">
								<label for="textArea" class="subttl">Описание задачи</label>
								<textarea
                  class="form-new__area"
                  name="text"
                  id="textArea"
                  placeholder="Введите описание задачи..."
                  v-model="description"
                ></textarea>
							</div>
              <p v-if="error" class="form-new__error">{{ error }}</p>
						</form>
						<div class="pop-new-card__calendar calendar">
							<p class="calendar__ttl subttl">Даты</p>
							<div class="calendar__block">
								<div class="calendar__nav">
									<div class="calendar__month">Сентябрь 2023</div>
									<div class="nav__actions">
										<div class="nav__action" data-action="prev">
											<svg xmlns="http://www.w3.org/2000/svg" width="6" height="11" viewBox="0 0 6 11">
												<path d="M5.72945 1.95273C6.09018 1.62041 6.09018 1.0833 5.72945 0.750969C5.36622 0.416344 4.7754 0.416344 4.41218 0.750969L0.528487 4.32883C-0.176162 4.97799 -0.176162 6.02201 0.528487 6.67117L4.41217 10.249C4.7754 10.5837 5.36622 10.5837 5.72945 10.249C6.09018 9.9167 6.09018 9.37959 5.72945 9.04727L1.87897 5.5L5.72945 1.95273Z" />
											</svg>
										</div>
										<div class="nav__action" data-action="next">
											<svg xmlns="http://www.w3.org/2000/svg" width="6" height="11" viewBox="0 0 6 11">
												<path d="M0.27055 9.04727C-0.0901833 9.37959 -0.0901832 9.9167 0.27055 10.249C0.633779 10.5837 1.2246 10.5837 1.58783 10.249L5.47151 6.67117C6.17616 6.02201 6.17616 4.97799 5.47151 4.32883L1.58782 0.75097C1.2246 0.416344 0.633778 0.416344 0.270549 0.75097C-0.0901831 1.0833 -0.090184 1.62041 0.270549 1.95273L4.12103 5.5L0.27055 9.04727Z" />
											</svg>
										</div>
									</div>
								</div>
								<div class="calendar__content">
									<div class="calendar__days-names">
										<div class="calendar__day-name">пн</div>
										<div class="calendar__day-name">вт</div>
										<div class="calendar__day-name">ср</div>
										<div class="calendar__day-name">чт</div>
										<div class="calendar__day-name">пт</div>
										<div class="calendar__day-name -weekend-">сб</div>
										<div class="calendar__day-name -weekend-">вс</div>
									</div>
									<div class="calendar__cells">
										<div class="calendar__cell _other-month">28</div>
										<div class="calendar__cell _other-month">29</div>
										<div class="calendar__cell _other-month">30</div>
										<div class="calendar__cell _cell-day">31</div>
										<div class="calendar__cell _cell-day">1</div>
										<div class="calendar__cell _cell-day _weekend">2</div>
										<div class="calendar__cell _cell-day _weekend">3</div>
										<div class="calendar__cell _cell-day">4</div>
										<div class="calendar__cell _cell-day">5</div>
										<div class="calendar__cell _cell-day ">6</div>
										<div class="calendar__cell _cell-day">7</div>
										<div class="calendar__cell _cell-day _current">8</div>
										<div class="calendar__cell _cell-day _weekend">9</div>
										<div class="calendar__cell _cell-day _weekend">10</div>
										<div class="calendar__cell _cell-day">11</div>
										<div class="calendar__cell _cell-day">12</div>
										<div class="calendar__cell _cell-day">13</div>
										<div class="calendar__cell _cell-day">14</div>
										<div class="calendar__cell _cell-day">15</div>
										<div class="calendar__cell _cell-day _weekend">16</div>
										<div class="calendar__cell _cell-day _weekend">17</div>
										<div class="calendar__cell _cell-day">18</div>
										<div class="calendar__cell _cell-day">19</div>
										<div class="calendar__cell _cell-day">20</div>
										<div class="calendar__cell _cell-day">21</div>
										<div class="calendar__cell _cell-day">22</div>
										<div class="calendar__cell _cell-day _weekend">23</div>
										<div class="calendar__cell _cell-day _weekend">24</div>
										<div class="calendar__cell _cell-day">25</div>
										<div class="calendar__cell _cell-day">26</div>
										<div class="calendar__cell _cell-day">27</div>
										<div class="calendar__cell _cell-day">28</div>
										<div class="calendar__cell _cell-day">29</div>
										<div class="calendar__cell _cell-day _weekend">30</div>
										<div class="calendar__cell _other-month _weekend">1</div>
									</div>
								</div>

								<input type="hidden" id="datepick_value" value="08.09.2023">
								<div class="calendar__period">
									<p class="calendar__p date-end">Выберите срок исполнения <span class="date-control"></span>.</p>
								</div>
							</div>
						</div>
					</div>
					<div class="pop-new-card__categories categories">
						<p class="categories__p subttl">Категория</p>
						<div class="categories__themes">
							<div
                v-for="cat in categories"
                :key="cat.name"
                class="categories__theme"
                :class="[cat.colorClass, { '_active-category': selectedTopic === cat.name }]"
                @click="selectedTopic = cat.name"
              >
								<p :class="cat.colorClass">{{ cat.name }}</p>
							</div>
						</div>
					</div>
					<button
            type="button"
            class="form-new__create _hover01"
            id="btnCreate"
            @click="handleSubmit"
            :disabled="isSubmitting"
          >Создать задачу</button>
				</div>
			</div>
		</div>
	</div>
</template>

<script>
import { ref } from 'vue'
import { postTask } from '@/services/api';

export default {
  name: 'NewCardModal',
  emits: ['close', 'update-tasks'],
  setup(props, { emit }) {
    const title = ref('');
    const description = ref('');
    const selectedTopic = ref('Web Design');
    const error = ref('');
    const isSubmitting = ref(false);

    const categories = [
      { name: 'Web Design', colorClass: '_orange' },
      { name: 'Research', colorClass: '_green' },
      { name: 'Copywriting', colorClass: '_purple' },
    ];

    const handleSubmit = async () => {
      if (!title.value.trim()) {
        error.value = 'Введите название задачи';
        return;
      }

      error.value = '';
      isSubmitting.value = true;

      try {
        // Берем токен из localStorage или используем ваш тестовый токен
        const user = JSON.parse(localStorage.getItem('user') || '{}');
        const token = user.token || 'bgc0b8awbwas6g5g5k5o5s5w606g37w3cc3bo3b83k39s3co3c83c03ck';

        const updatedTasks = await postTask({
          token,
          task: {
            title: title.value.trim(),
            description: description.value.trim() || ' ', // API может требовать непустую строку
            topic: selectedTopic.value,
            status: 'Без статуса',
            date: new Date().toISOString(),
          },
        });

        // Передаем обновленный с сервера массив задач в HomeView и закрываем модалку
        emit('update-tasks', updatedTasks);
        emit('close');
      } catch (err) {
        error.value = err.message || 'Не удалось создать задачу';
      } finally {
        isSubmitting.value = false;
      }
    };

    return {
      title,
      description,
      selectedTopic,
      categories,
      error,
      isSubmitting,
      handleSubmit,
    };
  },
};

</script>

<style scoped>

</style>
