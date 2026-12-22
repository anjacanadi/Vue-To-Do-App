<template>
  <li
    :class="[
      'task',
      { 'task--completed': task.completed, 'task--high': task.priority === 'High' }
    ]"
  >
    <div class="task__info">
      <span class="task__title">{{ task.title }}</span>

      <div class="task__meta">
        <span :class="['badge', 'badge--' + task.priority.toLowerCase()]">
          {{ task.priority }}
        </span>

        <span v-if="task.completed" class="task__status task__status--done">
          Completed
        </span>
        <span v-else class="task__status">Not completed</span>
      </div>
    </div>

    <div class="task__actions">
      <button class="task__button" @click="$emit('complete', task.id)">
        {{ task.completed ? "Undo" : "Complete" }}
      </button>
      <button class="task__button task__button--delete" @click="$emit('delete', task.id)">
        Delete
      </button>
    </div>
  </li>
</template>

<script>
export default {
  name: "TaskItem",
  props: {
    task: {
      type: Object,
      required: true
    }
  },
  emits: ["complete", "delete"]
};
</script>

<style scoped>
.task {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  margin-bottom: 10px;
  border: 1px solid #eee;
  border-left: 4px solid #ccc;
  border-radius: 8px;
  background: #fff;
}

.task--high {
  border-left-color: #e74c3c;
  background: #fff7f6;
}

.task--completed {
  opacity: 0.6;
}

.task--completed .task__title {
  text-decoration: line-through;
}

.task__title {
  font-size: 16px;
  font-weight: bold;
}

.task__meta {
  display: flex;
  gap: 8px;
  align-items: center;
  margin-top: 6px;
}

.badge {
  padding: 2px 10px;
  border-radius: 10px;
  font-size: 12px;
  color: #fff;
}

.badge--high {
  background: #e74c3c;
}

.badge--medium {
  background: #f39c12;
}

.badge--low {
  background: #27ae60;
}

.task__status {
  font-size: 13px;
  color: #777;
}

.task__status--done {
  color: #27ae60;
}

.task__actions {
  display: flex;
  gap: 8px;
}

.task__button {
  padding: 8px 14px;
  border: 1px solid #111;
  border-radius: 6px;
  background: #fff;
  cursor: pointer;
  font-size: 14px;
}

.task__button:hover {
  background: #111;
  color: #fff;
}

.task__button--delete {
  border-color: #c0392b;
  color: #c0392b;
}

.task__button--delete:hover {
  background: #c0392b;
  color: #fff;
}
</style>