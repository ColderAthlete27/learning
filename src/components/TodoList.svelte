<script>
  import { createEventDispatcher } from 'svelte';
  import TodoItem from './TodoItem.svelte';
  
  export let todos = [];
  const dispatch = createEventDispatcher();
  
  function handleToggle(event) {
    dispatch('toggle', event.detail);
  }
  
  function handleDelete(event) {
    dispatch('delete', event.detail);
  }
</script>

<div class="todo-list">
  {#if todos.length === 0}
    <div class="empty-state">
      <p>No todos yet. Add one above! 🎉</p>
    </div>
  {:else}
    {#each todos as todo (todo.id)}
      <TodoItem
        {todo}
        on:toggle={handleToggle}
        on:delete={handleDelete}
      />
    {/each}
  {/if}
</div>

<style>
  .todo-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  
  .empty-state {
    text-align: center;
    padding: 40px 20px;
    color: #999;
  }
  
  .empty-state p {
    font-size: 1.1rem;
  }
</style>

