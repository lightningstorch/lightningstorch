<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Manuel Spiss. Computer Science, Networks &amp; Security. Master's programme at JKU Linz, Austria.">
</picture>

I'm in the Master's programme in Computer Science at Johannes Kepler University Linz, with a focus on networks and security, and expect to graduate in summer 2027 with the Dipl.-Ing. degree. Before computer science I trained as a design engineer in tool making and worked as a product developer at Julius Blum, where I was responsible for the LEGRABOX and MOVENTO drawer systems.

Most of what I build is backend code or runs on edge devices. I also run the servers and the network underneath it myself.

### Working on now

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-thesis-dark.svg"><img align="left" width="112" src="assets/fig-thesis-light.svg" alt=""></picture>**Multi-camera person tracking**<br>
My thesis asks how reliably a person's path can be reconstructed across several cameras when biometric data is only used where appearance alone is not enough.<br>
<sub>Master's thesis · builds on the prototype below</sub><br clear="left">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-prototype-dark.svg"><img align="left" width="112" src="assets/fig-prototype-light.svg" alt=""></picture>**Distributed multi-camera tracking prototype**<br>
One device engine per camera detects and tracks people, then sends tracklets with appearance embeddings (no images) to a backend that matches them across cameras.<br>
<sub>Major Project at JKU, the software base for the thesis · Python, PyTorch, FastAPI, SQLite</sub><br clear="left">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-refismart-dark.svg"><img align="left" width="112" src="assets/fig-refismart-light.svg" alt=""></picture>**[Refismart](https://refismart.app)**<br>
An iOS app for keeping track of the pantry and the groceries. It reads receipts with OCR and syncs through a Supabase instance I host myself.<br>
<sub>In beta · Swift, Vision OCR, Supabase</sub><br clear="left">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-homelab-dark.svg"><img align="left" width="112" src="assets/fig-homelab-light.svg" alt=""></picture>**Self-hosted infrastructure**<br>
The servers I run myself: a two-tier reverse proxy, CrowdSec with AppSec/WAF, DNS filtering for the whole network, a VPN and local LLMs.<br>
<sub>Homelab · Linux, Docker, CrowdSec, TrueNAS</sub><br clear="left">

The code for most of this is in private repositories on my own Gitea server. I'm happy to walk through it in an interview.

### Public code

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-voip-dark.svg"><img align="left" width="112" src="assets/fig-voip-light.svg" alt=""></picture>**[VoIP call analyzer](https://github.com/lightningstorch/Bachelor_VoIP_Softphone)**<br>
My bachelor's thesis. It rebuilds SIP/RTP calls from live traffic or PCAP files and works out who spoke when.<br>
<sub>tshark, RabbitMQ, FastAPI, Docker</sub><br clear="left">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-voip-ui-dark.svg"><img align="left" width="112" src="assets/fig-voip-ui-light.svg" alt=""></picture>**[VoIP analyzer dashboard](https://github.com/lightningstorch/Bachelor_VoIP_UI)**<br>
The web UI for the analyzer. You upload a capture, follow the log live over SSE and get call timelines and speaking-time charts.<br>
<sub>Streamlit, Plotly, httpx-sse</sub><br clear="left">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-weather-dark.svg"><img align="left" width="112" src="assets/fig-weather-light.svg" alt=""></picture>**[Embedded weather station](https://github.com/lightningstorch/Embedded_Wetter_Station)**<br>
A team project: three Raspberry Pis that talk over MQTT, store their data in SQLite and show it on a live dashboard.<br>
<sub>Raspberry Pi, MQTT, SQLAlchemy</sub><br clear="left">

### Tools

<table>
  <tr><td><b>Languages</b></td><td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-python-dark.svg"><img src="assets/tool-python-light.svg" width="88" alt="Python"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-swift-dark.svg"><img src="assets/tool-swift-light.svg" width="88" alt="Swift"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-kotlin-dark.svg"><img src="assets/tool-kotlin-light.svg" width="88" alt="Kotlin"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-java-dark.svg"><img src="assets/tool-java-light.svg" width="88" alt="Java"></picture></td></tr>
  <tr><td><b>Backend and messaging</b></td><td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-fastapi-dark.svg"><img src="assets/tool-fastapi-light.svg" width="88" alt="FastAPI"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-rabbitmq-dark.svg"><img src="assets/tool-rabbitmq-light.svg" width="88" alt="RabbitMQ"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-nats-dark.svg"><img src="assets/tool-nats-light.svg" width="88" alt="NATS"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-mqtt-dark.svg"><img src="assets/tool-mqtt-light.svg" width="88" alt="MQTT"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-redis-dark.svg"><img src="assets/tool-redis-light.svg" width="88" alt="Redis"></picture></td></tr>
  <tr><td><b>Data and dashboards</b></td><td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-postgresql-dark.svg"><img src="assets/tool-postgresql-light.svg" width="88" alt="PostgreSQL"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-sqlite-dark.svg"><img src="assets/tool-sqlite-light.svg" width="88" alt="SQLite"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-sqlalchemy-dark.svg"><img src="assets/tool-sqlalchemy-light.svg" width="88" alt="SQLAlchemy"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-supabase-dark.svg"><img src="assets/tool-supabase-light.svg" width="88" alt="Supabase"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-streamlit-dark.svg"><img src="assets/tool-streamlit-light.svg" width="88" alt="Streamlit"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-plotly-dark.svg"><img src="assets/tool-plotly-light.svg" width="88" alt="Plotly"></picture></td></tr>
  <tr><td><b>Infrastructure</b></td><td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-linux-dark.svg"><img src="assets/tool-linux-light.svg" width="88" alt="Linux"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-docker-dark.svg"><img src="assets/tool-docker-light.svg" width="88" alt="Docker"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-git-dark.svg"><img src="assets/tool-git-light.svg" width="88" alt="Git"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-truenas-dark.svg"><img src="assets/tool-truenas-light.svg" width="88" alt="TrueNAS"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-raspberrypi-dark.svg"><img src="assets/tool-raspberrypi-light.svg" width="88" alt="Raspberry Pi"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-reverse-proxy-dark.svg"><img src="assets/tool-reverse-proxy-light.svg" width="88" alt="Reverse proxy"></picture></td></tr>
  <tr><td><b>Security and networks</b></td><td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-crowdsec-dark.svg"><img src="assets/tool-crowdsec-light.svg" width="88" alt="CrowdSec"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-wireshark-dark.svg"><img src="assets/tool-wireshark-light.svg" width="88" alt="Wireshark"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-pfsense-dark.svg"><img src="assets/tool-pfsense-light.svg" width="88" alt="pfSense"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-opnsense-dark.svg"><img src="assets/tool-opnsense-light.svg" width="88" alt="OPNsense"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-dns-filtering-dark.svg"><img src="assets/tool-dns-filtering-light.svg" width="88" alt="DNS filtering"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-vpn-dark.svg"><img src="assets/tool-vpn-light.svg" width="88" alt="VPN"></picture></td></tr>
  <tr><td><b>AI and vision</b></td><td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-pytorch-dark.svg"><img src="assets/tool-pytorch-light.svg" width="88" alt="PyTorch"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-opencv-dark.svg"><img src="assets/tool-opencv-light.svg" width="88" alt="OpenCV"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-jetson-dark.svg"><img src="assets/tool-jetson-light.svg" width="88" alt="NVIDIA Jetson"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-ros2-dark.svg"><img src="assets/tool-ros2-light.svg" width="88" alt="ROS 2"></picture></td></tr>
</table>

I'm looking for a job in software development, IT security or networking. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/manuel-spiss).
