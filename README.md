# Smashboys

Modern landing page for Smashboys restaurant.

## 🚀 Hosting & Deployment

This project is configured to be hosted on multiple platforms:

### 1. Vercel (Recommended)
The project includes a `vercel.json` configuration for easy one-click deployment to [Vercel](https://vercel.com).

### 2. Docker
A `Dockerfile` is provided to containerize the application. To build and run:
```bash
docker build -t smashboys .
docker run -p 8080:8080 smashboys
```

### 3. Nginx
The repository includes an `nginx.conf` for deployment on standard web servers or within a custom Nginx setup.

## 🛠 Local Development
Run the local server using Python:
```bash
python3 serve.py
```
Access at `http://localhost:8080`.
