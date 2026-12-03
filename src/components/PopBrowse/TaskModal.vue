<template>
  <div class="pop-browse" id="popBrowse" style="display: block;">
    <div class="pop-browse__container">
      <div class="pop-browse__block">
        <div class="pop-browse__content">
          <div class="pop-browse__top-block">
            <h3 class="pop-browse__ttl">{{ task?.title || 'Название задачи' }}</h3>
            <div class="categories__theme theme-top _orange _active-category">
              <p class="_orange">{{ task?.topic || 'Без категории' }}</p>
            </div>
          </div>

          <div class="pop-browse__status status">
            <p class="status__p subttl">Статус</p>
            <div class="status__themes">
              <div
                v-for="status in statuses"
                :key="status"
                class="status__theme"
                :class="{
                  _gray: selectedStatus === status,
                  _hide: !isEditing && selectedStatus !== status,
                }"
                @click="selectStatus(status)"
              >
                <p :class="{ _gray: selectedStatus === status }">{{ status }}</p>
              </div>
            </div>
          </div>

          <div class="pop-browse__wrap">
            <form class="pop-browse__form form-browse" id="formBrowseCard" @submit.prevent>
              <div class="form-browse__block">
                <label for="textArea01" class="subttl">Описание задачи</label>
                <textarea
                  class="form-browse__area"
                  name="text"
                  id="textArea01"
                  :readonly="!isEditing"
                  placeholder="Введите описание задачи..."
                  v-model="editedDescription"
                ></textarea>
              </div>
            </form>

            <div class="pop-new-card__calendar calendar">
              <p class="calendar__ttl subttl">Даты</p>
              <div class="calendar__block">
                <div class="calendar__nav">
                  <div class="calendar__month">{{ monthLabel }}</div>
                  <div class="nav__actions">
                    <div class="nav__action" @click="changeMonth(-1)">
                      <svg xmlns="http://www.w3.org/2000/svg" width="6" height="11" viewBox="0 0 6 11">
                        <path
                          d="M5.72945 1.95273C6.09018 1.62041 6.09018 1.0833 5.72945 0.750969C5.36622 0.416344 4.7754 0.416344 4.41218 0.750969L0.528487 4.32883C-0.176162 4.97799 -0.176162 6.02201 0.528487 6.67117L4.41217 10.249C4.7754 10.5837 5.36622 10.5837 5.72945 10.249C6.09018 9.9167 6.09018 9.37959 5.72945 9.04727L1.87897 5.5L5.72945 1.95273Z"
                        />
                      </svg>
                    </div>
                    <div class="nav__action" @click="changeMonth(1)">
                      <svg xmlns="http://www.w3.org/2000/svg" width="6" height="11" viewBox="0 0 6 11">
                        <path
                          d="M0.27055 9.04727C-0.0901833 9.37959 -0.0901832 9.9167 0.27055 10.249C0.633779 10.5837 1.2246 10.5837 1.58783 10.249L5.47151 6.67117C6.17616 6.02201 6.17616 4.97799 5.47151 4.32883L1.58782 0.75097C1.2246 0.416344 0.633778 0.416344 0.270549 0.75097C-0.0901831 1.0833 -0.090184 1.62041 0.270549 1.95273L4.12103 5.5L0.27055 9.04727Z"
                        />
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
                    <div
                      v-for="cell in calendarCells"
                      :key="cell.key"
                      class="calendar__cell"
                      :class="cell.cls"
                      @click="selectDay(cell)"
                    >
                      {{ cell.day }}
                    </div>
                  </div>
                </div>
                <div class="calendar__period">
                  <p class="calendar__p date-end">
                    Срок исполнения: <span class="date-control">{{ formattedDate }}</span>
                  </p>
                </div>
              </div>
            </div>
          </div>

          <div class="pop-browse__btn-browse" :class="{ _hide: isEditing }">
            <div class="btn-group">
              <button type="button" class="btn-browse__edit _btn-bor _hover03" @click="startEdit">
                Редактировать задачу
              </button>
              <button type="button" class="btn-browse__delete _btn-bor _hover03" @click="handleDelete">
                Удалить задачу
              </button>
            </div>
            <button type="button" class="btn-browse__close _btn-bg _hover01" @click="handleClose">
              Закрыть
            </button>
          </div>

          <div class="pop-browse__btn-edit" :class="{ _hide: !isEditing }">
            <div class="btn-group">
              <button type="button" class="btn-edit__edit _btn-bg _hover01" @click="handleSave">
                Сохранить
              </button>
              <button type="button" class="btn-edit__edit _btn-bor _hover03" @click="handleCancel">
                Отменить
              </button>
              <button type="button" class="btn-edit__delete _btn-bor _hover03" id="btnDelete" @click="handleDelete">
                Удалить задачу
              </button>
            </div>
            <button type="button" class="btn-edit__close _btn-bg _hover01" @click="handleClose">
              Закрыть
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  task: { type: Object, default: null },
})

