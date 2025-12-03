# Svelte Todo App

A beautiful, modern todo application built with Svelte, containerized with Docker, and ready for deployment.

## Features

- ✨ Modern, responsive UI
- 💾 Local storage persistence
- ✅ Mark todos as complete
- 🗑️ Delete todos
- 📊 Todo statistics
- 🐳 Docker support
- 🚀 GitHub Actions CI/CD

## Getting Started

### Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

The app will be available at `http://localhost:5173`

### Docker

#### Build and run with Docker

```bash
# Build the image
docker build -t svelte-todo-app .

# Run the container
docker run -p 3000:80 svelte-todo-app
```

#### Using Docker Compose

```bash
# Build and run
docker-compose up --build

# Run in background
docker-compose up -d

# Stop
docker-compose down
```

The app will be available at `http://localhost:3000`

## Deployment

### GitHub Actions

The repository includes a GitHub Actions workflow that:
- Builds the application on push to main
- Creates a Docker image
- Tests the Docker container

To deploy to a production environment, you can extend the workflow to push to a container registry (Docker Hub, GitHub Container Registry, etc.) and deploy to your hosting platform.

### Manual Deployment

1. Build the Docker image:
   ```bash
   docker build -t svelte-todo-app .
   ```

2. Push to your container registry:
   ```bash
   docker tag svelte-todo-app your-registry/svelte-todo-app:latest
   docker push your-registry/svelte-todo-app:latest
   ```

3. Deploy to your hosting platform (AWS, Google Cloud, Azure, etc.)

## Project Structure

```
.
├── src/
│   ├── components/
│   │   ├── AddTodo.svelte
│   │   ├── TodoItem.svelte
│   │   └── TodoList.svelte
│   ├── App.svelte
│   ├── app.css
│   └── main.js
├── .github/
│   └── workflows/
│       └── deploy.yml
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── package.json
└── vite.config.js
```

## Technologies

- **Svelte** - UI framework
- **Vite** - Build tool
- **Docker** - Containerization
- **Nginx** - Web server for production
- **GitHub Actions** - CI/CD

## License

MIT

