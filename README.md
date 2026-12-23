# Digitalisation AIO Package

The **Digitalisation AIO (All-In-One) Package** is a comprehensive Docker-based stack that integrates tools for automation, data management, and visualisation. It is designed to facilitate efficient workflows, seamless communication, and insightful analysis.

> 🎓 **For education purposes only.** This package is designed for teaching and learning, and is **not** suitable for production use as supplied. Its default passwords are published in this repository, and security has been kept simple on purpose. See the [Disclaimer](#disclaimer) before using it for anything else.

> ⚠️ **IMPORTANT:** The latest version is **Version 3**, on the `main` branch. Older versions are kept on their own branches.

| Version | OpenPLC Runtime | Control Method | Host ports | Branch | Status |
|---------|----------------|----------------|------------|--------|--------|
| **v3.x** | Runtime v4 (headless) | OpenPLC Editor via REST API | Standard port + 10000 (OpenPLC 8443) | `main` | ✅ **Current** |
| **v2.x** | Runtime v4 (headless) | OpenPLC Editor via REST API | Standard ports | `v2` | 🔧 Maintenance |
| **v1.x** | Runtime v3 (web UI) | Web browser at :8080 | Standard ports | `v1` | 🔧 Maintenance |

To use an older version, clone its branch instead, e.g. `git clone -b v2 https://github.com/ctch3ng/Digitalisation-AIO-Package.git`, or pick the branch on GitHub before using **Code → Download ZIP**.

## 📋 Choose Your Version

### Version 3 (Latest) - **Recommended for new installations**

**Key Features:**
- ✅ OpenPLC Runtime v4 (headless)
- ✅ OpenPLC Runtime controlled via the OpenPLC Editor desktop application
- ✅ OpenPLC Runtime REST API interface (port 8443)
- ✅ OpenPLC Runtime has no web interface - program upload via the OpenPLC Editor only
- ✅ PostgreSQL 18 (TimescaleDB), Node-RED 5, latest Grafana and Mosquitto 2
- ✅ Host ports moved to standard + 10000 to avoid clashes with existing software
- ✅ Works on macOS, Windows (WSL2) and Linux
- ✅ New: Network Visualiser for learning computer networking concepts

## Components
- **Node-RED**: Automates workflows and orchestrates communication.
- **PostgreSQL**: Manages and stores time-series data.
- **Mosquitto**: Enables MQTT-based messaging between services.
- **Grafana**: Provides data visualisation and analytics.
- **Network Visualiser**: An interactive web page that helps you understand concepts in computer networking. Written in JavaScript with the help of Grok (xAI).
- **OpenPLC Runtime**: For running PLC programs (Modbus TCP/IP Enabled) - OpenPLC Editor needed to be downloaded and installed separately [https://autonomylogic.com/](https://autonomylogic.com/).

---

## Key Features
- Pre-configured Mosquitto broker with username and password authentication.
- Node-RED flows demonstrating:
  - MQTT communication.
  - PostgreSQL integration for database creation and data management.
- Ready-to-use Grafana dashboard template for visualising time-series data.

---

## Quick Start

### Prerequisites
1. `Windows` users: **Docker Desktop** with WSL2 (Ubuntu). Docker Desktop should be linked (integrated) to your WSL2 instance.
2. `Mac` users: **Docker Desktop** and Xcode installed.

### Setup Steps
1. Clone this repository, and update ownership.
```bash
git clone https://github.com/ctch3ng/Digitalisation-AIO-Package.git
```
🚨 For *Windows* users, run the following.

Rationale: On most Linux (Ubuntu included) systems, UID 1000 and GID 1000 typically refer to the first regular user account created and the primary group associated with the first non-system user account, respectively. You can use the command `id -u` and `id -g` to find your UID and GID, respectively.

```bash
sudo chown -R 1000:1000 Digitalisation-AIO-Package/
```
🚨 For *Mac* users, run the following instead.

Rationale: On MacOS systems, UID 501 and GID 20 typically refer to the first regular user account created and the primary group associated with the first non-system user account, respectively. You can use the command `id -u` and `id -g` to find your UID and GID, respectively

```bash
sudo chown -R 501:20 Digitalisation-AIO-Package/
```
🚨For both *Mac* and *Windows* users, run the following.

Rationale: In Node-Red, installing packages via the `Manage palette` could remove the customised DHT and Button emulators that come with this package. The following is to make a copy of them to the folder `Temp`, such that we can reapply them later when needed. 

```bash
sudo cp -r ./Digitalisation-AIO-Package/nodered-data/node_modules/ ./Digitalisation-AIO-Package/temp
```

2. Configure the `.env` file with your preferred credentials. (You can skip this if you just want to give it a test drive)
- Set your PostgreSQL password.
  - The default password is `05JD£AEBW2'f`.
- Define Grafana admin credentials.
  - The default username and password are `admin` and `0m{-}>7nP8)C`, respectively. 
3. Launch the stack:
```bash
cd Digitalisation-AIO-Package/
```
```bash
sudo docker compose up -d
```
🔄 **Updating to the latest versions.** `docker compose up -d` reuses the images already on your computer, so the package keeps working offline and doesn't change unexpectedly. When you are asked to update (e.g. at the start of term), run the following. It downloads the newest images and recreates only the containers that changed. Your Node-RED flows, Grafana settings and database are kept.
```bash
sudo docker compose up -d --pull always
```
Note: `docker compose start` and the play button in Docker Desktop never update anything; they only restart the existing containers.

4. Access the services. To avoid clashing with other software on your computer, each host port is the standard port **+ 10000** (OpenPLC is the only exception):

| Service | From your computer | Between containers (Node-RED, Grafana) |
|---|---|---|
| Node-RED | [http://localhost:11880](http://localhost:11880) | `digitalisation-aio-package-nodered-1:1880` |
| Grafana | [http://localhost:13000](http://localhost:13000) | `digitalisation-aio-package-grafana-1:3000` |
| PostgreSQL | `localhost:15432` | `digitalisation-aio-package-postgres-1:5432` |
| MQTT (Mosquitto) | `localhost:11883` | `digitalisation-aio-package-mosquitto-1:1883` |
| Network Visualiser | [http://localhost:18080](http://localhost:18080) | `digitalisation-aio-package-visualiser-1:8080` |
| OpenPLC Runtime | `localhost:8443` via the OpenPLC Editor (download and install separately) | `digitalisation-aio-package-openplc-runtime-1:8443` |

OpenPLC stays on 8443 because the OpenPLC Editor only connects to that port. Its data lives in memory, so after the container restarts, create the runtime login again from the Editor.

# Node-RED Demo (Post-installation Steps)
Under `Manage palette`, search and install the following modules.
  - `node-red-contrib-postgresql`
  - `@flowfuse/node-red-dashboard`
  - `node-red-contrib-modbus`
  - `node-red-contrib-lfo`
    
Under `Configuration nodes`, expand `digitalisation-aio-package-mosquitto-1`. Enter the following information under `Security`
- Username: `mqtt_user1`
- Password: `P71X95tQ!]tm`

🚨🚨Return to your Ubuntu or Terminal, and run the following to install the DHT and button emulators. In the future, if the emulators are removed due to the installation of other modules, you can run this again and reinstall them.

Assuming you are inside the directory (folder) `Digitalisation-AIO-Package`

```bash
cp -r ./temp/* ./nodered-data/node_modules/
sudo docker compose stop
sudo docker compose start
```


# Grafana Dashboard Demo (Post-installation Steps)
 - Under `Data sources`, add PostgreSQL with the following information.
   - Host URL: `digitalisation-aio-package-postgres-1:5432`
   - Database name: `postgres`
   - Username: `postgres`
   - Password: `05JD£AEBW2'f`
   - TLS/SSL Mode: `disable`
   - TimescaleDB: `enable`
 - Import the `Dashboard Demo.json` from the `grafana-data/` directory into Grafana via Dashboards -> Import. 
 - Edit `Sensor 1` and `Sensor 2` panels. Select `grafana-postgresql-datasource` as the source.

Note: Docker containers can reach out to each other via their container names; by default, they are
 - NodeRed: `digitalisation-aio-package-nodered-1`
 - PostgreSQL: `digitalisation-aio-package-postgres-1`
 - Mosquitto: `digitalisation-aio-package-mosquitto-1`
 - Grafana: `digitalisation-aio-package-grafana-1`
 - OpenPLC Runtime: `digitalisation-aio-package-openplc-runtime-1`
 - Network Visualiser: `digitalisation-aio-package-visualiser-1`

# Network Visualiser
Open [http://localhost:18080](http://localhost:18080) in your web browser. The visualiser is a standalone web page: it needs no set-up and does not connect to the other services.

🍎 On Apple Silicon Macs (M1 and later), the visualiser runs through Docker Desktop's Intel emulation, so it may take a little longer to start. If it does not start, turn on **Use Rosetta for x86_64/amd64 emulation on Apple Silicon** in Docker Desktop → Settings → General.

# [Optional] Updating Mosquitto's credentials (Again, you can skip this if you just want to give it a test drive)
- Enter the Mosquitto container:
```bash
docker exec -it digitalisation-aio-package-mosquitto-1 sh
```
  - (Use `docker ps` to confirm the container name if this does not work.)

- Navigate to the password file directory:
```bash
cd /mosquitto/config
```
- Update the password file (Here, the default username and password are `mqtt_user1` and `P71X95tQ!]tm`, respectively):
```bash
rm passwordfile
echo "mqtt_user1:P71X95tQ!]tm" > passwordfile
chmod 0700 passwordfile
```
- Hash the password file:
```bash
mosquitto_passwd -U passwordfile
```
- Exit the container:
```bash
exit
```

---

# Appendix: Upgrading from Version 2 to Version 3

Version 3 moves Node-RED from version 4 (Node.js 22) to version 5 (Node.js 24). If Node-RED says *Flows stopped due to missing node types* after the upgrade, rebuild the palette modules for the new Node.js version, then restart Node-RED. Run these inside the `Digitalisation-AIO-Package` folder:
```bash
sudo docker compose exec -w /data nodered npm rebuild
sudo docker compose restart nodered
```

---

# Disclaimer

This package is provided **for education purposes only**, to support teaching and learning about Industry 4.0 and digitalisation. It is **not** intended for use in a production environment.

- **Default credentials are public.** The passwords for PostgreSQL, Grafana and Mosquitto are published in this repository, so anyone who reads it knows them.
- **Security is kept simple on purpose.** Services are exposed on your computer's network ports, database connections are not encrypted, and the OpenPLC Runtime keeps its settings in memory only.
- **For any production or real-world use**, you must at least:
  - enforce strong, unique passwords for every service and keep them out of version control;
  - harden security, e.g. enable TLS/encryption, restrict network access with a firewall, and expose only the ports you need;
  - keep every component updated, and follow the security guidance of each upstream project (PostgreSQL/TimescaleDB, Node-RED, Grafana, Eclipse Mosquitto and OpenPLC);
  - put backups and monitoring in place.

This package is provided "as is", without warranty of any kind. The authors and contributors are **not responsible for any loss, damage or other consequences** arising from the use of this package. You use it at your own risk.
