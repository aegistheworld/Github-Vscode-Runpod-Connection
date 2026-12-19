## 1. The two real problems we had to solve

After File 2, VS Code could connect to the pod and run code on the GPU. But a new problem appeared:

When a RunPod pod is **Stopped** and **Started** again:

1. The **20 GB container disk** is reset.
   - `/root/.ssh`
   - `/etc/ssl/certs/ca-certificates.crt`
   - running processes like `sshd`
   - VS Code server files under `/root/.vscode-server`
   all disappear or reset.

2. The **external Direct TCP IP and port** can change.
   - Internal SSH port is always `22`.
   - External mapped port changes every restart.
   - Examples from this setup: `29333`, `47214`, `47088`, `12249`, `34682`.

3. The **80 GB `/workspace` volume is permanent**.
   - `env_isaacsim6`
   - `env_gr00t`
   - `repos`
   - `cardea-mini`
   - `start_stream.sh`
   - `.ssh_pod`
   - `bootstrap_pod.sh`
   - `entry.sh`
   all survive.

**The goal of File 3:**

> Start the pod → SSH comes back automatically → update Mac shortcut with the new IP/port → connect VS Code → continue work exactly where we left off. No reinstall, no manual key setup, no browser terminal bootstrap, no lost progress.

---

## 2. Simple mental model

Think of the pod as a hotel room:

- The **room** (20 GB container disk) is cleaned and reset when you leave and come back.
- Your **luggage locker** (`/workspace`, 80 GB) stays locked and untouched.
- On every return, you need to put three things back into the room:
  1. your door key (`authorized_keys`)
  2. the lockbox (`sshd` running)
  3. the security certificates (`ca-certificates`)
- A small script stored in the permanent locker restores all three automatically.
- The hotel’s outside address (public IP + port) can also change each time, so the Mac needs a one-line update with the new address.

---

## 3. First attempt — save keys and write `bootstrap_pod.sh`

We first copied the pod’s SSH folder to `/workspace`:

```bash
mkdir -p /workspace/.ssh_pod && cp -a /root/.ssh/. /workspace/.ssh_pod/
```

Then we created `/workspace/bootstrap_pod.sh`:

```bash
#!/bin/bash
[ ! -f /etc/ssl/certs/ca-certificates.crt ] && apt-get update && apt-get install -y ca-certificates
mkdir -p /run/sshd /root/.ssh && chmod 755 /run/sshd && chmod 700 /root/.ssh
cp -a /workspace/.ssh_pod/. /root/.ssh/ && chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys /root/.ssh/id_ed25519 2>/dev/null
ssh-keygen -A && (service ssh start || /usr/sbin/sshd)
echo "POD_READY | IP: $(curl -s ifconfig.me) | SSH listening on :22"
```

Permissions:

```bash
chmod +x /workspace/bootstrap_pod.sh
```

When run manually, it printed:

```text
POD_READY | IP: 213.173.106.12 | SSH listening on :22
```

That proved the script worked when run by hand.

---

## 4. Why manual bootstrap was not enough

After stopping and starting the pod, we had to open the RunPod Web Terminal and manually run:

```bash
bash /workspace/bootstrap_pod.sh
```

That was annoying and repetitive.

We wanted the pod to do this automatically on every boot.

---

## 5. What we checked next — how RunPod boots the container

Inside the pod terminal, we ran:

```bash
tr '\0' ' ' < /proc/1/cmdline; echo; ps -ef | head -n 15
```

The output showed:

```text
/sbin/docker-init -- /usr/bin/tini -s -g -- /opt/runpod/nvidia-init /start.sh
```

So the container’s default boot script is:

```text
/start.sh
```

We then inspected `/start.sh`:

```bash
cat /start.sh
```

Important findings from `/start.sh`:

1. It starts **nginx**.
2. It runs `/pre-start.sh` if it exists.
3. It runs SSH setup **only if** the `PUBLIC_KEY` environment variable is set.
4. It starts **Jupyter Lab**.
5. It exports environment variables.
6. It runs `/post-start.sh` if it exists.
7. It ends with:

```bash
sleep infinity
```

The critical part was:

