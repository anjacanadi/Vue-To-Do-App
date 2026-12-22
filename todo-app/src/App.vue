<template>
  <div class="app">
    <h1 class="app__title">To Do App</h1>

    <div class="add-task">
      <input
        v-model="newTaskTitle"
        @keyup.enter="addTask"
        type="text"
        placeholder="Enter a new task..."
        class="add-task__input"
      />

      <select v-model="newTaskPriority" class="add-task__select">
        <option value="High">High</option>
        <option value="Medium">Medium</option>
        <option value="Low">Low</option>
      </select>

      <button @click="addTask" class="add-task__button">Add task</button>
    </div>

    <p v-show="showError" class="error">Please enter a task.</p>

    <div class="filters">
      <button
        v-for="filter in filters"
        :key="filter"
        :class="['filter', { 'filter--active': currentFilter === filter }]"
        @click="currentFilter = filter"
      >
        {{ filter }}
      </button>
    </div>

    <p v-if="filteredTasks.length === 0" class="empty">No tasks available.</p>

    <ul v-else class="task-list">
      <TaskItem
        v-for="task in filteredTasks"
        :key="task.id"
        :task="task"
        @complete="completeTask"
        @delete="deleteTask"
      />
    </ul>

    <p class="summary">
      {{ completedCount }} of {{ tasks.length }} tasks completed
    </p>
  </div>
</template>

<script>
import TaskItem from "./components/TaskItem.vue";

export default {
  name: "App",
  components: {
    TaskItem
  },
  data() {
    return {
      tasks: [
        { id: 1, title: "Learn Vue basics", completed: true, priority: "High" },
        { id: 2, title: "Practice Vue directives", completed: false, priority: "Medium" },
        { id: 3, title: "Create To Do App", completed: false, priority: "Low" }
      ],
      newTaskTitle: "",
      newTaskPriority: "Medium",
      showError: false,
      filters: ["All", "Active", "Completed"],
      currentFilter: "All"
    };
  },
  computed: {
    filteredTasks() {
      if (this.currentFilter === "Active") {
        return this.tasks.filter(task => !task.completed);
      }
      if (this.currentFilter === "Completed") {
        return this.tasks.filter(task => task.completed);
      }
      return this.tasks;
    },
    completedCount() {
      return this.tasks.filter(task => task.completed).length;
    }
  },
  methods: {
    addTask() {
      const title = this.newTaskTitle.trim();

      if (title === "") {
        this.showError = true;
        return;
      }

      this.tasks.push({
        id: Date.now(),
        title: title,
        completed: false,
        priority: this.newTaskPriority
      });

      this.newTaskTitle = "";
      this.newTaskPriority = "Medium";
      this.showError = false;
    },
    completeTask(id) {
      const task = this.tasks.find(task => task.id === id);
      if (task) {
        task.completed = !task.completed;
      }
    },
    deleteTask(id) {
      this.tasks = this.tasks.filter(task => task.id !== id);
    }
  }
};
</script>

<style>
body {
  margin: 0;
  background: #f4f4f4;
  font-family: Arial, sans-serif;
  color: #111;
}

.app {
  max-width: 600px;
  margin: 50px auto;
  padding: 30px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
}

.app__title {
  text-align: center;
  margin: 0 0 24px;
}

.add-task {
  display: flex;
  gap: 10px;
}

.add-task__input {
  flex: 1;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 15px;
}

.add-task__input:focus {
  outline: none;
  border-color: #111;
}

.add-task__select {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 15px;
  background: #fff;
}

.add-task__button {
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  background: #111;
  color: #fff;
  font-size: 15px;
  cursor: pointer;
}

.add-task__button:hover {
  background: #333;
}

.error {
  color: #c0392b;
  font-size: 14px;
  margin: 8px 0 0;
}

.filters {
  display: flex;
  gap: 8px;
  margin: 24px 0 16px;
}

.filter {
  padding: 6px 16px;
  border: 1px solid #ddd;
  border-radius: 20px;
  background: #fff;
  color: #555;
  cursor: pointer;
  font-size: 14px;
}

.filter--active {
  background: #111;
  border-color: #111;
  color: #fff;
}

.task-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.empty {
  text-align: center;
  color: #777;
  padding: 30px 0;
}

.summary {
  text-align: right;
  color: #777;
  font-size: 14px;
  margin: 20px 0 0;
}

@media (max-width: 500px) {
  .add-task {
    flex-direction: column;
  }
}
</style>