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

## Legal & Privacy Notice

*The following is provided for general informational purposes and is **not legal advice**. Consult your institution's legal counsel, privacy officer, and/or compliance office before deploying this tool in any classroom, testing center, or exam setting.*

**What the tool does and does not do**
- It passively listens to public Bluetooth Low Energy (BLE) advertisement broadcasts — the same signals a phone uses to show "available devices." It does not pair, connect to, or extract data from any device.
- All processing happens locally on the machine running it. No data is transmitted off the device, stored in any cloud service, or persisted to disk — scan results exist only in memory while the app is running and are lost on close.
- It surfaces device MAC addresses, advertised names (if any), and approximate signal strength. It does not identify who owns a device; any link between a device and a specific person must be made by a human proctor through independent observation.

**FERPA and student privacy**
- FERPA (34 CFR Part 99) governs "education records" maintained by a school. Ambient BLE signals observed during a scan are not, by themselves, education records. However, if a proctor's notes or an incident report subsequently *link* a scan result to an identifiable student, that resulting record may fall under your institution's student-records policies (FERPA and/or applicable state student-privacy laws) once created and retained by the institution.
- If you intend to log, save, or attach scan output to a student's disciplinary or academic file, treat that record under the same handling, access, and retention rules your institution already applies to other exam-integrity evidence (e.g. proctor incident reports).
- This tool does not create or retain such a record on its own — that responsibility sits with the institution and staff using it.

**Bystander / third-party privacy**
- BLE scanning in a room will also detect devices belonging to people who are not being monitored (other staff, students in adjacent rooms, building infrastructure such as printers or smart TVs). This is inherent to how Bluetooth advertising works, not something this tool targets.
- Many jurisdictions require that individuals be given notice when they are subject to monitoring during an exam. Best practice is to disclose in your exam policy / syllabus / testing-center signage that Bluetooth scanning may be used as part of academic-integrity procedures.

**No warranty, limitation of liability**
- This software is provided "AS IS", without warranty of any kind, express or implied, including but not limited to fitness for a particular purpose or accuracy of detection. See [LICENSE](LICENSE).
- Signal-strength-based detection is inherently approximate. It can miss actual violations (false negatives) and flag innocuous devices (false positives). Do not use its output as sole grounds for a disciplinary decision — corroborate with direct observation and your institution's standard procedures.
- The authors/contributors are not liable for any outcome (disciplinary, legal, reputational, or otherwise) arising from the use, misuse, or inability to use this tool.

**Recommended before deployment**
- Have your institution's legal/compliance office review this notice and your exam-integrity policy together.
- Add explicit notice of Bluetooth monitoring to your exam rules or syllabus.
- Treat any resulting incident documentation under your existing student-records retention and access policy.
