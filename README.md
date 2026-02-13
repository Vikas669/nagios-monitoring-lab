# Nagios Monitoring Lab (Linux + Windows)

This project is a hands-on monitoring lab that I built to learn infrastructure monitoring using Nagios Core.  
The goal was to set up a real monitoring environment where a Nagios server monitors both Linux and Windows machines inside a VMware virtual lab.

## What I Implemented

- Installed Nagios Core on Ubuntu Linux
- Configured Linux host monitoring using NRPE
- Configured Windows host monitoring using NSClient++
- Verified connectivity between Nagios server and hosts
- Implemented multiple service checks

## Monitoring Services Configured

- Host availability (PING)
- CPU load monitoring
- Memory usage monitoring
- Disk usage monitoring
- HTTP service check
- System uptime monitoring

## Lab Architecture

Nagios Server (Ubuntu VM) → Linux Host + Windows Host

The environment was created in VMware with separate virtual machines to simulate a real network monitoring setup.

## Screenshots

### Linux Host Monitoring
![Linux Host](linux-host.png)

### Windows Host Monitoring
![Windows Host](windows-host.png)

### Hosts Overview
![Hosts](hosts-overview.png)

### Services Overview
![Services](services-overview.png)

## Key Learning Outcomes

- Practical experience with Nagios Core installation and configuration
- Understanding NRPE and NSClient++ communication
- Infrastructure monitoring concepts
- Service and host checks configuration
- Troubleshooting monitoring connectivity issues

## Author

Vikas Kumar  
Nagios Monitoring Lab – Self Practice Project
