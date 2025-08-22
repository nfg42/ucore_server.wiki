# Contributing

Thank you for your interest in contributing to **ucore_server**!

---

## 🛠 How to Contribute

1. **Fork the repo**  
   - Create a new branch for your work

2. **Add your changes**  
   - Documentation (wiki, README, comments)
   - Ansible roles/playbooks
   - Podman Quadlet examples
   - Bugfixes or improvements

3. **Commit & PR**  
   - Write clear commit messages
   - Open a Pull Request against `main`

---

## 📋 Guidelines

- Keep configs modular (per-host vars in `host_vars/`)
- Prefer **systemd timers** over cron jobs
- Document assumptions in code & wiki
- Ensure roles are **idempotent** in Ansible
- Test storage changes carefully

---

## 🐛 Reporting Issues

- Use GitHub Issues
- Include hardware, and logs if possible
- Suggest improvements with examples

---

### 💡 Suggesting Features

- Open an issue and use the **enhancement** label.
- Explain the use case (what problem this solves).
- If you know of similar tools or prior art, include links for context.

---

Happy hacking 🚀
