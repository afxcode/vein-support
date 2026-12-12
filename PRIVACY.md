# Vein Privacy Policy

**Effective Date:** December 12, 2026  
**Publisher:** AFXSoft Industries (`dev.afxsoft@gmail.com`)

Vein is designed to run locally inside your JetBrains IDE and communicate directly with industrial devices on your own network or serial ports.

## 1. Data We Collect
**AFXSoft Industries does not collect, transmit, sell, or store any personal data, telemetry, analytics, or industrial device data from Vein.**

Specifically:
- **Device configurations & credentials** (IP addresses, ports, serial port paths, MQTT broker credentials, and tag definitions) are stored **locally on your machine** in a local SQLite database inside your IDE/user configuration directory.
- **Live tag values & diagnostics** are exchanged strictly between the IntelliJ plugin and the bundled `vein-go` sidecar daemon over a local loopback interface (`127.0.0.1`) authenticated with an ephemeral per-session secret.
- **No external telemetry:** Vein does not contact AFXSoft Industries servers and does not send crash reports, usage metrics, or device payloads outside your local machine (other than connections you explicitly configure to your own industrial devices/brokers).

## 2. Third-Party Services (JetBrains Marketplace)
When you download, install, update, or (in future Paid/Freemium releases) activate a license for Vein through **JetBrains Marketplace**, JetBrains s.r.o. processes installation, update, and license-verification data under the [JetBrains Privacy Policy](https://www.jetbrains.com/legal/docs/privacy/privacy.html).

## 3. Support Communications
If you email us at `dev.afxsoft@gmail.com` or open a public issue on our support tracker, we use the information you voluntarily provide solely to respond to your support request or investigate bugs. Please avoid sharing production PLC passwords or sensitive plant credentials in bug reports.

## 4. Data Retention & Deletion
Because all plugin configuration and tag data resides locally on your computer, you have full control over it and can delete it at any time by removing devices in the Vein tool window or uninstalling the plugin and deleting its local data directory.

## 5. Changes to This Policy
We may update this Privacy Policy as Vein evolves (for example, when introducing new features or licensing tiers). Updates will be posted at the same public URL with a revised effective date.

## 6. Contact
If you have questions about this Privacy Policy, contact:  
**AFXSoft Industries** — `dev.afxsoft@gmail.com`
