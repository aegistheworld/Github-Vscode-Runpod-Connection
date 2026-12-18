## 1. What we were trying to achieve

The goal had two parts:

1. **Local editing, cloud execution:** Write and edit code inside VS Code on the Mac, but have the files and terminal actually live on the cloud GPU pod.
2. **No Isaac Script Editor and no daily browser terminal:** Stop copying code into Isaac Sim’s built-in Script Editor or manually pasting commands into RunPod’s web terminal.

The desired workflow:

```text
Mac VS Code  →  SSH  →  RunPod Cloud Pod  →  /workspace/cardea-mini  →  GPU / MuJoCo / Isaac Sim
```

---

## 2. Simple mental model

- **RunPod Pod** is a Linux computer in the cloud with a GPU.
- **Container disk (20 GB)** is temporary. It gets wiped when the pod is stopped or recreated.
- **Persistent volume (`/workspace`, 80 GB)** is permanent. Your environments, repositories, and files live here.
- **`sshd`** is the SSH server inside the Linux pod. If it is not running, nobody can SSH into the pod, even if the port exists.
- **Direct TCP SSH** means RunPod maps an external port to internal port `22` inside the pod, for example:

```text
213.173.106.12:29333  →  :22
```

- **VS Code Remote-SSH** is an extension that logs into the remote Linux machine over SSH and runs VS Code’s server there.
- **`~/.ssh/config`** is a shortcut file on the Mac that lets you type `runpod` instead of the full IP, port, and key command every time.

---

## 3. Starting state

Before this setup:

- The pod was running on RunPod.
- The Mac had an SSH key pair already generated for GitHub.
- VS Code was installed on the Mac.
- `/workspace` already contained:
  - `env_isaacsim6`
  - `env_gr00t`
  - `repos`
  - `local_exts`
  - `nvidia_egl_icd.json`
  - `start_stream.sh`
- The `Cardea-mini` repository existed on GitHub under `aegistheworld`.

---

## 4. Step 1 — Add the Mac public key to RunPod

On the RunPod pod page, the Connect tab showed:

```text
SSH key not configured
```

We copied the Mac public key:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICkGji95IAtZDdnTk9hYhpVpZM0tXllO+BlxGVTZ8nuO jhtradegroupltd@gmail.com
```

Then in RunPod:

1. Opened the pod **Connect** tab.
2. Title: `MacBook`.
3. Pasted the public key.
4. Clicked **Add SSH key**.

Important rule: this is the `.pub` key. The private key `id_ed25519` never leaves the Mac.

---

## 5. Step 2 — Why the first Mac SSH test failed

RunPod showed two SSH options:

1. **RunPod proxy SSH:**

```bash
ssh s4s7oby1jethst-644126b2@ssh.runpod.io -i ~/.ssh/id_ed25519
```

2. **SSH over exposed TCP (Direct TCP):**

```bash
ssh root@213.173.106.12 -p 29333 -i ~/.ssh/id_ed25519
```

The first test tried to connect to the direct TCP address on the Mac:

```bash
ssh -o StrictHostKeyChecking=accept-new root@213.173.106.12 -p 29333
```

Result:

```text
Connection refused
```

### Why it failed

The pod was running, and RunPod’s port forwarding existed, but `sshd` inside the container was not running on port `22`.

In other words:

- The external door was open.
- Nobody was standing inside the room listening.

This was not a key problem and not an IP problem. It was a missing SSH daemon problem.

---

## 6. Step 3 — Start `sshd` inside the pod using RunPod Web Terminal

We opened the browser-based RunPod Web Terminal and ran one block:

```bash
mkdir -p /run/sshd && chmod 755 /run/sshd && mkdir -p /root/.ssh && chmod 700 /root/.ssh && echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICkGji95IAtZDdnTk9hYhpVpZM0tXllO+BlxGVTZ8nuO jhtradegroupltd@gmail.com' > /root/.ssh/authorized_keys && chmod 600 /root/.ssh/authorized_keys && ssh-keygen -A && (service ssh start || /usr/sbin/sshd) && ps aux | grep sshd
```

What this did:

1. Created `/run/sshd`, required for SSH privilege separation.
2. Created `/root/.ssh` with correct permissions.
3. Wrote the Mac public key into `/root/.ssh/authorized_keys`.
4. Set `authorized_keys` permissions to `600`.
5. Generated host keys with `ssh-keygen -A`.
6. Started `sshd` with `service ssh start` or `/usr/sbin/sshd`.
7. Checked that `sshd` was running.

The output showed:

```text
* Starting OpenBSD Secure Shell server sshd [ OK ]
root 540 ... sshd: /usr/sbin/sshd [listener] 0 of 10-100 startups
```

Now the pod was listening for SSH connections.

---

## 7. Step 4 — Successful SSH test from the Mac

On the Mac Terminal, we ran:

```bash
ssh -o StrictHostKeyChecking=accept-new -i ~/.ssh/id_ed25519 root@213.173.106.12 -p 29333
```

Result: successful login into the Ubuntu pod, showing the RunPod ASCII banner and:

```text
root@1fbf67f82a1f:/#
```

This proved:

- Direct TCP port mapping works.
- `sshd` is running.
- Mac public key is accepted.
- No password is needed.

---

## 8. Step 5 — Create a Mac SSH shortcut named `runpod`

Instead of typing IP, port, and key path every time, we wrote a host entry into `~/.ssh/config` on the Mac:

```text
Host runpod
    HostName 213.173.106.12
    Port 29333
    User root
    IdentityFile ~/.ssh/id_ed25519
    StrictHostKeyChecking accept-new
