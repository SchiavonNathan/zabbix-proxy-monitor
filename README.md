# Zabbix Proxy Monitor

Real-time web dashboard for monitoring Zabbix proxies, featuring an interactive service map, proxy health tracking, performance charts, and customizable layouts.

![Zabbix Proxy Dashboard](./static/public/1-prx.jpg)

![Zabbix Proxy Statistics](./static/public/2-prx.jpg)

---

## Key Features

- **Real-Time Monitoring:** Live health and connectivity status for all registered Zabbix proxies.
- **Interactive Service Map:** Visual topology with color-coded proxy states and proactive alerting.
- **Custom Layouts:** Save and reload custom dashboard/map arrangements.
- **Performance Charts:** Historical proxy performance and data-processing visibility.
- **Responsive UI:** Adapts cleanly across desktop and operational wallboard screens.

---

## Quick Start (Docker Compose)

### Prerequisites
- Docker
- Docker Compose
- Access to a Zabbix Server API

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/SchiavonNathan/zabbix-proxy-monitor.git
   cd zabbix-proxy-monitor
   ```

2. **Configure environment variables**
   ```bash
   cp .envexample .env
   ```
   Edit `.env` with your Zabbix credentials and Flask secret:
   ```env
   ZABBIX_SERVER=https://your-zabbix-server.com
   ZABBIX_USER=your_user
   ZABBIX_PASSWORD=your_password
   FLASK_SECRET_KEY=a_random_secret_key
   ```

3. **Start the application**
   ```bash
   docker compose up -d
   ```

4. **Open the dashboard**
   - http://localhost:5001

### Useful Docker Commands

```bash
# View container logs
docker compose logs -f

# Stop containers
docker compose down

# Rebuild and restart after changes
docker compose up -d --build
```

---

## Production Deployment (Bare Metal / VM)

### Prerequisites
- Python 3.9+
- Access to a Zabbix Server API

### Installation

1. **Create and activate a virtual environment**

   **Windows:**
   ```powershell
   python -m venv venv
   venv\Scripts\activate
   ```

   **Linux / macOS:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. **Install dependencies and configure `.env`**
   ```bash
   pip install -r requirements.txt
   cp .envexample .env
   ```

### Running in Production

**Windows (Waitress):**
```powershell
.\start_prod.ps1
# Or manually:
$env:FLASK_ENV = "production"
python -m waitress --port=5001 wsgi:app
```

**Linux / Unix (Gunicorn):**
```bash
chmod +x start_prod.sh
./start_prod.sh
# Or manually:
export FLASK_ENV="production"
gunicorn --config gunicorn_config.py wsgi:app
```

### Linux `systemd` Service

1. Copy the unit file to `/etc/systemd/system/`:
   ```bash
   sudo cp zabbix-dashboard.service /etc/systemd/system/
   ```
2. Update the working directory/paths inside the unit file to match your installation.
3. Reload and enable the service:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl start zabbix-dashboard
   sudo systemctl enable zabbix-dashboard
   ```

---

## License

Licensed under the [MIT License](./LICENSE).
