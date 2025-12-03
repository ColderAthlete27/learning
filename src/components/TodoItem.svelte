<script>
  import { createEventDispatcher } from 'svelte';
  
  export let todo;
  const dispatch = createEventDispatcher();
  
  function handleToggle() {
    dispatch('toggle', todo.id);
  }
  
  function handleDelete() {
    dispatch('delete', todo.id);
  }
</script>

<div class="todo-item" class:completed={todo.completed}>
  <input
    type="checkbox"
    checked={todo.completed}
    on:change={handleToggle}
    class="checkbox"
  />
  <span class="todo-text">{todo.text}</span>
  <button on:click={handleDelete} class="delete-button" aria-label="Delete todo">
    ×
  </button>
</div>

<style>
  .todo-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 16px;
    background: #f8f9fa;
    border-radius: 8px;
    transition: all 0.2s;
  }
  
  .todo-item:hover {
    background: #e9ecef;
  }
  
  .todo-item.completed {
    opacity: 0.6;
  }
  
  .checkbox {
    width: 20px;
    height: 20px;
    cursor: pointer;
    accent-color: #667eea;
  }
  
  .todo-text {
    flex: 1;
    font-size: 1rem;
    color: #333;
  }
  
  .todo-item.completed .todo-text {
    text-decoration: line-through;
    color: #999;
  }
  
  .delete-button {
    background: #ff6b6b;
    color: white;
    border: none;
    border-radius: 50%;
    width: 28px;
    height: 28px;
    font-size: 20px;
    line-height: 1;
    cursor: pointer;
    transition: background 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .delete-button:hover {
    background: #ee5a5a;
  }
</style>

