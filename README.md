# SABA-MD 🤎

A personalized multi-user WhatsApp bot adapted from [ARSLAN_MDX](https://github.com/ArslanTech-dev/ARSLAN_MDX), dedicated to Saba — Arslan's Browny. The project includes a pairing portal, plugin commands, and a Saba-themed chat agent.

## Run locally

Requirements: Node.js 20 or newer.

```bash
git clone https://github.com/ArslanTech-dev/SABA-MD.git
cd SABA-MD
npm install --legacy-peer-deps
cp .env.example .env
```

Edit `.env` and set `OWNER_NUMBER` to your WhatsApp number without `+`. Add numbers allowed to use owner-only commands to `SUPER_OWNERS`, separated by commas. Keep API keys and session data private.

```bash
npm start
```

Open the server address shown in the logs to pair a WhatsApp session. The default port is `3000`; set `PORT` or `DATA_DIR` in `.env` to customize the server and persistent storage.

## Safety and privacy

- Never commit `.env`, WhatsApp session files, or API keys.
- Use only accounts you control and follow WhatsApp's Terms of Service.
- This project is not affiliated with or endorsed by WhatsApp or Meta.

## Credits and license

SABA-MD is adapted from ARSLAN_MDX. See [LICENSE](LICENSE) for the project's MIT license.
