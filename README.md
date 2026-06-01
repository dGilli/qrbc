# About QRBC

Simple QR-code business cards.

Each contact gets a directory under `public/` containing a `.vcf` file and a `.png` QR code.

## Requirements

- [Node.js](https://nodejs.org/) (with `npx`)
- [Docker](https://docs.docker.com/get-docker/)
- [Fly CLI](https://fly.io/docs/flyctl/install/)

## Usage

Generate a QR code for a new vCard:

```bash
./create-qr path/to/contact.vcf
```

## Deploy

```bash
fly deploy
```
