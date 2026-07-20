# AWS Two-Tier PrestaShop Deployment

## Overview

This project demonstrates the deployment of a **two-tier PrestaShop application** on AWS using **two Ubuntu EC2 instances**. The architecture separates the web server from the database server, improving scalability, security, and maintainability.

## Architecture

- **Web Server (EC2 1)**
  - Ubuntu Server
  - Apache2
  - PHP 8.3
  - PrestaShop 8.2.1

- **Database Server (EC2 2)**
  - Ubuntu Server
  - MySQL Community Server 8.4

## Technologies Used

- AWS EC2
- Ubuntu 24.04 LTS
- Apache2
- PHP 8.3
- MySQL Community Server 8.4
- PrestaShop 8.2.1
- Linux CLI

## Project Workflow

1. Launch two Ubuntu EC2 instances.
2. Configure the web server and install Apache and PHP.
3. Configure the database server and install MySQL.
4. Secure the MySQL installation.
5. Create the PrestaShop database and user.
6. Configure the security group to allow MySQL traffic only from the web server.
7. Download and deploy PrestaShop on the web server.
8. Complete the PrestaShop installation through the browser.
9. Verify the Front Office and Back Office.

## Project Outcome

The deployment was completed successfully using a **two-tier architecture**, with the web server communicating securely with a dedicated MySQL database server. The PrestaShop application was fully installed and accessible through both the Front Office and Back Office.

## Skills Demonstrated

- AWS EC2
- Linux Administration
- Apache Web Server
- PHP Configuration
- MySQL Administration
- Security Group Configuration
- Two-Tier Architecture
- Web Application Deployment
- Cloud Infrastructure
---

### 📊 Evidence 

<h3 align="center">In this step, I created my first EC2 instance, which I used as the PrestaShop web server. I confirmed that the instance was running successfully before proceeding with the deployment.
</h3>

<p align="center">
    <img src="image1.png">
</p>

<h3 align="center">In this step, I created my second EC2 instance, which I used as the MySQL database server for PrestaShop. I verified that the instance was running successfully and ready for database installation.
</h3>

<p align="center">
    <img src="image2.png">
</p>

<h3 align="center">In this step, I connected to my EC2 web server using EC2 Instance Connect so I could access the Ubuntu terminal and begin the server configuration.
</h3>

<p align="center">
    <img src="image3.png">
</p>

<h3 align="center">In this step, I updated the Ubuntu server packages to ensure the system was up to date before installing the required software for PrestaShop
</h3>

<p align="center">
    <img src="image4.png">
</p>

<h3 align="center">In this step, I verified that the Apache web server was installed and running successfully, confirming that the web server was ready to host the PrestaShop application.
</h3>

<p align="center">
    <img src="image5.png">
</p>

<h3 align="center">In this step, I opened the web server's public IP address in my browser to confirm that Apache was installed and working correctly.

<p align="center">
    <img src="image6.png">
</p>

<h3 align="center">In this step, I connected to my database EC2 instance using EC2 Instance Connect so I could install and configure MySQL.</h3>

<p align="center">
    <img src="image7.png">
</p>

<h3 align="center">In this step, I updated the server and installed the MySQL Community Server, which would be used to store the PrestaShop database.
</h3>

<p align="center">
    <img src="image8.png">
</p>

<h3 align="center">In this step, I started the MySQL service and verified that it was running successfully on the database server.
</h3>

<p align="center">
    <img src="image9.png">
</p>

<h3 align="center">In this step, I secured the MySQL installation by removing unnecessary default settings and applying the recommended security configurations.</h3>

<p align="center">
    <img src="image10.png">
</p>

<h3 align="center">In this step, I created the PrestaShop database, created a database user, granted the required privileges, and applied the changes.</h3>

<p align="center">
    <img src="image11.png">
</p>

<h3 align="center">In this step, I verified that PHP was installed successfully by checking the installed PHP version on the web server.</h3>

<p align="center">
    <img src="image12.png">
</p>

<h3 align="center">In this step, I configured the database server's security group to allow MySQL (port 3306) connections only from the web server's private IP address.</h3>

<p align="center">
    <img src="image13.png">
</p>

<h3 align="center">In this step, I downloaded the PrestaShop installation package, extracted the files, and confirmed that the installation files were available.</h3>

<p align="center">
    <img src="image14.png">
</p>

<h3 align="center">In this step, I moved the PrestaShop files to the web directory, updated the file permissions, and restarted Apache to apply the changes..</h3>

<p align="center">
    <img src="image15.png">
</p>

<h3 align="center">n this step, I accessed the PrestaShop installer through my web browser to begin the application setup and configuration</h3>

<p align="center">
    <img src="image16.png">
</p>

<h3 align="center">In this step, I configured the store information by entering the store name, business category, country, and administrator account details.</h3>

<p align="center">
    <img src="image17.png">
</p>

<h3 align="center">In this step, I selected the store content options by enabling the demo products and installing the recommended PrestaShop modules.</h3>

<p align="center">
    <img src="image18.png">
</p>

<h3 align="center">In this step, I entered the MySQL database details and successfully connected the PrestaShop application to the database server</h3>

<p align="center">
    <img src="image19.png">
</p>

<h3 align="center">In this step, I started the PrestaShop installation and waited while the installer configured the application, installed the database, and set up the store automatically.</h3>

<p align="center">
    <img src="image20.png">
</p>

<h3 align="center">In this step, I completed the PrestaShop installation successfully and confirmed that the online store was ready to access through the Front Office and Back Office.</h3>

<p align="center">
    <img src="image21.png">
</p>

## Conclusion

This project successfully deployed a two-tier PrestaShop application on AWS using two EC2 instances. One instance was configured as the web server running Apache, PHP, and PrestaShop, while the second instance hosted the MySQL database. Through this project, I gained hands-on experience with AWS EC2, Linux server administration, Apache, PHP, MySQL, networking, security group configuration, and deploying a web application in a cloud environment.
## Author

**Idama Victory Othuke**
