On **CentOS Stream 9** (or RHEL 9 derivatives), Ansible is not shipped in the default repos the way it used to be.
Here’s the clean way to set up **Python**, **Ansible Core**, and **Ansible Galaxy** (which comes bundled with Ansible) on a fresh system:

---

## 1. Update the system

```bash
sudo dnf update -y
```

---

## 2. Install Python 3 (and pip)

CentOS 9 already includes Python 3.9 in AppStream.

```bash
sudo dnf install -y python3 python3-pip
```

Check versions:

```bash
python3 --version   # should be 3.9.x on CentOS 9
pip3 --version
```

---

## 3. Enable EPEL (for some dependencies)

```bash
sudo dnf install -y epel-release
```

---

## 4. Install Ansible (via pip – recommended on CentOS 9)

```bash
sudo pip3 install --upgrade pip
sudo pip3 install ansible
```

This gives you the **latest stable Ansible** from PyPI.
Check:

```bash
ansible --version
```

Output should show something like:

```
ansible [core 2.16.x]
  python version = 3.9.x
```

---

## 5. Ansible Galaxy (bundled)

You already have `ansible-galaxy` when Ansible is installed:

```bash
ansible-galaxy --version
```

Example usage (install a collection/role):

```bash
ansible-galaxy collection install community.general
ansible-galaxy role install geerlingguy.docker
```

---

## 6. (Optional) Install from DNF (older, less recommended)

CentOS 9 provides **ansible-core** package via EPEL/CRB. If you want the distro version (might lag behind upstream):

```bash
sudo dnf install -y ansible-core
```

Then check:

```bash
ansible --version
```

⚠️ Note: `ansible-core` is a stripped-down version (no extras). You’ll install collections via `ansible-galaxy`.

---

## 7. Verify everything

```bash
python3 --version
pip3 --version
ansible --version
ansible-galaxy --version
```

---

✅ At this point, CentOS 9 has:

* **Python 3.9**
* **pip3** for Python package installs
* **Ansible (latest if installed via pip)**
* **Ansible Galaxy** CLI tool bundled with Ansible

---

Would you like me to write you a **single bash script** that installs and sets all of these up automatically on CentOS 9?