```bash
if [[ $PUBLIC_KEY ]]; then
    ...
    service ssh start
else
    echo "PUBLIC_KEY is not set; sshd was not started and port 22 stays closed."
fi
```

That explained everything:

- Our pod did not rely on RunPod’s `PUBLIC_KEY` env variable.
- We used our own SSH key workflow.
- Therefore `/start.sh` did **not** start `sshd`.
- Port `22` stayed closed after every restart until we manually ran `bootstrap_pod.sh`.

---

## 6. The fix — wrapper script `entry.sh`

We wanted to keep RunPod’s normal `/start.sh` behavior (nginx, Jupyter, web terminal), but run our bootstrap first.

So we created `/workspace/entry.sh`:

```bash
#!/bin/bash
bash /workspace/bootstrap_pod.sh
exec /start.sh
```

Made it executable and syntax-checked it:

```bash
chmod +x /workspace/entry.sh && bash -n /workspace/entry.sh && echo ENTRY_OK
```

Meaning:

1. First restore certificates, SSH keys, permissions, and start `sshd`.
2. Then hand over to RunPod’s original `/start.sh` with `exec`.
3. The pod continues booting normally: nginx, Jupyter, web terminal, etc.

---

## 7. Set RunPod Start Command to run `entry.sh`

In RunPod:

1. Opened the pod.
2. Clicked the pencil icon or **Edit Pod**.
3. Opened the **Container** tab.
4. Clicked **`+ Start command`**.
5. Entered:

```text
bash /workspace/entry.sh
```

6. Clicked **Save**.

RunPod showed a warning:

```text
Changing container settings restarts the Pod.
All Pod data will be lost!
```

This warning sounds scary, but here is the exact truth:

- It means the **20 GB container disk** is reset.
- It does **not** mean the 80 GB `/workspace` volume is lost.
- Our environments, repos, scripts, and saved keys are in `/workspace`, so they are safe.

---

## 8. First restart test — SSH came up, but asked for password

After saving the Start Command, the pod restarted.

We updated the Mac SSH shortcut with the new IP and port and tested:

```bash
~/update_runpod.sh 213.173.104.83 47088 && ssh runpod "echo AUTO_SSH_OK"
```

Result:

```text
root@213.173.104.83's password:
```

This was important:

- Asking for a password proved `sshd` **did start automatically** via `entry.sh`.
- But the Mac key was not accepted.

So the next bug was SSH key permissions.

---

## 9. Diagnosing the password prompt — the `777` permission bug

We opened the RunPod Web Terminal and checked permissions and `sshd` settings:

```bash
ls -ld /root /root/.ssh /root/.ssh/authorized_keys; cat /root/.ssh/authorized_keys; sshd -T | grep -E 'permitrootlogin|pubkeyauthentication|authorizedkeysfile|strictmodes'
```

Important output:

```text
drwx------ 1 root root 165 Dec 18 16:18 /root
drwxrwxrwx 1 root root  88 Dec 18 15:49 /root/.ssh
-rw------- 1 root root 107 Dec 18 16:07 /root/.ssh/authorized_keys
```

And `sshd` config:

```text
permitrootlogin without-password
pubkeyauthentication yes
strictmodes yes
authorizedkeysfile .ssh/authorized_keys .ssh/authorized_keys2
```

The public key inside `authorized_keys` was correct.

The problem was:

```text
drwxrwxrwx /root/.ssh
```

That is permission `777` — everyone can write to `/root/.ssh`.

With `StrictModes yes`, `sshd` refuses to trust `authorized_keys` if `.ssh` is writable by group or others. It ignores the key and falls back to asking for a password.

Why did `.ssh` become `777`?

Because `cp -a /workspace/.ssh_pod/. /root/.ssh/` copied permissions from `/workspace/.ssh_pod`, and those permissions were too open. That copy ran after the `chmod 700 /root/.ssh` line, so it overwrote the correct permission.

---

## 10. Permanent permission fix

We fixed permissions in the live pod and in the saved bootstrap script:

