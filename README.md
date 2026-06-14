# 🚀 n8n Docker Compose Configuration

[![Docker](https://img.shields.io/badge/Docker-Required-blue?style=for-the-badge&logo=docker)](https://www.docker.com/)
[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange?style=for-the-badge&logo=n8n)](https://n8n.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge&logo=postgresql)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-Cache-red?style=for-the-badge&logo=redis)](https://redis.io/)

> ⚡ **Production-ready Docker Compose configuration for n8n workflow automation platform with PostgreSQL and Redis for enhanced performance and reliability.**

---

## ✨ Features

| Feature | Description | Status |
|---------|-------------|--------|
| 🔄 **n8n Workflow Automation** | Full-featured workflow automation platform | ✅ Ready |
| 🗄️ **PostgreSQL Database** | Persistent data storage for workflows and executions | ✅ Ready |
| ⚡ **Redis Queue** | High-performance job queue for workflow execution | ✅ Ready |
| 🐳 **Docker Compose** | Easy deployment and management | ✅ Ready |
| 🔐 **Basic Authentication** | Secure access with username/password | ✅ Ready |
| 🏭 **Production Ready** | Configured for production environment | ✅ Ready |
| 🌍 **Timezone Support** | Configured for Asia/Kolkata timezone | ✅ Ready |

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- 🐳 **Docker** (version 20.10 or higher)
- 🐙 **Docker Compose** (version 2.0 or higher)
- 💾 **At least 2GB of available RAM**
- 🔌 **Port 5678 available on your system**

> 💡 **Quick Check**: Run `docker --version` and `docker-compose --version` to verify your installation.

---

## 🛠️ Quick Start

### 1️⃣ Create Project Directory
```bash
mkdir n8n-project
cd n8n-project
```

### 2️⃣ Copy Configuration
Download or copy the `docker-compose.yml` file to your project directory.

### 3️⃣ Launch Services
```bash
docker-compose up -d
```

### 4️⃣ Access n8n
🌐 **Open your browser and navigate to:** `http://localhost:5678`

🔑 **Login Credentials:**
- **Username:** `admin`
- **Password:** `password`

> 🎉 **Congratulations!** Your n8n instance is now running with PostgreSQL and Redis.

---

## ⚙️ Configuration

### 🔧 Environment Variables

| Variable | Description | Default Value | Required |
|----------|-------------|---------------|----------|
| `DB_TYPE` | Database type | `postgres` | ✅ |
| `DB_POSTGRESDB_HOST` | PostgreSQL host | `postgres` | ✅ |
| `DB_POSTGRESDB_PORT` | PostgreSQL port | `5432` | ✅ |
| `DB_POSTGRESDB_DATABASE` | Database name | `n8n` | ✅ |
| `DB_POSTGRESDB_USER` | Database user | `n8n` | ✅ |
| `DB_POSTGRESDB_PASSWORD` | Database password | `n8n` | ✅ |
| `QUEUE_MODE` | Queue mode | `redis` | ✅ |
| `QUEUE_REDIS_HOST` | Redis host | `redis` | ✅ |
| `QUEUE_REDIS_PORT` | Redis port | `6379` | ✅ |
| `N8N_RUNNERS_ENABLED` | Enable workflow runners | `true` | ✅ |
| `N8N_BASIC_AUTH_ACTIVE` | Enable basic authentication | `true` | ✅ |
| `N8N_BASIC_AUTH_USER` | Admin username | `admin` | ✅ |
| `N8N_BASIC_AUTH_PASSWORD` | Admin password | `password` | ✅ |
| `GENERIC_TIMEZONE` | Timezone | `Asia/Kolkata` | ✅ |

### 📁 Volumes

| Volume | Purpose | Location |
|--------|---------|----------|
| `postgres_data` | PostgreSQL database data | `/var/lib/postgresql/data` |
| `redis_data` | Redis cache data | `/data` |
| `n8n_data` | n8n application data and workflows | `/home/node/.n8n` |

---

## 🚀 Usage Commands

### ▶️ Start Services
```bash
docker-compose up -d
```

### ⏹️ Stop Services
```bash
docker-compose down
```

### 📊 View Logs
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs n8n
docker-compose logs postgres
docker-compose logs redis
```

### 🔄 Restart Services
```bash
docker-compose restart
```

### 📈 Monitor Resources
```bash
docker stats
```

---

## 🔒 Security Considerations

> ⚠️ **Important Security Notes for Production Use**

### 🔐 Change Default Credentials
The default admin credentials are set for development. **Change them in production:**

```yaml
N8N_BASIC_AUTH_USER: your-secure-username
N8N_BASIC_AUTH_PASSWORD: your-strong-password
```

### 🗄️ Database Security
- Consider changing default PostgreSQL credentials
- Use strong, unique passwords
- Restrict database access

### 🌐 Network Security
- Configure proper firewall rules
- Use reverse proxy (nginx/traefik) for production
- Enable HTTPS with SSL certificates

---

## 📊 Monitoring & Health Checks

### 🏥 Health Endpoints
- **n8n Health:** `http://localhost:5678/healthz`
- **PostgreSQL:** Check container logs
- **Redis:** Check container logs

### 📈 Resource Monitoring
```bash
# Real-time resource usage
docker stats

# Container status
docker-compose ps
```

---

## 🔧 Troubleshooting

### 🚨 Common Issues

#### 1. Port Already in Use
```bash
# Check what's using port 5678
lsof -i :5678

# Alternative: Use different port
# Edit docker-compose.yml and change "5678:5678" to "8080:5678"
```

#### 2. Database Connection Issues
```bash
# Check PostgreSQL logs
docker-compose logs postgres

# Verify database is running
docker-compose ps postgres
```

#### 3. Redis Connection Issues
```bash
# Check Redis logs
docker-compose logs redis

# Test Redis connection
docker-compose exec redis redis-cli ping
```

### 🔄 Reset Everything
```bash
# Stop and remove all containers, networks, and volumes
docker-compose down -v

# Start fresh
docker-compose up -d
```

---

## 📚 Additional Resources

| Resource | Description | Link |
|----------|-------------|------|
| 📖 **n8n Documentation** | Official n8n documentation | [docs.n8n.io](https://docs.n8n.io/) |
| 👥 **n8n Community** | Community forum and support | [community.n8n.io](https://community.n8n.io/) |
| 🐳 **Docker Compose Docs** | Docker Compose documentation | [docs.docker.com/compose](https://docs.docker.com/compose/) |
| 🎥 **n8n YouTube** | Video tutorials and guides | [YouTube Channel](https://www.youtube.com/c/n8n-io) |

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. 🐛 **Report bugs** by creating an issue
2. 💡 **Suggest enhancements** for new features
3. 📝 **Improve documentation** with pull requests
4. ⭐ **Star this repository** if you find it helpful

---

## 📄 License

This configuration is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

<div align="center">

**Amar Singh Rathour**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/amar-singh-rathour/)

</div>

---

<div align="center">

⭐ **Star this repository if you find it helpful!** ⭐

**Made with ❤️ for the n8n community**

</div> 