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
