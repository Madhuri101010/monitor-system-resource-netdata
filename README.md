Objective: Install Netdata and visualize system and app performance metrics.

 Tools: Netdata (free, open-source monitoring tool), Docker

 Deliverables: Screenshot of the dashboard and running metrics

# Mini-Guide (Hints):

a. Run via Docker: docker run -d --name=netdata -p 19999:19999 netdata/netdata
b. Access at http://localhost:19999
c. Monitor CPU, memory, disk, Docker containers
d. Take a screenshot of the dashboard and running metrics.
![Netdata Metrics](./screenshots/metrics.png)
d. Explore alerts and chart panels
![Netdata Alerts](./screenshots/Alerts.png)

e. Explore logs in /var/log/netdata
![Netdata logs](./screenshots/logs1.png)

windows Node Events:
![Netdata logs](./screenshots/Events%20for%20Windows%20machine.png)

Linux Node:
![Netdata logs](./screenshots/Logs.png)