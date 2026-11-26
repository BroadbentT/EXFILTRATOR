# EXFILTRATOR
### DNS EXFILTRATION DATA RECOVERY & DECRYPTION

* A Python script designed to decrypt Base64-encoded and RC4-encrypted DNS exfiltration ZIP-file messages captured using Wireshark.

<p align="center">
  <img src="https://github.com/BroadbentT/EXFILTRATOR/blob/master/Cyber%20Forensics_%20Exfiltrator%20Recovery.png" alt="EXFILTRATOR - Cyber Forensics and Data Recovery" width="100%">
</p>

## PROJECT OVERVIEW

EXFILTRATOR is a Python-based forensic recovery utility designed to reconstruct and decrypt data transmitted through DNS exfiltration techniques.

The script processes information extracted from DNS traffic captures using Wireshark, applying Base64 decoding and RC4 decryption to recover the original ZIP-file data.

The project is based on the DNS exfiltration methodology demonstrated by the DNSExfiltrator project.

## USAGE

Run the Python script:

```bash
python de-exfiltrator.py
```

## CORE FUNCTIONALITY

- DNS exfiltration message analysis.
- Extraction of embedded DNS transmission variables.
- Base64 decoding.
- RC4 decryption.
- Recovery of encoded ZIP-file data.
- Reconstruction of the original exfiltrated content.

## KNOWN VARIABLES

DNSExfiltrator uses the following variables as part of its exfiltration transmission.

These values can be identified and extracted through Wireshark packet analysis.

| VARIABLE | DESCRIPTION |
|---|---|
| Domain | Domain name used during DNS exfiltration |
| Filename | Name of the transmitted file |
| Password | Password associated with the encrypted data |
| Message | Encoded exfiltration message |

Once these variables have been identified, they can be supplied to the Python script to facilitate the decoding and recovery of the transmitted data.

## REQUIREMENTS & DEPENDENCIES

**Python 3**

**RC4 third-party library**

Install the required RC4 dependency:

```bash
pip install arc4
```

The script requires the third-party [RC4 Python package](https://pypi.org/project/arc4/).

## PROJECT REFERENCES

- [DNSExfiltrator — Original DNS Exfiltration Project](https://github.com/Arno0x/DNSExfiltrator)
- [RC4 — Python Package](https://pypi.org/project/arc4/)
- [Wireshark — Network Protocol Analyzer](https://www.wireshark.org/)

- [x] DNS exfiltration methodology reference included.
- [x] RC4 dependency identified.
- [x] Python-based decoding and decryption.
- [x] Wireshark packet-analysis workflow.

## PROJECT FILES & METADATA

| LANGUAGE | FILENAME | MD5 HASH |
|---|---|---|
| Python | de_exfiltrator.py | 90a75ccbc89ef305e73beb8958489f71 |

## CONSOLE DISPLAY

The console interface provides the execution environment for the EXFILTRATOR recovery script.

![EXFILTRATOR Console Display](picture1.png)

## INTENDED USE

EXFILTRATOR is intended for authorised network-forensics research, cybersecurity education and controlled analysis of DNS exfiltration techniques.

Use it to examine captured traffic, understand DNS-based data transfer mechanisms and recover test data from authorised forensic captures.

## EXFILTRATOR

*Capture. Analyse. Decode. Recover.*