```bash
chmod 700 /workspace/.ssh_pod /root/.ssh && chmod 600 /workspace/.ssh_pod/authorized_keys /root/.ssh/authorized_keys && chmod 700 /root && sed -i 's|cp -a /workspace/.ssh_pod/. /root/.ssh/ &&|cp -a /workspace/.ssh_pod/. /root/.ssh/ \&\& chmod 700 /root/.ssh \&\&|' /workspace/bootstrap_pod.sh && service ssh restart && echo PERMS_FIXED
```

Then we tested from the Mac:

```bash
ssh runpod "echo AUTO_SSH_OK && pwd"
```

Output:

```text
AUTO_SSH_OK
/root
```

This proved:

- Passwordless SSH now works.
- The pod starts `sshd` automatically on boot.
- The permission bug is fixed permanently in `bootstrap_pod.sh`.

---

## 11. The Mac-side shortcut updater

Because RunPod changes the external IP and port after every Stop/Start, we created a small Mac script:

```bash
cat << 'EOF' > ~/update_runpod.sh
#!/bin/bash
IP="$1"; PORT="$2"
if [ -z "$IP" ] || [ -z "$PORT" ]; then echo "Usage: ~/update_runpod.sh <IP> <PORT>"; exit 1; fi
cat << CFG > ~/.ssh/config
Host runpod
    HostName $IP
    Port $PORT
    User root
    IdentityFile ~/.ssh/id_ed25519
    StrictHostKeyChecking accept-new
CFG
chmod 600 ~/.ssh/config
ssh-keygen -R "[$IP]:$PORT" >/dev/null 2>&1
echo "Updated runpod -> $IP:$PORT"
EOF
chmod +x ~/update_runpod.sh
```

Now, whenever the pod restarts with a new IP/port, we run:

```bash
~/update_runpod.sh <IP> <PORT>
```

Example:

```bash
~/update_runpod.sh 213.173.104.35 34682
```

It updates `~/.ssh/config` so that `ssh runpod` and VS Code Remote-SSH point to the new address.

---

## 12. Attempts at full zero-touch automation — and why we stopped

We tried to remove even the manual `~/update_runpod.sh` step by using:

1. **`ssh.runpod.io` stable proxy address**
2. **RunPod REST API v1**
3. **RunPod GraphQL API**
4. **RunPod REST API v2**

What happened:

### Attempt A — `ssh.runpod.io` proxy

Command tried:

```bash
ssh -i ~/.ssh/id_ed25519 -o StrictHostKeyChecking=accept-new s4s7oby1jethst-644126b2@ssh.runpod.io
```

Error:

```text
container not found
```

Why:

- The proxy address included an old pod/container ID.
- After restart, the container ID changed.

Then another proxy attempt returned:

```text
Error: Your SSH client doesn't support PTY
```

Why:

- RunPod’s `ssh.runpod.io` proxy does not properly support VS Code Remote-SSH because VS Code needs a PTY session to launch its remote server.
- The proxy is unreliable for this use case.

### Attempt B — old REST endpoint

Command tried:

```bash
curl -sS -H "Authorization: Bearer ..." "https://rest.runpod.io/v1/pods/..."
```

Error:

```text
curl: (6) Could not resolve host: rest.runpod.io
```

Why:

- That endpoint was not resolvable from the Mac.

### Attempt C — GraphQL API

First attempt returned:

```text
{"error":{}}
```

Second attempt with heredoc returned:

```text
{"errors":[{"message":"Invalid request body","extensions":{"code":"BAD_REQUEST"}}]}
```

Why:

- The shell quoting inside the heredoc was broken because single-quoted heredoc prevented variable expansion.
- The GraphQL query also needed exact field names and proper JSON.

### Attempt D — REST API v2

Command tried:

```bash
curl -sS -H "Authorization: Bearer $(cat ~/.config/runpod/api_key)" \
  "https://api.runpod.io/v2/pods/$(cat ~/.config/runpod/pod_id)" \
  | python3 -m json.tool
```

Output:

```json
{
    "detail": "Subject token is invalid or expired",
    "status": 401,
    "title": "Unauthorized"
}
```

Why:

- The saved RunPod API key was invalid or expired.
- Fixing this would require generating a new API key in RunPod and rewriting the API detection script.

