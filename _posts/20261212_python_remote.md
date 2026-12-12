---
layout: post
title: "Remote Python Development with VS Code: Develop Locally, Execute Remotely on Linux"
subtitle: "A practical guide to using VS Code Remote - SSH to develop, run, and debug Python applications on a remote Linux server."
tags:
  - Python
  - Visual Studio Code
  - Remote Development
  - Linux
  - SSH
date: 2026-12-12 22:00:00 -0000
categories: python
---

# Remote Python Development with VS Code: Develop Locally, Execute Remotely on Linux

## Introduction

Developing Python applications on a remote Linux server while using a local Windows workstation is a common scenario, especially in enterprise environments.

You may have a powerful Linux server with Python already installed, access to specific libraries, substantial memory, GPUs, or dedicated computing resources. Meanwhile, you may prefer to use the familiar VS Code interface on your local machine.

A common misconception is that you need to install Python locally to develop Python applications with VS Code.

**You don't.**

With the VS Code **Remote - SSH** extension, you can use your local VS Code interface while editing files, executing Python code, and debugging applications directly on a remote Linux machine.

This article explains how to set up this development environment.

## 1. Understand the architecture

VS Code Remote - SSH separates the development interface from the execution environment. The VS Code window runs on your local computer, while a VS Code Server component runs on the remote Linux machine.

### Local Windows machine

- VS Code graphical interface.
- Keyboard, editor, and user interaction.
- Local display and user experience.

### Remote Linux machine

- VS Code Server and remote extensions.
- Python interpreter and virtual environments.
- Project source code and dependencies.
- Integrated terminal and debugger.
- Application execution.

Communication between the two machines is established through SSH.

The result is a seamless development experience: you edit code through your local VS Code window, but Python execution takes place remotely.

## 2. Install the Remote - SSH extension

On your local machine:

1. Open VS Code.
2. Open the Extensions panel (`Ctrl + Shift + X`).
3. Search for **Remote - SSH**.
4. Install the extension published by Microsoft.

The extension allows VS Code to establish an SSH connection and manage the remote development environment.

## 3. Connect to the remote Linux machine

Press `Ctrl + Shift + P` to open the Command Palette.

Select:

`Remote-SSH: Connect to Host...`

Enter your SSH connection details:

```bash
ssh username@remote-linux-server
```

If your SSH server uses a non-standard port:

```bash
ssh -p 2222 username@remote-linux-server
```

After connecting, VS Code will set up its VS Code Server component in your remote user environment. The first connection may take a little time.

### Simplify connections with SSH config

You can store connection details in your local SSH configuration file, usually `~/.ssh/config`:

```sshconfig
Host my-linux-server
    HostName remote-linux-server
    User username
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

You can then connect using the host alias `my-linux-server` from VS Code or a terminal.

If your environment requires a jump host, SSH config can also support a `ProxyJump` entry:

```sshconfig
Host my-linux-server
    HostName internal-linux-server
    User username
    ProxyJump bastion-user@bastion.example.com
