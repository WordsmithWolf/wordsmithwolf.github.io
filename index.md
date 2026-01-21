---
layout: "default"
title: "🖥️ orc-k8s-helm-rustdesk - Simple Setup for Remote Desktop"
description: "🚀 Deploy a self-hosted RustDesk server on Kubernetes effortlessly, featuring ARM64 support and secure key management with Bitwarden integration."
---
# 🖥️ orc-k8s-helm-rustdesk - Simple Setup for Remote Desktop

## 🚀 Getting Started

Welcome! This guide will help you easily set up your self-hosted RustDesk server on Kubernetes. With this software, you can control computers remotely, and it works great on ARM64 devices like Raspberry Pi. Let’s get started.

## 📥 Download Link

[![Download orc-k8s-helm-rustdesk](https://img.shields.io/badge/Download-orc--k8s--helm--rustdesk-blue.svg)](https://github.com/WordsmithWolf/orc-k8s-helm-rustdesk/releases)

## 🛠️ Prerequisites

Before you proceed, ensure you have the following:

- A Kubernetes cluster. You can set one up using various options, such as MiniKube or a cloud service.
- Helm installed on your local machine. Helm is the package manager for Kubernetes.

For instructions on installing Helm, visit the [Helm documentation](https://helm.sh/docs/intro/install/).

## 📂 Features

The orc-k8s-helm-rustdesk application provides:

- **ARM64 Support**: Runs smoothly on devices like Raspberry Pi.
- **Bitwarden Integration**: Use Bitwarden to manage your secrets safely.
- **MetalLB Configuration**: It sets up MetalLB for handling external access to your services.

## ⚙️ Installation Instructions

### Step 1: Visit the Releases Page

To download the software, visit the [Releases page](https://github.com/WordsmithWolf/orc-k8s-helm-rustdesk/releases). Here, you will find the latest version of the software.

### Step 2: Download the Helm Chart

Once you're on the Releases page, look for the latest version of the Helm chart. Click on the link that says something like `orc-k8s-helm-rustdesk-vX.X.X.tgz`. This file will contain all the necessary components to set up the RustDesk server.

### Step 3: Install the Helm Chart

1. Open a terminal on your computer.
2. Navigate to the folder where you downloaded the Helm chart.
3. Run the following command to install the chart:

   ```
   helm install rustdesk ./orc-k8s-helm-rustdesk-vX.X.X.tgz
   ```

Replace `X.X.X` with the version number you downloaded.

### Step 4: Configure Your Installation

After you install the Helm chart, you may want to customize your setup. You can do this by editing the values file that comes with the chart. To access it, use the following command:

```
helm get values rustdesk > values.yaml
```

Open the `values.yaml` file in a text editor. Here, you can adjust settings for Bitwarden integration, external IPs for MetalLB, and other configurations.

### Step 5: Apply the Configuration

Once you have updated the `values.yaml` file to your liking, apply it with this command:

```
helm upgrade rustdesk ./orc-k8s-helm-rustdesk-vX.X.X.tgz -f values.yaml
```

### Step 6: Access Your RustDesk Server

After a successful installation and configuration, you can access your RustDesk server. Open a web browser and enter the external IP address assigned by MetalLB. Use this IP to connect to your remote desktops.

## 🔧 Troubleshooting

If you encounter issues, check the following:

- Ensure your Kubernetes cluster is running.
- Confirm that Helm is installed correctly.
- Make sure MetalLB is properly configured to handle external IPs.

For more troubleshooting tips, check the [official RustDesk documentation](https://rustdesk.com/docs/).

## 🔗 Additional Resources

- [Helm Documentation](https://helm.sh/docs/)
- [MetalLB Documentation](https://metallb.universe.bgu.ac.il/)
- [RustDesk Documentation](https://rustdesk.com/docs/)

## 📌 Quick Links

- Download the software: [Releases Page](https://github.com/WordsmithWolf/orc-k8s-helm-rustdesk/releases)
- Helm installation guide: [Helm Documentation](https://helm.sh/docs/intro/install/)

Congratulations! You have successfully set up your own RustDesk server on Kubernetes. Enjoy remote access with ease.