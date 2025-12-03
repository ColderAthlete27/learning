<script>
  import { createEventDispatcher } from 'svelte';
  
  const dispatch = createEventDispatcher();
  let inputValue = '';
  
  function handleSubmit() {
    if (inputValue.trim()) {
      dispatch('add', inputValue.trim());
      inputValue = '';
    }
  }
  
  function handleKeydown(event) {
    if (event.key === 'Enter') {
      handleSubmit();
    }
  }
</script>

<div class="add-todo">
  <input
    type="text"
    placeholder="What needs to be done?"
    bind:value={inputValue}
    on:keydown={handleKeydown}
    class="todo-input"
  />
  <button on:click={handleSubmit} class="add-button">
    Add
  </button>
</div>

<style>
  .add-todo {
    display: flex;
    gap: 12px;
    margin-bottom: 24px;
  }
  
  .todo-input {
    flex: 1;
    padding: 12px 16px;
    border: 2px solid #e0e0e0;
    border-radius: 8px;
    font-size: 1rem;
    transition: border-color 0.2s;
  }
  
  .todo-input:focus {
    outline: none;
    border-color: #667eea;
  }
  
  .add-button {
    padding: 12px 24px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s;
  }
  
  .add-button:hover {
    background: #5568d3;
  }
  
  .add-button:active {
    transform: scale(0.98);
  }
</style>

