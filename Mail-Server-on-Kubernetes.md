# Setting Up Your Mail Server on Kubernetes for Email Delivery

This guide explains how to set up and manage your mail server infrastructure using **Kubernetes (K8s)** to handle **transactional emails** and **email marketing**, while leveraging **Google Workspace** for direct customer communication.

We will use **Postal** as the primary mail server for **transactional emails**, and **Mautic** for **email marketing** via Postal's SMTP. Initially, all emails will be sent from a **single IP address** which we will gradually **warm up** to improve its reputation. Once the IP has a good reputation, we will add a second IP to be dedicated to **Postal** for transactional emails, leaving Mautic with the original, warmed-up IP for marketing emails. Direct support emails will continue to use Google Workspace for simplicity and efficiency.

## 1. Core Email Protocols
To set up your mail server, you will need to configure these key email protocols on **Postal**:

**SMTP** (Simple Mail Transfer Protocol): Used for sending emails.
- Example Software: Postal, configured to handle all transactional emails for Medusa backend.

**IMAP/POP3** (Optional for Transactional Emails): Since we are focusing on outbound transactional and marketing emails, there is no need to set up IMAP or POP3, which are used for receiving emails and keeping them synchronized.

## 2. Email Authentication
To ensure **deliverability** and prevent your emails from being flagged as spam, configure these three authentication mechanisms:

- **SPF (Sender Policy Framework)**: Allows authorized servers to send emails for your domain.
  - Example SPF DNS record:
  ```
  v=spf1 ip4:your-server-ip include:_spf.google.com ~all
  ```

- **DKIM (DomainKeys Identified Mail)**: Digitally signs outgoing emails to verify authenticity.
  - Example DKIM DNS record:
  ```
  v=DKIM1; k=rsa; p=public-key-here
  ```

- **DMARC (Domain-based Message Authentication, Reporting & Conformance)**: Builds on SPF and DKIM to protect your domain from spoofing.
  - Example DMARC DNS record:
  ```
  v=DMARC1; p=none; rua=mailto:dmarc-reports@yourdomain.com
  ```

## 3. Reverse DNS (rDNS)
Set up **reverse DNS** to map your mail server's IP back to your domain. This helps ensure better email deliverability and prevents your emails from being flagged as spam.

## 4. SSL/TLS Encryption
Ensure secure email transmission by enabling **SSL/TLS encryption**:

- Use **Let’s Encrypt** or another SSL certificate provider to generate SSL certificates.
- Ensure your mail server supports SSL/TLS for sending (SMTP).

## 5. Software for Managing Emails and Servers
To implement and manage these protocols, the following software will be used to integrate these technologies into our K8s stack:

**Mail Transfer Agent (MTA)**
- **Postal**: Used for sending transactional emails. It integrates well with Kubernetes and will be deployed in our cluster to handle email delivery for Medusa's backend.

**Email Marketing Tool**
- **Mautic**: Mautic will be used for email marketing. It will be configured to send emails through Postal's SMTP. Mautic will also be deployed on Kubernetes, allowing for seamless scaling as your customer base grows.

**Security and Anti-Spam Tools**
- **SpamAssassin**: Helps identify spam emails and protect your server.
- **ClamAV**: An antivirus tool that can scan email attachments and protect your mail server.

## 6. Monitoring and Logs
Set up tools to monitor your mail server’s health, security, and performance within Kubernetes:

- **Logwatch**: To monitor Postal's email server logs for potential issues.
- **Prometheus** and **Grafana**: Monitor metrics related to Kubernetes pods running Postal and Mautic to ensure reliability and uptime.
- **Fail2ban**: To protect your server against brute-force attacks by blocking repeated failed login attempts.

## 7. Integration with Existing Tech Stack
- **Medusa**: Configure Medusa to use **Postal** as the SMTP server for sending transactional emails.
- **Mautic and Postal Integration**: Configure **Mautic** to send marketing emails via Postal's SMTP. Initially, both transactional and marketing emails will share the same IP, but they will be separated after the initial warm-up period for improved email deliverability.

## 8. DNS Settings
Make sure your DNS is configured correctly for email delivery:

- **SPF, DKIM, and DMARC** records for authentication.
- **A record** pointing to your mail server.
- **MX records** that specify where emails for your domain should be delivered (e.g., `mail.yourdomain.com`).

## 9. Warming Up IP Address
Initially, all emails (both **transactional** and **marketing**) will be sent through a single IP address, which will be **warmed up** by:

1. Sending **low volumes** of emails at first and gradually increasing.
2. Encouraging **positive engagement** (e.g., opening emails, clicking links).
3. Avoiding actions that may trigger spam flags (e.g., consistent sending, ensuring email quality).

Once the IP reputation is established:
- We will **add a second IP**: The original, warmed-up IP will be dedicated to **Mautic** for marketing emails, and the new IP will be used by **Postal** for transactional emails.

## 10. Automation Tools for Mail Server Maintenance
- **Certbot**: For automating SSL certificate renewals from Let’s Encrypt.
- **Ansible** or **Helm**: To manage Kubernetes deployments and updates of Postal and Mautic easily within your K8s cluster.

## Summary of Email Server Usage
- **Google Workspace**: Direct customer support and fast communication.
- **Postal**: Transactional emails (e.g., order confirmations, password resets).
- **Mautic**: Email marketing campaigns (connected to Postal SMTP for sending).
- **Kubernetes Deployment**: All email services will be deployed within a **Kubernetes cluster** to ensure scalability, high availability, and streamlined management.
