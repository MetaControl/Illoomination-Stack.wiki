# Optimal Tech Stack for WordPress + Bricks (Frontend) and Medusa (Backend) on Two Hostinger VPS Servers

## 1. **WordPress + Bricks (Frontend) Server Stack** (Best Performance)

### **Operating System**:
- **Ubuntu 22.04 LTS**

### **Web Server**:
- **Nginx**: Lightweight and fast web server for serving content.
  - **FastCGI Cache**: To cache dynamic WordPress content at the server level.
  - Optimized Nginx configuration for performance:
    - `worker_processes auto;`
    - `worker_connections 4096;`
    - Enable `gzip` and `Brotli` compression.

### **Database**:
- **MySQL 8**: High performance and well-supported for WordPress.
  - Use the **InnoDB** engine for optimized query performance.
  - Tuned configuration:
    - **query_cache_size** = 128M
    - **innodb_buffer_pool_size** = 70% of available RAM

### **Object Caching**:
- **Redis**: Fast in-memory cache for frequently accessed database queries and WordPress objects.
  - **Redis Object Cache Plugin**: WordPress plugin to integrate Redis caching efficiently.
  - Redis is critical for reducing database load and speeding up content delivery.

### **PHP**:
- **PHP 8.1**: The latest PHP version for better performance.
  - **OPcache**: Enabled for caching precompiled PHP scripts to reduce server overhead.
  - **PHP-FPM**: Optimized for faster PHP processing with Nginx.

### **Caching**:
- **FastCGI Cache**: Integrated with Nginx to store pre-rendered pages, reducing server load for future requests.
  - Cache everything except logged-in users and dynamic data.

### **Image Optimization**:
- **ImageMagick**: Advanced image optimization and compression.
  - **WebP support**: Serve images in WebP format for reduced file size.
  - **Lazy loading** for images to improve initial load speed.

### **Content Delivery Network (CDN)**:
- **Cloudflare Pro**: For globally distributed static content, caching, and DDoS protection.
  - **Brotli compression**: Enabled for smaller file sizes and faster data transfer.
  - **Full Page Cache**: Configured via Cloudflare for ultimate speed in delivering cached content.

### **Security**:
- **Let’s Encrypt**: Automatic SSL/TLS certificate for secure communication.
- **Fail2ban**: Prevent brute force attacks on login attempts.
- **UFW**: Configured for basic firewall rules to secure open ports.

### **Monitoring**:
- **New Relic**: Monitoring tool to analyze server performance and identify bottlenecks in real-time.
- **GTmetrix**: For frontend speed tests and optimization.

---

## 2. **Medusa (Backend eCommerce API) Server Stack** (Best for eCommerce API Performance)

### **Operating System**:
- **Ubuntu 22.04 LTS**

### **Web Server**:
- **Nginx**: High-performance web server acting as a reverse proxy for API requests.
  - Reverse proxy for fast communication between the backend (Node.js) and clients.

### **Node.js**:
- **Node.js 18.x LTS**: The latest long-term support version of Node.js for running Medusa.
  - **PM2**: Process manager to keep Node.js services running smoothly, restart on failure, and load balancing.

### **Database**:
- **PostgreSQL 13**: Primary database for handling complex eCommerce operations (products, orders, users).
  - **Tuned PostgreSQL settings**:
    - **shared_buffers** = 25% of RAM
    - **work_mem** = 8MB per concurrent process
    - **max_connections** = Based on available RAM and traffic expectations.

- **MongoDB**: Used for storing flexible data, such as unstructured product metadata.
  - Ideal for catalog management or additional product data with varying schema structures.

### **Caching**:
- **Redis**: In-memory caching for storing API results and reducing database queries.
  - Redis helps cache frequently accessed product data and API responses to speed up user interactions.
  - **TTL settings** to cache data for optimal durations based on use case.

### **Image Optimization**:
- **ImageMagick**: Optimizes and compresses product images for fast delivery.
  - Serve **WebP** format images for better performance.

### **Content Delivery Network (CDN)**:
- **Cloudflare Pro**: Globally cache product images and static files to improve load times for international users.
  - Caching static assets and API responses with rules to avoid caching dynamic checkout or login data.

### **Security**:
- **Let’s Encrypt**: Automatic SSL certificate for securing API requests.
- **Fail2ban**: To prevent brute force attacks on the API endpoints.
- **Rate Limiting**: Nginx rate limiting to prevent abuse of the API.

### **Queue Processing**:
- **BullMQ**: For managing background jobs (e.g., sending emails, processing orders) asynchronously.

### **Monitoring**:
- **Elastic APM**: Performance monitoring tool for Node.js to track request times, errors, and optimize bottlenecks.
- **Grafana + Prometheus**: For real-time metrics, visualizing server performance and uptime.

---

# Summary of the Optimal Tech Stack

## **WordPress + Bricks Frontend** (Hostinger VPS):
- **OS**: Ubuntu 22.04 LTS
- **Web Server**: Nginx + FastCGI Cache
- **Database**: MySQL 8 (InnoDB)
- **Caching**: Redis + FastCGI Cache
- **Image Optimization**: ImageMagick (with WebP)
- **CDN**: Cloudflare Pro
- **Security**: Let’s Encrypt, Fail2ban, UFW
- **PHP**: PHP 8.1 + OPcache

## **Medusa Backend (eCommerce API)** (Hostinger VPS):
- **OS**: Ubuntu 22.04 LTS
- **Web Server**: Nginx (reverse proxy)
- **Node.js**: Node.js 18.x LTS + PM2
- **Databases**: PostgreSQL 13 + MongoDB
- **Caching**: Redis
- **Image Optimization**: ImageMagick (with WebP)
- **CDN**: Cloudflare Pro
- **Queue Processing**: BullMQ
- **Security**: Let’s Encrypt, Fail2ban, Rate Limiting
