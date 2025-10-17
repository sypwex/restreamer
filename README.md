# RTMP Restreamer

This project sets up an RTMP restreamer using NGINX with the RTMP module. It allows you to push live streams to multiple platforms such as Twitch, YouTube, VK, and Telegram.

## Setup Instructions

### Prerequisites
- Docker
- Docker Compose
- Systemd (for service management)

### Build and Run
1. Clone this repository.
2. Build the Docker image:
   ```fish
   docker-compose build
   ```
3. Start the RTMP restreamer:
   ```fish
   docker-compose up -d
   ```

### Configure Systemd Service
1. Copy the `restreamer.service` file to the systemd directory:
   ```fish
   sudo cp restreamer.service /etc/systemd/system/
   ```
2. Reload systemd to recognize the new service:
   ```fish
   sudo systemctl daemon-reload
   ```
3. Enable the service to start on boot:
   ```fish
   sudo systemctl enable restreamer.service
   ```
4. Start the service:
   ```fish
   sudo systemctl start restreamer.service
   ```

### Configuration
- Update `nginx.conf` to include your stream keys for each platform.
- The RTMP server listens on port `1935`.

### Stopping the Service
To stop the RTMP restreamer:
```fish
sudo systemctl stop restreamer.service
```

### Logs
To view logs for the service:
```fish
sudo journalctl -u restreamer.service
```
