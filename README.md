# Cyber Strike CTF

A browser-based Capture The Flag (CTF) training platform by [CindyL789](https://github.com/CindyL789). Practice offensive-security techniques in safe, self-contained sandboxes — no targets, no setup, just open a challenge and start solving.

## Features

- **25 hands-on challenge sandboxes** covering web, crypto, forensics, reverse engineering, and binary exploitation
- **Leaderboard** with a top-5 podium
- **Team hub** for playing with a crew
- **Live feed** of platform activity
- **Daily Op** banner with a rotating daily challenge
- **Rules view** and an **admin dashboard**
- Token store, auth, and seasonal themes

## Challenges

| Category | Sandboxes |
| --- | --- |
| Web | SQL Injection, Blind SQL, JWT Tampering, SSRF, Prototype Pollution, Deserialization, JS Deobfuscator |
| Crypto | RSA Cube Root, Lattice Crypto, Padding Oracle, Vigenère Autokey, XOR Cipher |
| Forensics | Memory Forensics, PCAP Inspector, TLS Forensics, Stego Bitplanes, Hex Editor |
| Reverse / Binary | Disassembler, Ret2Win, Format String, Custom VM, Polymorphic VM |
| Systems | Linux Terminal, Universal Terminal, Ghostwire |

## Tech stack

- **React 19** + **TypeScript**, built with **Vite**
- **Tailwind CSS 4**
- **Firebase** (Auth + Firestore, with `firestore.rules` in the repo)
- Lucide icons, canvas-confetti

## Run it locally

```bash
npm install
npm run dev
```

The dev server runs at `http://localhost:3000`.

Other scripts:

```bash
npm run build    # type-check + production build
npm run preview  # preview the production build
npm run lint     # type-check only (tsc --noEmit)
```

## Configuration

Firebase browser config defaults live in `firebase-applet-config.json`. To point the app at a different Firebase project, copy `.env.example` to `.env` and fill in the `VITE_FIREBASE_*` values for your project. These are public browser configuration values, not secrets — access control is enforced by `firestore.rules`.

## Notes

- Challenges are simulated sandboxes for learning. Practice only on systems you own or have permission to test.
- Built as a personal CTF practice project — issues and ideas welcome.
