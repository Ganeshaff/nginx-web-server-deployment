
# Nginx Web Server Deployment Using Docker and Linux

A hands-on Cloud Engineering project demonstrating how to deploy a custom animated website using Nginx, Docker, and Ubuntu Linux.

> This is a local web server deployment project, not a production cloud hosting environment.

## Project Overview

This project demonstrates how to configure and deploy an Nginx web server using Docker, host a custom HTML website, verify HTTP connectivity, analyze access and error logs, and test service recovery.

## Technologies Used

- Ubuntu 22.04 LTS (WSL2)
- Docker Engine
- Nginx
- HTML, CSS, JavaScript
- HTTP
- Linux CLI
- curl
- GitHub

## Architecture

```text
          Windows 11 Browser
                  |
                  | HTTP Request
                  v
          localhost:8080
                  |
                  v
         Ubuntu Linux (WSL2)
                  |
                  v
          Docker Container
                  |
                  v
             Nginx Server
                  |
                  v
         Custom HTML Website
                  |
                  v
       Persistent Files on D:
```

## Implementation Steps

1. Verified Ubuntu Linux and Docker installation.
2. Created the project workspace on the Windows D: drive.
3. Developed a responsive, animated website using HTML, CSS, and JavaScript.
4. Downloaded the Nginx unprivileged Docker image.
5. Verified that the image configured a non-root user and port 8080.
6. Deployed Nginx inside a Docker container.
7. Mounted the website directory as read-only.
8. Restricted the published HTTP port to localhost.
9. Accessed the website through a browser.
10. Tested HTTP 200 OK and 404 Not Found responses.
11. Analyzed Nginx access and error logs.
12. Added a custom SVG favicon and verified its HTTP response.
13. Restarted the container and verified service recovery.

## Security Configuration

- Nginx configured to run as a non-root user.
- Container Linux capabilities dropped.
- Privilege escalation disabled.
- Published HTTP port restricted to 127.0.0.1.
- Website files mounted read-only.
- Application files stored on the D: drive.

## HTTP Testing

| Test | Expected Result | Actual Result |
|---|---|---|
| Homepage request | HTTP 200 | Passed |
| Missing page request | HTTP 404 | Passed |
| Favicon request | HTTP 200 | Passed |
| Website after restart | HTTP 200 | Passed |

### Commands Used

Check HTTP response:

```bash
curl -I http://127.0.0.1:8080
```

Test a missing page:

```bash
curl -I http://127.0.0.1:8080/missing-page.html
```

View Nginx logs:

```bash
sudo docker logs --tail 20 nginx-web-server
```

Restart the container:

```bash
sudo docker restart nginx-web-server
```

## Project Screenshots

### 1. Custom Nginx Website

![Nginx Website](assets/01-nginx-website.png.png)

### 2. Running Docker Container

![Docker Container](assets/02-docker-container.png.png)

### 3. HTTP 200 OK Verification

![HTTP Connectivity Test](assets/03-http-200-test.png.png)

## Skills Demonstrated

- Linux administration
- Docker container management
- Nginx web server deployment
- HTTP connectivity testing
- HTTP status code troubleshooting
- Log analysis
- Container security basics
- Service restart and recovery testing
- GitHub project documentation

## Limitations

- The web server runs locally, not on AWS.
- HTTP is used without TLS encryption.
- The container is not configured for automatic restart after host reboot.
- No public hosting, DNS, or load balancer is configured.
- Full container vulnerability scanning and image signature verification were not performed.
- Production monitoring and automated backups are not configured.

## Future Improvements

- Configure HTTPS.
- Add automated health checks.
- Implement monitoring.
- Practice Nginx reverse proxy configuration.
- Deploy a similar web server on a cloud virtual machine.

---

**Author:** Ganesh Kumar S.

**Project Type:** Cloud Engineering Hands-on Lab