```

Use the hostnames, usernames, and key paths provided by your administrator. Protect your private SSH key and do not commit it to source control.

## 4. Open your remote Python project

Once connected, VS Code is operating in the remote development context.

Select **File → Open Folder** and enter the project directory on the Linux machine, for example:

```text
/home/username/projects/my-python-project
```

Your project files remain on the remote machine. You do not need to download them to your local workstation or synchronize them manually.

Check the remote indicator in the lower-left corner of VS Code to confirm that you are connected to the expected host.

## 5. Select an existing remote Python interpreter

This is particularly important when Python is already installed on the Linux machine, but your remote user does not have a default Python environment.

You do not need to install another Python interpreter just for VS Code.

### Find available interpreters

Open a terminal in the remote VS Code window and run:

```bash
which python
which python3
whereis python3
ls -l /usr/bin/python*
```

You can also check common installation locations or search directories you are permitted to access:

```bash
find /opt /usr/local /home -type f -name python 2>/dev/null
```

For example, you might find:

```text
/opt/python/3.12/bin/python
/home/shared/venvs/my-project/bin/python
```

Check that the interpreter is executable and works:

```bash
/opt/python/3.12/bin/python --version
```

If the interpreter belongs to another user, make sure your account has permission to traverse the parent directories and execute the file. Do not change permissions on a shared environment without checking with its owner or administrator.

### Install the Python extension remotely

The Microsoft Python extension must be available in the **SSH remote environment** for remote Python features.

In the Extensions panel, find the Python extension and install it in the connected SSH environment if VS Code has not already done so.

Then:

1. Press `Ctrl + Shift + P`.
2. Run `Python: Select Interpreter`.
3. Choose **Enter interpreter path...**.
4. Enter or browse to the remote interpreter path.

For example:

```text
/opt/python/3.12/bin/python
```

Or select an existing virtual environment:

```text
/home/shared/venvs/my-project/bin/python
```

Verify the selected interpreter in the remote integrated terminal:

```bash
python --version
python -c "import sys; print(sys.executable)"
```

The executable path should point to the remote Linux machine.

## 6. Make the interpreter selection persistent

You can set a workspace default in `.vscode/settings.json`:

```json
{
    "python.defaultInterpreterPath": "/opt/python/3.12/bin/python"
}
```

This setting provides a default interpreter path for the workspace. If VS Code has already stored an interpreter selection for that workspace, you may need to select the interpreter again using **Python: Select Interpreter**.

Be aware that this path is specific to the remote machine. If other developers use the same repository on different machines or with different Python paths, document the expected environment rather than assuming the path is universal.

## 7. Run and debug Python applications remotely

Once the remote interpreter is selected, you can use the usual VS Code Python workflow:

- Run a Python file.
- Set breakpoints and debug applications.
- Use the integrated terminal.
- Install project dependencies into your virtual environment.
- Run tests.
- Use Git for source-code management.

For example, install dependencies from a project requirements file:

```bash
python -m pip install -r requirements.txt
```

All of these Python commands execute on the remote Linux machine.

This is useful for applications that need substantial computing resources, specialized dependencies, or access to data that should remain on the server.

## 8. Recommended setup for multiple developers

In a shared Linux environment, distinguish between a centrally managed Python installation and each developer's virtual environments.

One possible layout is:

```text
/opt/python/
    3.11/
    3.12/
    3.13/

/home/developer1/
    projects/
    venvs/

/home/developer2/
    projects/
    venvs/
```

An administrator maintains common Python installations under `/opt/python/`. Each developer creates and manages their own virtual environments.

For example:

```bash
/opt/python/3.12/bin/python -m venv ~/venvs/my-project
```

Activate the environment:

```bash
source ~/venvs/my-project/bin/activate
```

Install the project's dependencies:

```bash
python -m pip install -r requirements.txt
```

This approach has several advantages:

- Developers do not need administrator privileges to manage their own Python packages.
- Different projects can use different dependency versions.
- One developer's package upgrades do not affect another developer.
- The common Python installation can be centrally maintained.

Avoid sharing a writable virtual environment between multiple developers. Concurrent package installations or upgrades can cause conflicts and unpredictable behavior.

## 9. A few practical considerations

- **SSH access:** Your local machine must be able to reach the remote SSH service, directly or through an approved VPN or jump host.
- **Remote permissions:** Your account needs access to the project directory, interpreter, and virtual environment.
- **Extensions:** Some extensions run locally and others remotely. Check the extension's location in the VS Code Extensions panel.
- **Long-running jobs:** Remote execution keeps computation on the server, but an SSH or VS Code session is not necessarily a job scheduler. For important long-running workloads, use an approved process manager or job scheduler.
- **Network performance:** Editing and terminal interaction depend on the SSH connection. Large file operations may be affected by network latency.

## Conclusion

VS Code Remote - SSH provides a practical solution for remote Python development.

You can keep your preferred development interface on Windows while using the Python interpreter, dependencies, source code, and computing resources available on a remote Linux server.

The key concept is simple:

**VS Code runs locally as an interface, but Python runs remotely as an execution environment.**

You do not need to install Python twice, synchronize source code manually, or use a remote desktop. With a standard SSH connection and the correct remote interpreter configuration, you can build a productive development environment.