const emit = defineEmits(['close', 'save', 'delete'])

const statuses = ['Без статуса', 'Нужно сделать', 'В работе', 'Тестирование', 'Готово']
const monthNames = [
  'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
  'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь',
]

const isEditing = ref(false)
const selectedStatus = ref(statuses[0])
const editedDescription = ref('')
const editedDate = ref(null)

const currentMonth = ref(new Date().getMonth())
const currentYear = ref(new Date().getFullYear())

// Парсинг даты: поддерживаем «дд.мм.гггг» и ISO
const parseRuDate = (str) => {
  if (!str) return null
  if (typeof str === 'string' && str.includes('.')) {
    const [d, m, y] = str.split('.')
    return new Date(+y, +m - 1, +d)
  }
  return new Date(str)
}

const formatRuDate = (date) => {
  if (!date) return null
  const d = new Date(date)
  return `${String(d.getDate()).padStart(2, '0')}.${String(d.getMonth() + 1).padStart(2, '0')}.${d.getFullYear()}`
}

// При каждом открытии окна подтягиваем актуальные данные задачи
watch(
  () => props.task,
  (task) => {
    if (!task) return
    isEditing.value = false
    selectedStatus.value = task.status || statuses[0]
    editedDescription.value = task.description || ''
    const parsed = parseRuDate(task.date)
    if (parsed) {
      editedDate.value = new Date(parsed)
      currentMonth.value = parsed.getMonth()
      currentYear.value = parsed.getFullYear()
    } else {
      editedDate.value = null
    }
  },
  { immediate: true }
)

function startEdit() {
  isEditing.value = true
}

function selectStatus(status) {
  if (!isEditing.value) return
  selectedStatus.value = status
}

// Календарь
const monthLabel = computed(() => `${monthNames[currentMonth.value]} ${currentYear.value}`)

const calendarCells = computed(() => {
  const first = new Date(currentYear.value, currentMonth.value, 1)
  const shift = (first.getDay() + 6) % 7
  const start = new Date(first)
  start.setDate(start.getDate() - shift)

  const today = new Date()
  const cells = []
  for (let i = 0; i < 35; i++) {
    const d = new Date(start)
    d.setDate(start.getDate() + i)
    cells.push({
      key: `${d.getFullYear()}-${d.getMonth()}-${d.getDate()}`,
      day: d.getDate(),
      date: new Date(d),
      cls: [
        '_cell-day',
        { _other_month: d.getMonth() !== currentMonth.value },
        { _weekend: d.getDay() === 0 || d.getDay() === 6 },
        {
          _current:
            d.getFullYear() === today.getFullYear() &&
            d.getMonth() === today.getMonth() &&
            d.getDate() === today.getDate(),
        },
        {
          '_active-day':
            editedDate.value !== null &&
            d.getFullYear() === editedDate.value.getFullYear() &&
            d.getMonth() === editedDate.value.getMonth() &&
            d.getDate() === editedDate.value.getDate(),
        },
      ],
    })
  }
  return cells
})

function changeMonth(delta) {
  let m = currentMonth.value + delta
  let y = currentYear.value
  if (m < 0) { m = 11; y -= 1 }
  if (m > 11) { m = 0; y += 1 }
  currentMonth.value = m
  currentYear.value = y
}

function selectDay(cell) {
  if (!isEditing.value) return
  editedDate.value = new Date(cell.date)
}

const formattedDate = computed(() => {
  if (!editedDate.value) return '—'
  return formatRuDate(editedDate.value).slice(0, 6) + formatRuDate(editedDate.value).slice(8) // дд.мм.гг
})

// Действия кнопок
function handleSave() {
  emit('save', {
    ...props.task,
    status: selectedStatus.value,
    description: editedDescription.value,
    date: editedDate.value ? formatRuDate(editedDate.value) : null,
  })
  isEditing.value = false
}

function handleCancel() {
  selectedStatus.value = props.task?.status || statuses[0]
  editedDescription.value = props.task?.description || ''
  const parsed = parseRuDate(props.task?.date)
  editedDate.value = parsed ? new Date(parsed) : null
  isEditing.value = false
}

function handleClose() {
  if (isEditing.value) handleCancel()
  emit('close')
}

function handleDelete() {
  emit('delete', props.task)
}
</script>

<style scoped>
.form-browse__input {
  max-width: 370px;
  width: 100%;
  outline: none;
  padding: 14px;
  background: var(--color-bg-content);
  border: 0.7px solid var(--color-border-light);
  border-radius: 8px;
  font-size: 14px;
  line-height: 1;
  letter-spacing: -0.14px;
  margin-top: 14px;
  box-sizing: border-box;
}
</style>
