<script>
  import { onMount } from 'svelte';
  import TodoList from './components/TodoList.svelte';
  import AddTodo from './components/AddTodo.svelte';
  
  let todos = [];
  
  // Load todos from localStorage on mount
  onMount(() => {
    if (typeof window !== 'undefined') {
      const stored = localStorage.getItem('todos');
      if (stored) {
        try {
          todos = JSON.parse(stored);
        } catch (e) {
          console.error('Error parsing todos from localStorage:', e);
          todos = [];
        }
      }
    }
  });
  
  function addTodo(event) {
    // In Svelte, custom events pass data via event.detail
    const text = event.detail;
    if (!text || typeof text !== 'string' || !text.trim()) return;
    
    const newTodo = {
      id: Date.now(),
      text: text.trim(),
      completed: false,
      createdAt: new Date().toISOString()
    };
    todos = [...todos, newTodo];
    saveTodos();
  }
  
  function toggleTodo(event) {
    const id = event.detail;
    todos = todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    );
    saveTodos();
  }
  
  function deleteTodo(event) {
    const id = event.detail;
    todos = todos.filter(todo => todo.id !== id);
    saveTodos();
  }
  
  function saveTodos() {
    if (typeof window !== 'undefined') {
      localStorage.setItem('todos', JSON.stringify(todos));
    }
  }
</script>

<main>
  <div class="container">
    <h1>✨ Todo App</h1>
    <AddTodo on:add={addTodo} />
    <TodoList {todos} on:toggle={toggleTodo} on:delete={deleteTodo} />
    {#if todos.length > 0}
      <div class="stats">
        <span>{todos.filter(t => !t.completed).length} remaining</span>
        <span>{todos.filter(t => t.completed).length} completed</span>
      </div>
    {/if}
  </div>
</main>

<style>
  main {
    width: 100%;
  }
  
  .container {
    background: white;
    border-radius: 16px;
    padding: 32px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  }
  
  h1 {
    color: #667eea;
    margin-bottom: 24px;
    text-align: center;
    font-size: 2.5rem;
  }
  
  .stats {
    display: flex;
    justify-content: space-between;
    margin-top: 24px;
    padding-top: 16px;
    border-top: 1px solid #e0e0e0;
    color: #666;
    font-size: 0.9rem;
  }
</style>

