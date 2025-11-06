<template>
  <div class="calendar">
    <div class="calendar-header">
      <button @click="prevMonth" class="nav-button">&lt;</button>
      <h2 class="month">{{ monthYear }}</h2>
      <button @click="nextMonth" class="nav-button">&gt;</button>
    </div>

    <div class="weekdays">
      <div v-for="day in weekdays" :key="day" class="weekday">
        {{ day }}
      </div>
    </div>

    <div class="days">
      <div
        v-for="(day, index) in calendarDays"
        :key="index"
        :class="[
          'day',
          {
            today: day.isToday,
            selected: day.isSelected,
            'other-month': !day.isCurrentMonth,
          },
        ]"
        @click="selectDate(day)"
      >
        {{ day.day }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Calendar",

  props: {
    initialDate: String,
    language: {
      type: String,
      default: "ru",
    },
  },

  data() {
    return {
      currentDate: null,
      selectedDate: null,
    };
  },

  computed: {
    monthYear() {
      if (!this.currentDate) return "";
      const months =
        this.language === "en"
          ? [
              "January",
              "February",
              "March",
              "April",
              "May",
              "June",
              "July",
              "August",
              "September",
              "October",
              "November",
              "December",
            ]
          : [
              "Январь",
              "Февраль",
              "Март",
              "Апрель",
              "Май",
              "Июнь",
              "Июль",
              "Август",
              "Сентябрь",
              "Октябрь",
              "Ноябрь",
              "Декабрь",
            ];

      return `${
        months[this.currentDate.getMonth()]
      } ${this.currentDate.getFullYear()}`;
    },

    weekdays() {
      return this.language === "en"
        ? ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]
        : ["Пн", "Вт", "Ср", "Чт", "Пт", "Сб", "Вс"];
    },

    calendarDays() {
      if (!this.currentDate) return [];

      const year = this.currentDate.getFullYear();
      const month = this.currentDate.getMonth();

      const firstDay = new Date(year, month, 1);
      const lastDay = new Date(year, month + 1, 0);

      const firstDayOfWeek = (firstDay.getDay() + 6) % 7;

      const days = [];

      const daysInPrevMonth = new Date(year, month, 0).getDate();
      for (let i = firstDayOfWeek - 1; i >= 0; i--) {
        const dayNumber = daysInPrevMonth - i;
        const date = new Date(year, month - 1, dayNumber);
        days.push({
          date: date,
          day: dayNumber,
          isToday: this.isToday(date),
          isSelected: this.isSelected(date),
          isCurrentMonth: false,
        });
      }

      for (let i = 1; i <= lastDay.getDate(); i++) {
        const date = new Date(year, month, i);
        days.push({
          date: date,
          day: i,
          isToday: this.isToday(date),
          isSelected: this.isSelected(date),
          isCurrentMonth: true,
        });
      }

      const totalCells = 42;
      const daysNeeded = totalCells - days.length;
      for (let i = 1; i <= daysNeeded; i++) {
        const date = new Date(year, month + 1, i);
        days.push({
          date: date,
          day: i,
          isToday: this.isToday(date),
          isSelected: this.isSelected(date),
          isCurrentMonth: false,
        });
      }

      return days;
    },
  },

  watch: {
    initialDate: {
      immediate: true,
      handler(newDate) {
        this.setCurrentDate(newDate);
      },
    },
  },

  mounted() {
    if (!this.initialDate) {
      this.currentDate = new Date();
      this.selectedDate = new Date();
    }
  },

  methods: {
    setCurrentDate(dateString) {
      if (dateString) {
        const [year, month, day] = dateString.split("-");
        const date = new Date(year, month - 1, day);
        if (!isNaN(date)) {
          this.currentDate = date;
          this.selectedDate = date;
        }
      } else {
        const today = new Date();
        this.currentDate = new Date(today.getFullYear(), today.getMonth(), 1);
        this.selectedDate = today;
      }
    },

    isToday(date) {
      const today = new Date();
      return date.toDateString() === today.toDateString();
    },

    isSelected(date) {
      return (
        this.selectedDate &&
        date.toDateString() === this.selectedDate.toDateString()
      );
    },

    selectDate(day) {
      if (day.date) {
        this.selectedDate = day.date;
        if (!day.isCurrentMonth) {
          this.currentDate = new Date(
            day.date.getFullYear(),
            day.date.getMonth(),
            1
          );
        }

        this.$emit("date-selected", {
          date: this.selectedDate,
          dateString: this.formatDate(this.selectedDate),
        });
      }
    },

    formatDate(date) {
      const y = date.getFullYear();
      const m = (date.getMonth() + 1).toString().padStart(2, "0");
      const d = date.getDate().toString().padStart(2, "0");
      return `${y}-${m}-${d}`;
    },

    prevMonth() {
      this.currentDate = new Date(
        this.currentDate.getFullYear(),
        this.currentDate.getMonth() - 1,
        1
      );
    },

    nextMonth() {
      this.currentDate = new Date(
        this.currentDate.getFullYear(),
        this.currentDate.getMonth() + 1,
        1
      );
    },
  },
};
</script>

<style scoped>
.calendar {
  width: 300px;
  height: 350px;
  border: 1px solid #aaa7a7;
  border-radius: 8px;
  padding: 15px;
  background: white;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.nav-button {
  background: #aaa6a6;
  border: 1px solid #ddd;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
}

.nav-button:hover {
  background: #e9e9e9;
}

.month {
  margin: 0;
  font-size: 16px;
  color: #333;
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  margin-bottom: 10px;
}

.weekday {
  text-align: center;
  font-weight: bold;
  font-size: 12px;
  color: #666;
  padding: 5px;
}

.days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 6px;
}

.day {
  padding: 5px;
  text-align: center;
  cursor: pointer;
  color: #333;
  min-height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
}

.day:hover {
  background: #f0f0f0;
}

.day.today {
  border: 1px solid rgb(71, 71, 221);
  font-weight: bold;
}

.day.selected {
  border: 1px solid #01274f;
}

.day.other-month {
  color: #ccc;
  background: #f9f9f9;
}

.day.other-month:hover {
  background: #f0f0f0;
  color: #888;
}
</style>
