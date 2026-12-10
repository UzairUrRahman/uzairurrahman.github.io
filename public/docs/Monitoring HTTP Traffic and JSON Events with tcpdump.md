# Monitoring HTTP Traffic and JSON Events with tcpdump

## Command

```bash
sudo tcpdump -A -s 0 'tcp port 80 or tcp port 5006' | grep -A 30 '"event":'
```

## Purpose

Captures network traffic on TCP ports **80 and 5006**, displays readable packet contents, and filters output to show JSON event fields with the following 30 lines.

## Command Breakdown

| Option | Description |
|---|---|
| `sudo` | Runs with administrator privileges. |
| `tcpdump` | Captures network packets. |
| `-A` | Displays packet contents as readable ASCII text. |
| `-s 0` | Captures the full packet contents. |
| `tcp port 80` | Captures TCP traffic on port 80 (HTTP). |
| `tcp port 5006` | Captures TCP traffic on port 5006. |
| `grep -A 30 '"event":'` | Finds `"event":` and displays the next 30 lines. |

## Common Use Cases

- Debugging HTTP communication between applications.
- Monitoring JSON event messages.
- Inspecting application requests and responses.
- Troubleshooting webhooks and integrations.

## Important Notes

- HTTPS traffic (usually port 443) is encrypted and its actual payload cannot be read using `-A`.
- Captured traffic may contain sensitive information, including API keys, tokens, cookies, and user data.
- TCP packets may split application messages, so this command may not display complete JSON events.

**Note:** This is a quick network-debugging technique, not a reliable method for reconstructing complete HTTP requests and responses.