### Decision

We stopped the API loop because:

- It was wasting time.
- The manual IP/port update takes 10 seconds.
- The manual method is reliable and already proven.
- A true zero-touch solution would still require a valid RunPod API key and extra maintenance.

**Smart engineering decision:** keep the reliable manual shortcut, not a fragile automation that depends on external API keys and unstable proxy behavior.

---

## 13. Final working architecture

### On the pod side

RunPod container Start Command:

```text
bash /workspace/entry.sh
```

`/workspace/entry.sh`:

```bash
#!/bin/bash
bash /workspace/bootstrap_pod.sh
exec /start.sh
```

`/workspace/bootstrap_pod.sh`:

```bash
#!/bin/bash
[ ! -f /etc/ssl/certs/ca-certificates.crt ] && apt-get update && apt-get install -y ca-certificates
mkdir -p /run/sshd /root/.ssh && chmod 755 /run/sshd && chmod 700 /root/.ssh
cp -a /workspace/.ssh_pod/. /root/.ssh/ && chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys /root/.ssh/id_ed25519 2>/dev/null
ssh-keygen -A && (service ssh start || /usr/sbin/sshd)
echo "POD_READY | IP: $(curl -s ifconfig.me) | SSH listening on :22"
```

What happens automatically on every pod boot:

1. `ca-certificates` is restored if missing.
2. `/root/.ssh` is recreated from `/workspace/.ssh_pod`.
3. Permissions are corrected to `700` and `600`.
4. SSH host keys are generated.
5. `sshd` is started on port `22`.
6. Normal RunPod `/start.sh` runs after that: nginx, Jupyter, web terminal.
7. The pod prints `POD_READY | IP: ...`.

### On the Mac side

Script: `~/update_runpod.sh`

```bash
~/update_runpod.sh <IP> <PORT>
```

It updates `~/.ssh/config` and clears stale host entries.

Then VS Code:

```text
Remote-SSH: Connect to Host... → runpod
```

Open folder:

```text
/workspace/cardea-mini
```

---

## 14. Final exact routine when you want to work

### Step 1 — Start the pod

In RunPod:

1. Click **Start**.
2. Wait until the pod status is **Running**.

### Step 2 — Read the new SSH IP and port

In RunPod pod page:

1. Open **Connect**.
2. Look under **Direct TCP ports**.
3. Find the line ending in **`→ :22`**.
4. Example:

```text
213.173.104.35:34682 → :22
```

The values are:

- **IP:** `213.173.104.35`
- **Port:** `34682`
- Ignore the `:22` on the right; that is the internal port inside the pod.

### Step 3 — Update the Mac shortcut

In Mac Terminal:

```bash
~/update_runpod.sh 213.173.104.35 34682
```

Expected output:

```text
Updated runpod -> 213.173.104.35:34682
```

Optional test:

```bash
ssh runpod "echo AUTO_SSH_OK"
```

Expected:

```text
AUTO_SSH_OK
```

### Step 4 — Connect VS Code

In VS Code on the Mac:

1. Press `Cmd + Shift + P`.
2. Select **Remote-SSH: Connect to Host...**
3. Click **`runpod`**.
4. Wait until bottom-left shows:

```text
SSH: runpod
```

5. Open folder if needed:

```text
/workspace/cardea-mini
```

### Step 5 — Continue work

All code, environments, repos, and data are already there. No reinstall, no clone, no key setup, no bootstrap command.

---

## 15. Routine when you finish work

### Step 1 — Commit and push code from VS Code pod terminal

```bash
git status
git add .
git commit -m "describe what changed"
git push
```

Verify:

```bash
git status
```

Expected:

```text
On branch aegistheworld-building_stage
Your branch is up to date with 'origin/aegistheworld-building_stage'
nothing to commit, working tree clean
```

### Step 2 — Disconnect VS Code

Close the remote VS Code window.

### Step 3 — Stop the pod in RunPod

Click **Stop**, never **Terminate**.

Why:

- **Stop** keeps the `/workspace` volume and stops GPU billing.
- **Terminate** destroys the pod and volume setup.

---

## 16. What broke, why, and how it was fixed