```

Permissions were locked:

```bash
chmod 600 ~/.ssh/config
```

After this, the Mac could connect with just:

```bash
ssh runpod
```

This alias is what VS Code uses later.

---

## 9. Step 6 — Install VS Code Remote-SSH and connect

In VS Code on the Mac:

1. Opened Extensions.
2. Searched for `Remote - SSH`.
3. Installed the extension by **Microsoft**.
4. Pressed `Cmd + Shift + P`.
5. Selected **Remote-SSH: Connect to Host...**
6. Clicked **`runpod`**.
7. Chose **Linux** if prompted.
8. Clicked **Continue** on host trust prompt.

The bottom-left status bar changed to:

```text
SSH: runpod
```

This is the confirmation that VS Code is running inside the cloud pod, not on the Mac.

---

## 10. Step 7 — Open `/workspace` and verify the terminal is on the pod

We opened the remote folder `/workspace` through VS Code.

The Explorer showed:

- `.cache`
- `env_gr00t`
- `env_isaacsim6`
- `repos`
- `local_exts`
- `nvidia_egl_icd.json`
- `start_stream.sh`

We opened the integrated VS Code terminal and verified:

```bash
pwd && hostname
```

Output:

```text
/workspace
1fbf67f82a1f
```

This proved that the terminal is on the cloud pod, not on the Mac.

Important lesson: always check the prompt path before running a command. The terminal can be at `/` or `/workspace`, while the Explorer is showing another folder.

A common mistake was:

```text
root@1fbf67f82a1f:/#
```

when we expected to be inside `/workspace/cardea-mini`. Fix:

```bash
cd /workspace/cardea-mini
```

---

## 11. Step 8 — Give the pod its own SSH key for GitHub

The Mac already had GitHub SSH access. The pod also needs its own access so Git push and Git pull can run from the pod terminal inside VS Code.

Inside the pod terminal:

```bash
ssh-keygen -t ed25519 -C "runpod-cardea" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub
```

The printed public key was added to the same GitHub account under **SSH and GPG keys**, with a separate title such as `RunPod Cardea`.

Then we added GitHub host keys inside the pod:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh && ssh-keyscan -t rsa,ecdsa,ed25519 github.com 2>/dev/null >> ~/.ssh/known_hosts && chmod 600 ~/.ssh/known_hosts && ssh -T git@github.com
```

Output:

```text
Hi aegistheworld! You've successfully authenticated, but GitHub does not provide shell access.
```

This proved the pod can access GitHub over SSH without passwords.

---

## 12. Step 9 — Clone the repository into `/workspace` on the pod

Inside the pod terminal:

