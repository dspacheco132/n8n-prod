# 🚀 N8N Docker Setup

**Production-ready Docker configuration for N8N workflow automation platform**

Docker Docker Compose N8N Environment Variables

---

## 📋 About

This project provides a complete Docker Compose setup for running [N8N](https://n8n.io/) - a powerful workflow automation tool that allows you to connect different services and automate tasks. The configuration includes environment variable management, custom branding support, and production-ready settings.

### ✨ Features

* 🐳 **Docker Compose**: Easy deployment with a single command
* 🔐 **Environment Variables**: Secure configuration management with `.env` files
* 🎨 **Custom Branding**: Support for custom logos and favicons
* 🔒 **Basic Auth**: Built-in authentication support
* 📦 **Data Persistence**: Docker volumes for data storage
* ⚡ **Production Ready**: Optimized settings for production environments
* 🔄 **Auto-restart**: Container automatically restarts unless stopped
* 🌐 **Webhook Support**: Full webhook URL configuration

---

## 🛠️ Tech Stack

* **Containerization**: Docker & Docker Compose
* **Automation Platform**: N8N 2.0.0
* **Configuration**: Environment Variables (.env)
* **Execution**: Queue-based processing
* **Python Integration**: External Python runner support

---

## 🚀 Quick Start

### Prerequisites

* Docker installed and running
* Docker Compose (v2.0+)

### Installation

1. **Clone the repository**:
```bash
git clone https://github.com/dspacheco132/N8N.git
cd N8N
```

2. **Copy environment variables template**:
```bash
cp .env.example .env
```

3. **Configure your environment**:
   Edit the `.env` file with your settings:
   - Set your domain/host
   - Configure basic auth credentials (if needed)
   - Adjust webhook URLs and branding as required

4. **Start N8N**:
```bash
docker compose up -d
```

5. **Access N8N**:
   Open your browser and navigate to the URL configured in `.env`

---

## 📖 Usage

### Start Services

```bash
docker compose up -d
```

### Stop Services

```bash
docker compose down
```

### View Logs

```bash
docker compose logs -f n8n
```

### Restart Services

```bash
docker compose restart
```

### Update N8N Version

Edit the `image` tag in `docker-compose.yml` and restart:

```bash
docker compose pull
docker compose up -d
```

---

## ⚙️ Configuration

### Environment Variables

All configuration is managed through the `.env` file. See `.env.example` for a complete template with all available variables.

#### Key Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `N8N_HOST` | Domain name for N8N | `n8n.example.com` |
| `N8N_PORT` | Port number | `8000` |
| `N8N_PROTOCOL` | Protocol (http/https) | `https` |
| `N8N_BASIC_AUTH_ACTIVE` | Enable basic authentication | `false` |
| `N8N_BASIC_AUTH_USER` | Basic auth username | - |
| `N8N_BASIC_AUTH_PASSWORD` | Basic auth password | - |
| `N8N_WEBHOOK_URL` | Webhook base URL | - |
| `N8N_CUSTOM_LOGO_URL` | Custom logo URL | - |
| `N8N_CUSTOM_FAVICON_URL` | Custom favicon URL | - |
| `EXECUTIONS_PROCESS` | Execution process mode | `queue` |
| `PYTHON_RUNNER_MODE` | Python runner mode | `external` |

### Customization

#### Custom Branding

Set these variables in your `.env` file:

```env
N8N_CUSTOM_LOGO_URL=https://your-domain.com/logo.png
N8N_CUSTOM_FAVICON_URL=https://your-domain.com/favicon.ico
```

#### Basic Authentication

Enable basic auth for additional security:

```env
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=your_username
N8N_BASIC_AUTH_PASSWORD=your_secure_password
```

#### Webhook Configuration

Configure webhook URLs for your workflows:

```env
N8N_WEBHOOK_URL=https://your-domain.com
WEBHOOK_URL=https://your-domain.com
```

---

## 📁 Project Structure

```
N8N/
├── docker-compose.yml    # Docker Compose configuration
├── .env                  # Environment variables (not committed)
├── .env.example          # Environment variables template
├── .gitignore           # Git ignore rules
└── README.md            # This file
```

---

## 🔒 Security

⚠️ **IMPORTANT**: The `.env` file contains sensitive information and should **never** be committed to Git. It's already included in `.gitignore`.

### Security Best Practices

* ✅ Use strong passwords for `N8N_BASIC_AUTH_PASSWORD`
* ✅ Keep your `.env` file secure and never share it
* ✅ Use HTTPS in production (`N8N_PROTOCOL=https`)
* ✅ Regularly update N8N to the latest version
* ✅ Review and restrict network access as needed

---

## 💾 Data Persistence

N8N data is persisted in the Docker volume `n8n_data`. This includes:
* Workflows
* Credentials
* Execution history
* Settings

### Backup Data

```bash
docker compose exec n8n tar czf /tmp/n8n-backup.tar.gz /home/node/.n8n
docker cp $(docker compose ps -q n8n):/tmp/n8n-backup.tar.gz ./n8n-backup.tar.gz
```

### Restore Data

```bash
docker cp ./n8n-backup.tar.gz $(docker compose ps -q n8n):/tmp/
docker compose exec n8n tar xzf /tmp/n8n-backup.tar.gz -C /home/node/.n8n
docker compose restart n8n
```

---

## 🐛 Troubleshooting

### Container won't start

Check logs for errors:
```bash
docker compose logs n8n
```

### Port already in use

Change the port in `.env`:
```env
N8N_PORT=8001
```

Then update `docker-compose.yml` port mapping accordingly.

### Permission issues

Ensure Docker has proper permissions:
```bash
sudo chown -R $USER:$USER .
```

### Reset everything

```bash
docker compose down -v
docker compose up -d
```

⚠️ **Warning**: This will delete all N8N data!

---

## 📚 Resources

* [N8N Documentation](https://docs.n8n.io/)
* [N8N Docker Hub](https://hub.docker.com/r/n8nio/n8n)
* [Docker Compose Documentation](https://docs.docker.com/compose/)

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/dspacheco132/N8N/issues).

---

## 📧 Contact

**Diogo Pacheco**

* Website: [diogopacheco.com](https://diogopacheco.com)
* GitHub: [@dspacheco132](https://github.com/dspacheco132)

---

**⭐ If you found this project helpful, please give it a star!**

Made with ❤️ by Diogo Pacheco
