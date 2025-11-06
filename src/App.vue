<template>
  <div id="app">
    <Calendar
      :initial-date="initialDate"
      :language="currentLanguage"
      @date-selected="handleDateSelect"
    />

    <div class="right-panel">
      <label>
        Язык:
        <select v-model="currentLanguage">
          <option value="ru">Русский</option>
          <option value="en">English</option>
        </select>
      </label>
    </div>
  </div>
</template>

<script>
import Calendar from "./components/Calendar.vue";

export default {
  name: "App",
  components: {
    Calendar,
  },
  data() {
    return {
      currentLanguage: "ru",
      initialDate: "",
    };
  },
  methods: {
    handleDateSelect(dateInfo) {
      console.log("Выбранная дата:", dateInfo.dateString);
    },
  },
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body {
  width: 100%;
  height: 100%;
  margin: 0;
  padding: 0;
}

#app {
  margin: 0;
  padding: 10px;
  background: #fff;
  min-height: 100%;
  max-width: none;
  width: 100%;
}

.right-panel {
  padding: 15px;
  font-weight: 600;
  color: #2d3c4b;
  font-size: 14px;
  border: 1px solid #aaa7a7;
  border-radius: 8px;
  height: 50px;
}
</style>
