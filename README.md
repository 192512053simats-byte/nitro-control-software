# NITRO Machine Control V5.1

AI predictive maintenance and digital twin student project.

## Hosted preview
Import this repository into Vercel (Other framework, root `./`, output `web`, no build or install command). The standalone dashboard supports demo, compatible HTTPS Web Bluetooth browsers, browser-local IndexedDB and graphs-only reports. NVIDIA diagnostics are disabled in demo and in the hosted preview.

## Local Wi-Fi operation
Use the full NITRO V5.1 local distribution from the project developer. This repository currently contains the hosted frontend only. Connect the laptop and ESP32 to the same trusted 2.4 GHz router (disable client isolation on that network), upload the matching firmware and configure Wi-Fi credentials and device access key locally. Start the Python gateway and open `http://localhost:8765`. Use the connection dialog to provision and connect to the ESP32. Do not forward motor-control ports to the internet. Use a physical power disconnect; software stop is not safety-rated. Test with the motor disconnected before physical operation.

The local distribution also contains the NVIDIA diagnostic council and AI PDF reports. Never commit `.env` or API keys. Vercel cannot directly reach a private router LAN; the router alone does not make the public site a Wi-Fi gateway. Browser histories are isolated by origin.
