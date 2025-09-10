<template>
  <div class="container">
    <h2 class="text-center mt-5">My Vue Todo App</h2>

    <!-- Input -->
    <div class="d-flex mb-3">
      <input 
        v-model="newTask" 
        type="text" 
        placeholder="Enter task" 
        class="form-control me-2"
        @keyup.enter="addTask"
      >
      <button class="btn btn-warning" @click="addTask">SUBMIT</button>
    </div>

    <!-- Table -->
    <table class="table table-bordered">
      <thead>
        <tr>
          <th scope="col">Task</th>
          <th scope="col">Status</th>
          <th scope="col" class="text-center">Edit</th>
          <th scope="col" class="text-center">Remove</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(task, index) in tasks" :key="index">
          <td>
            <input 
              v-if="task.editing" 
              v-model="task.name" 
              class="form-control" 
            >
            <span v-else>{{ task.name }}</span>
          </td>
          <td>
            <select v-model="task.status" class="form-select">
              <option>To-do</option>
              <option>In Progress</option>
              <option>Done</option>
            </select>
          </td>
          <td class="text-center">
            <button class="btn btn-sm btn-primary" @click="editTask(task)">
              {{ task.editing ? 'Save' : 'Edit' }}
            </button>
          </td>
          <td class="text-center">
            <button class="btn btn-sm btn-danger" @click="removeTask(index)">Remove</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: 'TodoApp',
  data() {
    return {
      newTask: '',
      tasks: [
        { name: 'Shopping', status: 'To-do', editing: false }
      ]
    }
  },
  methods: {
    addTask() {
      if (this.newTask.trim() === '') return;
      this.tasks.push({ name: this.newTask.trim(), status: 'To-do', editing: false });
      this.newTask = '';
    },
    editTask(task) {
      task.editing = !task.editing;
    },
    removeTask(index) {
      this.tasks.splice(index, 1);
    }
  }
}
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: auto;
}
</style>