```bash
git config --global user.name "aegistheworld" && git config --global user.email "jhtradegroupltd@gmail.com" && cd /workspace && git clone git@github.com:aegistheworld/Cardea-mini-learning-state-dependent-trust-in-an-imagined-future.git cardea-mini && cd cardea-mini && git checkout aegistheworld-building_stage && git status
```

This created:

```text
/workspace/cardea-mini
```

and checked out the correct branch:

```text
aegistheworld-building_stage
```

Then, in VS Code, we reopened the workspace root at:

```text
/workspace/cardea-mini
```

The Explorer title became:

```text
cardea-mini [SSH: runpod]
```

The bottom-left branch indicator showed:

```text
aegistheworld-building_stage
```

At this point, Goal 1 was complete:

- VS Code runs on the Mac.
- Files are on the cloud pod under `/workspace/cardea-mini`.
- Terminal runs on the cloud pod.
- Git push and pull work from the pod.
- No Isaac Script Editor is needed.

---

## 13. What broke while doing this, why, and how it was fixed

| Problem | Exact symptom | Root cause | Fix |
|---|---|---|---|
| SSH connection refused | `Connection refused` | `sshd` was not running inside the pod | Started `sshd` via RunPod Web Terminal |
| Terminal in wrong directory | Prompt showed `:/#` while Explorer showed `cardea-mini` | VS Code terminal does not automatically follow Explorer folder changes | Ran `cd /workspace/cardea-mini` |
| VS Code disconnect after pod restart | Remote window closed | Stopping a pod stops the container and kills the VS Code server process | Reconnect after the pod boots; later automate SSH boot |
| Proxy SSH failed | `container not found` | Old RunPod proxy address pointed to old container ID | Ignored proxy SSH; used Direct TCP |
| Proxy SSH rejected VS Code | `Your SSH client doesn't support PTY` | `ssh.runpod.io` proxy is for terminal sessions, not VS Code Remote-SSH PTY sessions | Stayed on Direct TCP IP + port |
| RunPod API attempts failed | DNS error, GraphQL `BAD_REQUEST`, REST `401 Unauthorized` | Deprecated endpoint, malformed shell quoting, expired API key | Abandoned API loop; used the reliable manual IP/port update method |

---

## 14. Limitations and important facts

1. **RunPod rotates the external Direct TCP IP/port on Stop/Start.**  
   The internal port is always `22`, but the external mapped port changes. Example: `29333` became `47214`, then `47088`, then `12249`, then `34682`.

2. **`ssh.runpod.io` proxy is not suitable for VS Code Remote-SSH.**  
   It works as a basic terminal proxy in some cases, but fails with `Your SSH client doesn't support PTY` for VS Code Remote-SSH, and proxy container IDs can go stale.

3. **The 20 GB container disk resets on restart.**  
   Anything in `/root`, `/etc`, or the default container filesystem is temporary. `/workspace` is the persistent 80 GB volume.

4. **VS Code Remote-SSH needs `sshd` running inside the pod.**  
   Port forwarding alone is not enough. If `sshd` is off, the connection is refused.

5. **SSH key permissions matter.**  
   SSH is strict. If `/root/.ssh` is world-writable (`777`), `sshd` will ignore `authorized_keys` and ask for a password instead. This became an important bug later during auto-start.

6. **The pod also needs its own GitHub SSH key.**  
   The Mac key is for Mac → GitHub and Mac → Pod. The pod’s key is for Pod → GitHub.

---

## 15. Final verified state for File 2

- [x] Mac public key added to RunPod.
- [x] `sshd` started inside the pod.
- [x] Direct TCP SSH from Mac to pod works.
- [x] Mac `~/.ssh/config` contains `Host runpod`.
- [x] VS Code Remote-SSH installed.
- [x] VS Code connected with bottom-left `SSH: runpod`.
- [x] `/workspace` opened.
- [x] VS Code terminal verified on the pod (`pwd && hostname`).
- [x] Pod has its own GitHub SSH key.
- [x] Repository cloned to `/workspace/cardea-mini`.
- [x] Correct branch checked out: `aegistheworld-building_stage`.
- [x] VS Code root set to `/workspace/cardea-mini`.

**End of File 2.**
