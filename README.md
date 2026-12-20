# MailPossible

Email triage for Windows and Linux, as a desktop app or a web server in a container. A language
model you choose reads new mail and decides what to do with it; rules you write decide first, and
anything it is unsure about waits for you.

- Watches IMAP, Gmail and Outlook accounts, and Gmail and Outlook mailboxes connected through Maton (the recommended way) or Nylas.
- Sorts each message: archive, move to a folder, mark as spam, delete or keep, with a category,
  an urgency and a short summary.
- Uses a model on a server you name (Ollama, or anything with an OpenAI-compatible API), or one it
  runs on this computer. Nothing is sent anywhere you did not choose.
- Scores spam and phishing before the model sees a message.
- Runs your rules before and after the model, to decide outright, adjust its decision, or add
  actions such as starring, labelling, forwarding or notifying you.
- Learns which senders you trust, block or always review.
- Puts uncertain decisions in a review queue, and keeps a history of everything it did.
- Notifies you by email, webhook, Pushbullet, PagerDuty, OpsGenie, Twilio SMS or MQTT.
- Lets an AI agent work with your mail settings over MCP, if you allow it.

## Download

Download the [latest release](https://github.com/DevPossible/MailPossible/releases/latest).

| System | File |
| --- | --- |
| Windows 10 and 11, x64 | `MailPossible-Windows-x64.msi` |
| Debian 13, Ubuntu 24.04 or newer | `MailPossible-Debian-amd64.deb` |
| Fedora | `MailPossible-Fedora-x86_64.rpm` |

Check a download against `SHA256SUMS`. The desktop app tells you when a newer version is out.

## Container

The [Docker Hub image](https://hub.docker.com/r/devpossible/mailpossible) runs on Linux amd64.
Replace `latest` below with a published version from its
[tags](https://hub.docker.com/r/devpossible/mailpossible/tags) to pin that release.

**Docker Desktop:** search for `devpossible/mailpossible` and select **Run**. Docker Desktop does not
fill in the port or the volume, so open **Optional settings** and set **Host port** `8443` and a
volume with host path `mailpossible-data` and container path `/app/data`. The setup code is in the
container's **Logs** tab.

**Command line:**

```sh
docker run -d --name mailpossible --restart unless-stopped \
  -p 127.0.0.1:8443:8443 -v mailpossible-data:/app/data \
  --add-host host.docker.internal:host-gateway \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/mailpossible:latest
docker logs mailpossible
```

Open <https://localhost:8443>, accept the certificate the server made for itself, and enter the setup
code from the log. To update, pull the new image and replace the container with the same volume;
your accounts, history, settings and models stay in it. The
[user guide](https://github.com/DevPossible/MailPossible/wiki/Installing) has a compose file and
every setting.

AI models can run inside the container: under **Language Models**, **Install and use** downloads
llama.cpp and the recommended models into the volume and runs them on the CPU. Ollama on the same
computer is found at `http://host.docker.internal:11434` without settings.

## AI agents (MCP)

Agent access is off until you set it up in Settings, and can be read-only. Saved passwords and
tokens are never given to an agent.

- Desktop: Settings shows the configuration to add to your agent.
- Container: make a token in Settings and point the agent at `https://<server>:8443/mcp` with it as
  a bearer token. The agent has to trust the server's certificate; to use your own, set
  `MAILPOSSIBLE_TLS_CERT` and `MAILPOSSIBLE_TLS_KEY`.

## Free and licensed

The free edition processes one mail account. A license removes the limit: buy MailPossible once for
every 1.x release, or subscribe to the AIPossible bundle, which always includes new versions.

Connect only accounts you own or are authorized to manage.

## Support

The [user guide](https://github.com/DevPossible/MailPossible/wiki) covers every feature; the **?**
button in the app's title bar opens it. For anything else, email support@devpossible.com. Never send
or post your license key or passwords.

MailPossible is proprietary software; see [LICENSE](LICENSE).
