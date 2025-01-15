# 🧬 Modified CSpawn — MS-DOS Companion Virus

<p align="center">
  <img src="https://img.shields.io/badge/platform-MS--DOS-blue" alt="platform"/>
  <img src="https://img.shields.io/badge/language-x86%20Assembly-orange" alt="language"/>
  <img src="https://img.shields.io/badge/toolchain-TASM%20%2F%20TLINK-lightgrey" alt="toolchain"/>
  <img src="https://img.shields.io/badge/runs%20in-DOSBox%200.74-green" alt="dosbox"/>
  <img src="https://img.shields.io/badge/purpose-education%20only-red" alt="purpose"/>
</p>

<p align="center">
  A hand-written 16-bit modification of the CSpawn <b>companion virus</b> for real-mode DOS. The source code for the original virus was taken from the "Giant Black Book of Computer Viruses" by Mark Ludwig. It demonstrates the classic <i>rename-and-hide</i> companion infection
  strategy — no code is appended to the host, and the original program still runs and behaves exactly
  as before.
</p>

---

## ⚠️ Disclaimer

This project was written to study how simple
companion viruses operate and how an AV product might detect them. It:

- Only targets 16-bit `.COM` files and only runs under **real-mode DOS / DOSBox emulation**.
- Carries **no destructive payload** — it does not delete, corrupt, or exfiltrate anything.
- Cannot execute or replicate on modern Windows/Linux/macOS — there is no real-mode DOS interrupt
  layer for it to run on.

Windows Defender (or any modern AV) will still flag the compiled `.COM`/binary artifacts as malware
on disk. That's expected: this is **static signature detection** of the file's bytes, not
proof that it ran — the code never actually executes outside of DOSBox on your host OS. Only build/run
this inside an isolated DOSBox instance, and add a scoped exclusion for the repository folder.

---

## 📖 How It Works

A **companion virus** doesn't infect a host file's code directly. Instead, it exploits DOS's file
resolution order and its `.COM` extension:

1. The virus finds a target `HOSTx.COM` and renames it to a hidden name with a `.CON` extension
   (e.g. `HOST1.COM` → `QXRLPTAB.CON`).
2. It writes **itself** to disk under the original name (`HOST1.COM`).
3. On the next run, DOS executes the virus first (since it now owns the `.COM` name). The virus
   infects other `*.COM` files in the directory, then uses DOS function `4B00h` (`EXEC`) to launch
   the renamed original — so the host still runs and prints its normal output, with no visible
   difference to the user.

### What's different from the original CSpawn

This repo modifies the classic `CSpawn` teaching virus in two ways ([`CSpawnM.asm`](CSpawnM.asm)):

| Change | Original `CSpawn` | `CSpawnM` (this repo) |
|---|---|---|
| Renamed host name | Fixed name, `.CON` extension | **Randomly generated** 8-letter name + `.CON`, via a Linear Congruential Generator (pseudo-random generator) |
| Reinfection check | None (would reinfect endlessly) | Skips files whose size already equals **309 bytes** (the virus's own size) |

---

## 🗂️ Repository Structure

| File | Description |
|---|---|
| [`CSpawnM.asm`](CSpawnM.asm) | The virus source. Finds `*.COM` files, infects them, renames + relaunches the original host. |
| [`host1.asm`](host1.asm) | Test host #1 — prints `Program COM 01!` and exits. |
| [`host2.asm`](host2.asm) | Test host #2 — prints `Program COM 02!` and exits. |
| `HOST1.COM`, `HOST2.COM` | Precompiled clean hosts (34 bytes each), for convenience. |

---

## 🧰 Requirements

- [DOSBox 0.74](https://www.dosbox.com/) (or any compatible DOSBox build)
- Borland **TASM** / **TLINK** (16-bit assembler + linker) placed under a `tasm\` folder next to your
  `FSysFAT` mount root
- A Windows Defender **folder exclusion** on your working directory, since the compiled virus will be
  quarantined/deleted otherwise

---

## 🚀 Setup & Usage

**1. Get the toolchain in place.** Inside your DOSBox folder create another folder, typically named `FSysFAT`. Inside `FSysFAT` create another folder (e.g. `cspawnm`) that will contain the virus and host files
and copy this repository's files into it. Also, inside `FSysFAT` create a `tasm\` folder in which you should copy the Turbo Assembler files `TASM.EXE` /
`TLINK.EXE`.

**2. Mount the drive in DOSBox:**

```dos
mount e c:\Path_to_DOSBox\DOSBox-0.74\FSysFAT
e:
cd cspawnm
```

**3. Compile and link-edit the virus and both hosts (or use the precompiled hosts):**

```dos
..\tasm\tasm.exe CSpawnM.asm
..\tasm\tlink.exe /t CSpawnM.obj

..\tasm\tasm.exe host1.asm
..\tasm\tlink.exe /t host1.obj

..\tasm\tasm.exe host2.asm
..\tasm\tlink.exe /t host2.obj
```

> The `/t` switch tells TLINK to produce a `.COM` (tiny model) file instead of a `.EXE` file.

**4. Verify the clean hosts before infecting anything:**

```dos
HOST1.COM     ->  Program COM 01!
HOST2.COM     ->  Program COM 02!
dir           ->  both files should be exactly 34 bytes
```

**5. Run the virus:**

```dos
CSpawnM.COM
```

---

## 🔍 Verifying the Infection

| | Before | After |
|---|---|---|
| `HOST1.COM` size | 34 bytes | **309 bytes** |
| `HOST1.COM` name | fixed | renamed to a random `*.CON` file (e.g. `QXRLPTAB.CON`) |
| Running `HOST1.COM` | prints `Program COM 01!` | still prints `Program COM 01!` (virus transparently relaunches the original) |
| Re-running `CSpawnM.COM` | — | already-infected 309-byte files are skipped |

Note: DOSBox has no concept of hidden files, so the renamed originals remain visible via `dir` — The virus does set the hidden attribute so in a 
real DOS environment the original host files would additionally be correctly marked as hidden.

---