| Problem | Symptom | Root cause | Fix |
|---|---|---|---|
| SSH died after restart | VS Code disconnected; direct SSH refused | Container disk reset removed `sshd` and keys | Saved keys to `/workspace/.ssh_pod` and created `bootstrap_pod.sh` |
| Manual bootstrap needed every time | Had to open RunPod Web Terminal and run script | RunPod `/start.sh` only starts SSH if `PUBLIC_KEY` env var is set | Created `/workspace/entry.sh` and set RunPod Start Command to `bash /workspace/entry.sh` |
| Start Command warning | “All Pod data will be lost!” | Warning refers to the 20 GB container disk | Confirmed `/workspace` 80 GB volume persists; continued safely |
| SSH asked for password after auto-start | `root@... password:` | `/root/.ssh` had `777` permissions from `cp -a`; `StrictModes yes` rejected keys | Added `chmod 700 /root/.ssh` and `chmod 600 authorized_keys` after `cp -a` in `bootstrap_pod.sh` |
| External IP/port changed | VS Code could not connect | RunPod rotates external Direct TCP mapping on Stop/Start | Created `~/update_runpod.sh <IP> <PORT>` on Mac |
| Proxy SSH failed | `container not found` or `PTY` error | Proxy ID stale; `ssh.runpod.io` does not support VS Code Remote-SSH PTY | Used Direct TCP only |
| API auto-detect failed | DNS error / `BAD_REQUEST` / `401 Unauthorized` | Old endpoint, shell quoting error, expired API key | Stopped API loop; used reliable manual 10-second shortcut update |

---

## 17. Limitations and honest lessons

1. **RunPod rotates the external SSH port after every Stop/Start.**  
   Internal port stays `22`, but the external mapped port changes.

2. **Full zero-touch one-click connection is not reliable without a valid RunPod API key.**  
   The API attempts failed because the key was invalid/expired and the proxy does not support VS Code PTY sessions.

3. **The near-automation we built is the smartest reliable solution:**  
   - Pod side is fully automatic.
   - Mac side needs only one command with the new IP/port.

4. **Never Terminate the pod.**  
   Always use Stop. Terminate can destroy the pod setup and volume.

5. **All real work must live in `/workspace`.**  
   Anything in `/root`, `/etc`, `/tmp`, or container-level files is temporary.

6. **Permission `700` for `.ssh` and `600` for keys is mandatory.**  
   SSH will silently ignore keys if permissions are too open.

7. **RunPod’s `entry.sh` + `/start.sh` combination is important.**  
   `entry.sh` runs bootstrap first, then `exec /start.sh`, so nginx, Jupyter, and web terminal still work normally.

8. **Do not run the old `ssh.runpod.io` command again.**  
   It is unreliable for VS Code and wastes time.

9. **VS Code must be connected via `Host runpod` using Direct TCP IP and port.**  
   That is the only verified stable method in this setup.

10. **The web terminal is only a fallback.**  
    With auto-start working, you normally never need to open RunPod Web Terminal again.
`pkill -f "isaacsim.exp.full.streaming"`
`tmux new -s stream '/workspace/start_stream.sh; bash'`

---

## 18. Final verified checklist for File 3

- [x] `/workspace/.ssh_pod` exists on persistent volume.
- [x] `/workspace/bootstrap_pod.sh` exists and has the permission fix.
- [x] `/workspace/entry.sh` exists and is executable.
- [x] RunPod Start Command set to `bash /workspace/entry.sh`.
- [x] Stop → Start test completed.
- [x] `sshd` starts automatically on pod boot.
- [x] SSH permissions fixed permanently (`700` on `.ssh`, `600` on keys).
- [x] Passwordless `ssh runpod` works after updating IP/port.
- [x] `~/update_runpod.sh` exists on Mac.
- [x] VS Code connects via Remote-SSH to `runpod`.
- [x] Folder `/workspace/cardea-mini` opens on the pod.
- [x] All project data and environments survive restart in `/workspace`.
- [x] Final routine documented: Start pod → read `IP:PORT` → `~/update_runpod.sh` → connect VS Code.

**End of File 3.**
