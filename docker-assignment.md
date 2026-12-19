---
title: Docker and Uptime Kuma on Proxmox
---

# Installing Docker and Uptime Kuma on a Proxmox Ubuntu VM

**Student:** Andrew Griffin  
**Project:** Docker and Docker Compose application deployment  
**Platform:** Ubuntu Server virtual machine hosted in the course Proxmox environment

## 1. Project introduction and purpose

For this assignment, I worked with an Ubuntu Server virtual machine in Proxmox to install Docker Engine, verify Docker Compose, and deploy **Uptime Kuma**, a self-hosted service-monitoring application. I chose Uptime Kuma because monitoring websites and servers connects directly to my interest in cybersecurity and system administration. The project also gave me practice working with Linux networking, Docker images, YAML configuration, and troubleshooting.

## 2. Proxmox VM setup

I opened my assigned Ubuntu Server virtual machine through the Proxmox web interface and accessed its terminal using the **Console** option. This allowed me to perform the installation on the VM instead of my Windows computer.

![Ubuntu Server in Proxmox](images/ubuntu-ss1.png)

*Figure 1. Ubuntu Server console in Proxmox, including network inspection.*

## 3. Ubuntu configuration

Before installing Docker, I checked the VM's network configuration and connectivity:

```bash
ip a
ip route
sudo netplan get
ping -c 4 8.8.8.8
ping -c 4 google.com
```

The configuration shown in my screenshots used the `ens18` interface, static addressing, the DNS servers `8.8.8.8` and `1.1.1.1`, and a default route via `10.30.28.1`. I initially experienced hostname-resolution and connectivity errors, so checking these settings was important. **Note:** One screenshot displays `10.30.28.0/24` as an interface address; that is normally a network address for a /24 subnet, so the assigned host IP should be confirmed before reusing this configuration.

![Netplan configuration](images/network-info.png)

*Figure 2. Detailed Netplan network settings.*

## 4. Docker installation

I updated the Ubuntu package lists and installed available upgrades:

```bash
sudo apt update
sudo apt upgrade -y
```

![Ubuntu upgrade](images/upgrade-complete.png)

*Figure 3. Ubuntu package upgrade completed.*

For a **supported Ubuntu release**, the Docker installation process uses Docker's official apt repository. The main preparation and installation commands are:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

After configuring the official Docker repository for the installed Ubuntu release, install Docker and the Compose plugin:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl status docker
```

My screenshot showed the Docker service status as **active (running)**.

![Docker running](images/docker-running.png)

*Figure 4. Docker installation and active Docker service.*

## 5. Docker Compose installation and verification

The `docker-compose-plugin` package provides Docker Compose. I checked the installation with:

```bash
sudo docker run hello-world
docker compose version
```

The `hello-world` test eventually succeeded after an earlier registry timeout. My terminal reported **Docker Compose version v2.35.1**.

![Docker Compose version](images/docker-compose-version.png)

*Figure 5. Successful Docker hello-world test and Docker Compose version.*

## 6. Complete docker-compose.yml

I created a project directory and opened a Compose configuration file:

```bash
mkdir -p ~/uptime-kuma
cd ~/uptime-kuma
nano docker-compose.yml
```

The file contains:

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    volumes:
      - ./data:/app/data
    ports:
      - "3001:3001"
```

The `image` entry selects Uptime Kuma version 2. The `restart` setting allows automatic restart unless the container is intentionally stopped. The volume stores application data persistently in a local `data` directory, and the port mapping makes the web interface available on port **3001**. No custom Dockerfile was needed because I used an existing Docker image.

![Docker Compose YAML](images/docker-compose-config.png)

*Figure 6. Docker Compose configuration in Nano.*

## 7. Launching Uptime Kuma

From the project directory, I used:

```bash
cd ~/uptime-kuma
sudo docker compose config
sudo docker compose config --images
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

The intended image was `louislam/uptime-kuma:2`. The screenshots show an initial Docker registry timeout, followed by the image being downloaded and the Uptime Kuma container starting. The Compose output also warned that multiple supported configuration files were present; the selected file was `docker-compose.yml`.

![Compose troubleshooting and status](images/container-status.png)

*Figure 7. Earlier pull timeout and later running-container output.*

![Container startup](images/container-startup.png)

*Figure 8. Uptime Kuma image download, container startup, and port mapping.*

## 8. Application testing

The command-line evidence shows that Docker ran successfully and that the Uptime Kuma container started. To finish testing the web application, the next checks are:

1. Run `hostname -I` to confirm the VM's current IP address.
2. Open `http://VM-IP:3001` in a browser that can reach the VM's network, replacing `VM-IP` with the actual address.
3. Create an administrator account and sign in.
4. Select **Add New Monitor**, choose **HTTP(s)**, enter a website URL, and save it.
5. Confirm that the monitor appears with a status result.

**Verification status:** The provided screenshots verify the Docker installation, Compose version, and container startup. Browser access and a working monitor were not shown in the submitted screenshots, so I have not marked those checks as completed.

## 9. Troubleshooting problems encountered

### DNS and network errors

During setup, I encountered messages including **Temporary failure in name resolution**, **Could not resolve host**, and **Destination Host Unreachable**. I inspected the network interface, IP address, gateway, and DNS configuration. This showed why networking should be verified before attempting to download software.

### Docker image download errors

I also encountered **Pull access denied** and a Docker registry connection timeout. I checked the image reference with `sudo docker compose config --images`, verified that the intended image was `louislam/uptime-kuma:2`, and retried the download and startup. Later screenshots show the image downloaded and the container started.

### Multiple Compose files warning

Docker Compose warned that multiple supported configuration filenames were present. The output identified `docker-compose.yml` as the file being used. For clarity, a student following this guide should keep one intended Compose configuration or explicitly specify the file with `docker compose -f docker-compose.yml ...`.

## 10. Conclusion

This project helped me practice running a Linux server in Proxmox, installing Docker and Docker Compose, writing a YAML configuration, and starting a containerized application. Troubleshooting the network and image-download problems was an important part of the process. The screenshots demonstrate a functioning Docker installation and Uptime Kuma container startup. The remaining final check is to document the browser dashboard and a configured monitor.

## References

- [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Compose plugin installation](https://docs.docker.com/compose/install/linux/)
- [Uptime Kuma project](https://github.com/louislam/uptime-kuma)
- [Official Uptime Kuma Compose file](https://github.com/louislam/uptime-kuma/blob/master/compose.yaml)
- [Netplan static IP configuration](https://netplan.readthedocs.io/en/stable/using-static-ip-addresses/)
- [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)

---

**Related coursework:** My earlier Arch Linux assignment remains available separately on this GitHub Pages site.
