# LIBROS Hackathon - Decentralizirana Aplikacija za Glasanje na Solana Mreži

## 📋 O projektu

Ova decentralizirana aplikacija za glasanje izgrađena je na **Solana blockchainu** koristeći **Anchor framework**. Omogućava korisnicima kreiranje anketa i glasanje na siguran, transparentan i nepovjeren način. Svi glasovi su trajno zapisani na Solana Devnet mreži, osiguravajući integritet i javnu provjerljivost svakog glasa.

### 🎯 Ključne značajke

- **Autentifikacija putem Phantom walleta** - svaki korisnik pristupa sustavu putem svog kriptografskog walleta
- **Kreiranje anketa** - korisnici mogu definirati pitanja i opcije za glasanje
- **Sigurno glasanje** - svaka wallet adresa može glasati samo jednom, bez mogućnosti promjene
- **Javna provjerljivost** - svi glasovi i rezultati su vidljivi na blockchainu
- **Transparentni rezultati** - prikaz broja glasova po opciji i liste glasača

### 🛠️ Korištene tehnologije

| Kategorija | Tehnologije |
|------------|-------------|
| Blockchain | Solana (Devnet) |
| Smart Contract | Rust, Anchor Framework |
| Frontend | React / Next.js, TypeScript |
| Wallet | Phantom Wallet |
| Razvojno okruženje | WSL2, Ubuntu |
| Alati | Solana CLI, Node.js, Yarn |

---

## 📚 Installation Guide

### Preduvjeti

Prije početka instalacije, osigurajte da vaše računalo zadovoljava sljedeće uvjete:

- Windows 10/11 (Pro/Enterprise) ili macOS/Linux
- Minimalno 8GB RAM-a
- Internet priključak

---

### Korak 1: Instalacija WSL2 (samo za Windows)

Pokrenite **Windows PowerShell kao Administrator** i izvršite:

```powershell
wsl --install
