<script>
  import { writable } from "svelte/store";
  import { onMount } from "svelte";

  let tasks = writable([]);
  let newTask = "";

  // Cargar desde localStorage (solo en cliente)
  onMount(() => {
    const stored = localStorage.getItem("tasks");
    if (stored) {
      tasks.set(JSON.parse(stored));
    }

    // Guardar cada vez que cambia
    tasks.subscribe(value => {
      localStorage.setItem("tasks", JSON.stringify(value));
    });
  });

  function addTask() {
    if (newTask.trim() === "") return;
    tasks.update(t => [...t, { text: newTask, done: false }]);
    newTask = "";
  }

  function toggleTask(index) {
    tasks.update(t => {
      t[index].done = !t[index].done;
      return [...t];
    });
  }

  function removeTask(index) {
    tasks.update(t => t.filter((_, i) => i !== index));
  }
</script>

<div class="max-w-md mx-auto mt-10 p-6 bg-white rounded-2xl shadow-lg">
  <h1 class="text-2xl font-bold mb-4 text-center">📝 Cosas a hacer</h1>

  <div class="flex space-x-2 mb-4">
    <input
      type="text"
      placeholder="Escribe una tarea..."
      bind:value={newTask}
      class="flex-1 p-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
      on:keydown={(e) => e.key === "Enter" && addTask()}
    />
    <button
      class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition"
      on:click={addTask}
    >
      Agregar
    </button>
  </div>

  <ul class="space-y-2">
    {#each $tasks as task, i}
      <li
        class="flex justify-between items-center p-3 rounded-lg border hover:bg-gray-100 transition"
      >
        <span class={task.done ? "line-through text-gray-500" : ""}>
          {task.text}
        </span>
        <div class="space-x-2">
          <button
            class="px-2 py-1 text-sm rounded bg-green-500 text-white hover:bg-green-600"
            on:click={() => toggleTask(i)}
          >
            {task.done ? "Deshacer" : "Hecho"}
          </button>
          <button
            class="px-2 py-1 text-sm rounded bg-red-500 text-white hover:bg-red-600"
            on:click={() => removeTask(i)}
          >
            Borrar
          </button>
        </div>
      </li>
    {/each}
  </ul>
</div>
