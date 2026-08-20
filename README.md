# Exam Bluetooth Monitor

A simple desktop tool for exam proctors to help detect Bluetooth devices (e.g. hidden earpieces) that appear or move closer during an exam.

## Download

Grab the latest `ExamBluetoothMonitor.exe` from the [Releases](../../releases) page. No installation, no Python, no dependencies required — just download and double-click.

> **Windows may show a SmartScreen warning** ("Windows protected your PC") because the app isn't code-signed. Click **More info → Run anyway** to proceed.

## Requirements

- Windows 10/11 with a Bluetooth adapter (most laptops have one built in)

## How it works

1. **Record Baseline** — before the exam starts, click this to scan the room for a few seconds. The tool remembers which Bluetooth devices are normally present (printers, smart TVs, the proctor's own phone, neighboring classrooms, etc).
2. **Start Monitoring** — once the exam begins, click this. The tool keeps scanning and highlights:
   - **New** devices that were not seen during the baseline
   - Existing devices whose signal suddenly gets much stronger (meaning something got physically closer to the room / your laptop)
3. Use this as **one layer** of exam integrity, not a replacement for standard procedures (collecting phones, proctor walking the room, seating charts).

## Disclaimer

This tool provides approximate signal-strength-based heuristics and can produce false positives/negatives (e.g. devices in adjacent rooms, unrelated Bluetooth accessories). It should be used as a supplementary aid alongside established exam proctoring procedures, not as sole evidence of misconduct.
