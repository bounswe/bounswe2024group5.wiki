# System Manual for Quizzard: An English Learning Application

---

## Overview

This manual provides instructions for deploying and running the **Quizzard** application. It covers local deployment for development, cloud deployment for production, and platform-specific deployment for mobile and web applications.

---

## Build and Deploy Instructions

### Local Deployment

1. **Install Prerequisites**  
   - Ensure Git, Docker, and Docker Compose are installed on your machine.

2. **Clone the Repository**  
   ```bash
   git clone https://github.com/bounswe/bounswe2024group5.git
   cd bounswe2024group5
   ```

3. **Build and Run the Application**
   ```bash
   docker-compose up --build
   ```

4. Access the Application
Open a web browser and navigate to: `http://localhost/`

### Cloud Deployment

1. Set Up a Virtual Machine
   * Create a virtual machine on your preferred cloud provider. Ensure:
      * It has a public IP address.
      * HTTP port 80 is open in the firewall settings.
2. Connect to the VM
   * Use SSH to access the VM. Install Git, Docker, and Docker Compose if not already installed.
3. Clone the Repository
   ```bash
   git clone https://github.com/bounswe/bounswe2024group5.git
   cd bounswe2024group5
   ```
4. Configure the Frontend
   * Update the IP address in frontend/src/App.tsx to the public IP address of your VM.
5. Build and Deploy the Application
   ```bash
   docker-compose up --build
   ```
6. Access the Application
   * Open a web browser and navigate to: `http://<VM-IP>/`

### Local Deployment for Mobile

1. Install Dependencies
   ```bash
   npm install
   npm install expo
   npm update
   ```

2. Start the App
   ```bash
   npm start
   ```

3. Run on a Device or Emulator
   * Use the Expo Go app or connect your emulator to preview the application.

### Local Deployment for Web

1. Install Dependencies
   ```bash
   pnpm i
   ```

2. Start the App
   ```bash
   pnpm run dev
   ```

3. Access the Application
   * Open your browser and navigate to the provided local development URL.

--- 

## Additional Notes

* Error Handling:
   * If any errors occur during deployment, ensure all dependencies are correctly installed and the environment variables are properly configured.
* Environment Configuration:
   * For production, ensure sensitive data like API keys are set in a secure `.env` file.
* Scaling:
   * Use orchestration tools like Kubernetes for scaling the application in a production environment.
* Troubleshooting:
   * Check Docker logs with `docker-compose logs` for debugging runtime errors.
