<div align="center">

<img src="media/shiroko-banner.svg" alt="Shiroko Baileys — developer Skyline" width="100%" />

### Baileys distribution, maintained by Skyline

**Shiroko Baileys** is an independently maintained WhatsApp Web API library built on the Baileys ecosystem. It includes a built-in `MessageBuilder`, interactive message helpers, and compatibility work.

[Indonesian](#indonesia) · [English](#english)

</div>

---

## Indonesia

### Instalasi

Paket ini merupakan hasil modifikasi/fork dari proyek upstream, belum tentu sudah diterbitkan ke npm. Dari direktori proyek:

```bash
npm install
```

Untuk menggunakannya dari proyek bot lokal:

```bash
npm install /lokasi/ke/shiroko-baileys
```

Jika nanti sudah dipublikasikan ke npm, nama paketnya adalah `shiroko-baileys`.

### Contoh singkat

```js
import makeWASocket, { useMultiFileAuthState } from 'shiroko-baileys'

const { state, saveCreds } = await useMultiFileAuthState('./auth')
const sock = makeWASocket({ auth: state })
sock.ev.on('creds.update', saveCreds)
```

Lihat dokumentasi di [`docs/id`](docs/id/index.md) dan daftar status fitur eksperimental di [`EXPERIMENTAL.md`](EXPERIMENTAL.md).

### Identitas proyek

- **Nama:** Shiroko Baileys
- **Developer/maintainer:** Skyline
- **Basis:** turunan dari `elaina-baileys` dalam ekosistem Baileys.
- **Atribusi upstream wajib dipertahankan:** `elaina-baileys` oleh RexxHayanasi — https://github.com/rexxzyid/elaina-baileys — `@rexxhayanasidev/elaina-baileys`. Detailnya tercantum di [`LICENSE`](LICENSE) dan [`NOTICE.md`](NOTICE.md).

## English

### Install

This is a modified/forked source tree and may not yet be published to npm. From this directory, install its dependencies with `npm install`. To use it from a local bot project, run `npm install /path/to/shiroko-baileys`. If published later, the package name will be `shiroko-baileys`.

### Quick example

```js
import makeWASocket, { useMultiFileAuthState } from 'shiroko-baileys'

const { state, saveCreds } = await useMultiFileAuthState('./auth')
const sock = makeWASocket({ auth: state })
sock.ev.on('creds.update', saveCreds)
```

See [`docs/en`](docs/en/index.md) and [`EXPERIMENTAL.md`](EXPERIMENTAL.md).

### Credits and disclaimer

Shiroko Baileys is maintained by **Skyline** and is derived from the Baileys ecosystem and `elaina-baileys`. Required upstream attribution is preserved: `elaina-baileys` by RexxHayanasi — https://github.com/rexxzyid/elaina-baileys — `@rexxhayanasidev/elaina-baileys`. See [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).

This is an unofficial WhatsApp Web API library; it is not affiliated with, authorized, maintained, sponsored, or endorsed by WhatsApp or Meta. Use responsibly and follow applicable terms and laws.
## 📦 Installation

```bash
npm i @skylinevoid/shiroko-baileys
npm i qrcode-terminal   # only needed to print the QR code in the terminal
```

Use a recent Node.js LTS release (Node 20 or newer is recommended).

## 🔌 Connect with a QR code

```js
const {
  default: makeWASocket,
  useMultiFileAuthState,
  DisconnectReason,
} = require('@skylinevoid/shiroko-baileys');
const qrcode = require('qrcode-terminal');

async function start() {
  const { state, saveCreds } = await useMultiFileAuthState('./session');
  const sock = makeWASocket({ auth: state });

  sock.ev.on('creds.update', saveCreds);

  sock.ev.on('connection.update', ({ connection, lastDisconnect, qr }) => {
    if (qr) qrcode.generate(qr, { small: true });

    if (connection === 'open') console.log('Connected to WhatsApp');

    if (connection === 'close') {
      const code = lastDisconnect?.error?.output?.statusCode;
      if (code !== DisconnectReason.loggedOut) start(); // reconnect
      else console.log('Logged out. Delete ./session and connect again.');
    }
  });

  return sock;
}

start();
```

Then open WhatsApp on your phone: **Settings → Linked devices → Link a device**, and scan the QR code shown in the terminal.

## 🔢 Connect with a pairing code

Prefer not to scan a QR code? Link with your phone number instead.

```js
const { default: makeWASocket, useMultiFileAuthState } = require('@skylinevoid/shiroko-baileys');

async function start() {
  const { state, saveCreds } = await useMultiFileAuthState('./session');
  const sock = makeWASocket({ auth: state });
  sock.ev.on('creds.update', saveCreds);

  if (!sock.authState.creds.registered) {
    const number = '628123456789'; // country code + number, digits only
    setTimeout(async () => {
      const code = await sock.requestPairingCode(number);
      console.log('Pairing code:', code);
    }, 3000);
  }

  return sock;
}

start();
```

In WhatsApp go to **Settings → Linked devices → Link a device → Link with phone number instead**, then enter the code.

## 💬 Send a message

```js
await sock.sendMessage('628123456789@s.whatsapp.net', { text: 'Hello from Shiroko Baileys!' });
```

## 🔘 Button example

```js
await sock.sendMessage(jid, {
  text: 'Choose an option',
  footer: 'Shiroko Baileys',
  buttons: [
    { buttonId: 'menu', buttonText: { displayText: 'Menu' }, type: 1 },
    { buttonId: 'ping', buttonText: { displayText: 'Ping' }, type: 1 },
  ],
  headerType: 1,
});
```

Handle the button that was tapped:

```js
sock.ev.on('messages.upsert', async ({ messages }) => {
  const msg = messages[0];
  if (!msg.message || msg.key.fromMe) return;

  const jid = msg.key.remoteJid;
  const buttonId = msg.message.buttonsResponseMessage?.selectedButtonId;

  if (buttonId === 'ping') await sock.sendMessage(jid, { text: 'Pong!' });
  if (buttonId === 'menu') await sock.sendMessage(jid, { text: 'Here is the menu.' });
});
```

> Button support depends on the WhatsApp client version. If buttons do not render for you, use a plain text menu as a fallback.

## 🔐 Keep your session private

The `./session` folder contains your login credentials. Never commit it. Add this to your `.gitignore`:

```
session/
```
