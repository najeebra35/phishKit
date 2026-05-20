# 🎣 PhishKit v2.0

**Authorized Penetration Testing Phishing Simulator**  
Built-in ngrok support for external tunneling.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey)

> **⚠️ IMPORTANT**: This tool is designed **ONLY** for authorized security assessments, ethical hacking training, and penetration testing with explicit permission from the target organization. Unauthorized use is illegal and unethical.

---

## 👤 Author

**Najeeb Rahman**  
- 🔗 GitHub: [github.com/najeebra35](https://github.com/najeebra35)  
- 🌐 Website: [najeebra35.pythonanywhere.com](https://najeebra35.pythonanywhere.com)

---

## ✨ Features

- ✅ Realistic clones of **Facebook**, **Instagram**, and **Gmail** login pages (2025 modern designs)
- ✅ Built-in **ngrok** integration – get a public HTTPS URL instantly
- ✅ Automatic credential harvesting (email/username + password)
- ✅ Live dashboard with captured credentials (IP, User-Agent, timestamp)
- ✅ Colorful terminal output with animations and rainbow text
- ✅ Redirects victims to the real website after login attempt
- ✅ Lightweight, single‑file Python script
- ✅ Works on Linux, macOS, and Windows

---

## 📦 Installation

### 1. Clone or download the script
```bash
git clone https://github.com/najeebra35/phishkit.git
cd phishkit

Or simply save the provided phishkit.py file.

2. Install ngrok (optional – for external access)
Download from ngrok.com/download

Unzip and place ngrok in your PATH or the same directory as the script.

Authenticate (free account required):

bash
ngrok authtoken YOUR_AUTH_TOKEN
3. No additional Python packages needed
The script uses only the Python standard library (http.server, threading, subprocess, json, socket, etc.).

🚀 Usage
Run the script with Python 3:

bash
python3 phishkit.py
Step‑by‑step walkthrough
Banner & author info – Animated, colorful introduction with your details.

Port selection – Choose HTTP port (default: 8080).

Target selection – Pick one of the three login pages:

text
[1] Facebook
[2] Instagram
[3] Gmail
Tunnel mode – Choose between:

[1] Local only (LAN) – works only on the same network.

[2] ngrok tunnel (Internet) – generates a public URL (requires ngrok installed).

Dashboard – Displays the public/local URL and waits for victims.
Once a victim submits credentials, they are shown live on the terminal and saved in the dashboard.

Dashboard commands
v – View all captured credentials in detail.

r – Refresh the dashboard.

q – Quit and clean up ngrok process.

📸 Screenshots
Terminal banner (with rainbow name)
text
╔══════════════════════════════════════════════════════════════╗
║                     PhishKit v2.0                            ║
║        Authorized Penetration Testing Tool                   ║
║              with ngrok Tunnel Support                       ║
╚══════════════════════════════════════════════════════════════╝

🔐 Developed by:  Najeeb Rahman (rainbow colored)
📧 GitHub     :  https://github.com/najeebra35
🌐 Website    :  https://najeebra35.pythonanywhere.com
Instagram login page (clone)
Logo, “Log into Instagram” heading, username/email field, password field, “Log in” button, “Forgot password?”, “OR” divider, “Log in with Facebook”, signup link, footer links (Meta AI, Threads, etc.)

Gmail login page (clone)
Google logo, “Sign in”, “Use your Google Account”, email/phone field, password field, “Stay signed in” checkbox, “Next” button, help text, language selector.

Credential capture output
text
============================================================
[!] CREDENTIALS CAPTURED!
[!] IP Address: 192.168.1.100
[!] Site: instagram
[!] Username/Email: johndoe@example.com
[!] Password: mysecret123
============================================================
⚖️ Legal Disclaimer
This tool is provided for educational and authorized testing purposes only.
You must have explicit written permission from the owner of the system(s) you are testing.
The author (Najeeb Rahman) and contributors are not responsible for any misuse or damage caused by this software.

By using PhishKit, you agree that you will:

Only test systems you own or have permission to test.

Not use the captured credentials for any malicious purpose.

Comply with all applicable laws (Computer Fraud and Abuse Act, GDPR, etc.).

🛠️ Troubleshooting
Issue	Solution
ngrok: command not found	Install ngrok or use local mode only.
ModuleNotFoundError	No external modules are required – use standard Python 3.
Port already in use	Choose a different port (e.g., 9090).
ngrok tunnel not created	Run ngrok authtoken ... first, or check your internet connection.
Rainbow name shows broken codes	The terminal must support ANSI colors (Linux/macOS default; Windows 10+ with VT support).
📝 Future improvements (planned)
Add more templates (Twitter, LinkedIn, Microsoft 365).

Save captured credentials to a JSON/CSV file.

Multi‑threaded dashboard with real‑time updates.

Docker support for easy deployment.

📄 License
This project is licensed under the MIT License – see the LICENSE file for details.

🙏 Acknowledgments
Instagram, Facebook, and Gmail designs are property of their respective owners.

ngrok for providing easy tunneling.

The open‑source community for inspiration.

Made with ❤️ by Najeeb Rahman
For ethical security research only.

text

You can save this as `README.md` in the same folder as your script. It will look great on GitHub, with proper formatting, badges, and clear sections.
