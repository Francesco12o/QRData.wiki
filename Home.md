# Welcome to the QRData Wiki

> **QRData** is a local, file-to-QR data system designed to turn archive files into structured QR payloads, render those payloads as JPEG images, and recover the original data without requiring a server or cloud service.

[![QRData](https://img.shields.io/badge/QRData-0.1.0-blue)](#project-status)
[![Language](https://img.shields.io/badge/language-C-informational)](#architecture)
[![Build](https://img.shields.io/badge/build-Autotools-success)](#building)
[![License](https://img.shields.io/badge/license-MIT-green)](#license)

---

## Wiki Home

This page is the starting point for the QRData documentation.

QRData is intentionally built around a simple idea:

**Take bytes. Split them. Protect them. Put them into QR codes. Recover them later.**

The project combines:

- C
- libqrencode
- libjpeg
- CRC32
- QRData chunk headers
- multi-QR image rendering
- ZBar-based decoding
- shell scripting
- Python-assisted reconstruction
- GNU Autotools
- small Unix-style APIs

The result is a local file transport format where the QR image itself carries the encoded data.

---

## Quick Navigation

| Topic | Description |
|---|---|
| [What Is QRData?](#what-is-qrdata) | Project overview |
| [Project Status](#project-status) | Current development state |
| [Quick Start](#quick-start) | First encode/decode workflow |
| [Architecture](#architecture) | How the system is organized |
| [QRData Format](#qrdata-format) | Binary record specification |
| [Chunking](#chunking) | How files become QR payloads |
| [CRC32](#crc32) | Integrity verification |
| [Multi-QR Images](#multi-qr-images) | How QR codes share one JPEG |
| [CLI Reference](#cli-reference) | Command-line interface |
| [Decoder](#decoder) | Current decoding workflow |
| [Building](#building) | Autotools build process |
| [API](#api) | Included C libraries |
| [Testing](#testing) | Verification and round trips |
| [Troubleshooting](#troubleshooting) | Common problems |
| [Development](#development) | Working on QRData |
| [Roadmap](#roadmap) | Future direction |
| [FAQ](#faq) | Frequently asked questions |
| [License](#license) | Project licensing |

---

## What Is QRData?

QRData is a file-to-QR data system.

The encoder reads an input archive as binary data.

The file is divided into fixed-size payload chunks.

Each chunk receives a QRData header.

The resulting record is encoded using QR code technology.

Multiple QR codes are arranged into a single JPEG image.

The image can then be processed by a compatible decoder.

The decoder extracts the binary QR payloads.

The QRData headers identify the chunks.

CRC32 values verify integrity.

The original file can then be reconstructed.

---

## The Core Idea

QRData treats a QR image as a data container.

The image is not merely a visual representation of a URL.

It can carry binary information.

The QRData layer adds structure around that information.

```text
Input archive
     |
     v
Read binary data
     |
     v
Calculate file CRC32
     |
     v
Split into 2048-byte chunks
     |
     v
Build QRData records
     |
     v
Encode records with QR
     |
     v
Render QR modules
     |
     v
Arrange multiple QR codes
     |
     v
Write JPEG