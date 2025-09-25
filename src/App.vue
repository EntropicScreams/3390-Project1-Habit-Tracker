<script setup>
// function toggleDarkMode() {
//     document.documentElement.classList.toggle('my-app-dark');
// }
import { ref } from "vue";

const habit = ref("");
const rows = ref([]);

function addHabit() {
  const text = habit.value;
  if (!text) return;

  rows.value.unshift({
    habit: text,
    date: new Date().toDateString(),
    time: new Date().toLocaleTimeString(),
  });
  habit.value = "";
}
</script>

<template>
  <!-- <Button label="Toggle Dark Mode" @click="toggleDarkMode()" /> -->
  <div id="divContainer">
    <div id="divDataContainer" class="textStyle">
      <DataTable :value="rows" stripedRows tableStyle="min-width">
        <Column field="habit" header="Habit"></Column>
        <Column field="date" header="Date"></Column>
        <Column field="time" header="Time"></Column>
      </DataTable>
    </div>

    <div id="divUserAction" class="textStyle">
      <div id="divLabels">
        <label for="habit"> Habit </label>
        <label for="addHabit"> Add Habit </label>
      </div>
      <div id="divActions">
        <InputText
          id="habitInput"
          class="actionItems"
          v-model="habit"
          @keyup.enter="addHabit"
          size="large"
          placeholder="Enter a habit . . . "
        />
        <Button
          label="Add"
          severity="info"
          class="actionItems"
          size="small"
          @click="addHabit"
        ></Button>
      </div>
    </div>
  </div>
</template>
