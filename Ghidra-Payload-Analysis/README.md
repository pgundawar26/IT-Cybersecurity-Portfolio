# Ghidra Payload Analysis – XOR-Encoded Shellcode


## Project Overview

This academic lab focused on static analysis and reverse engineering of an XOR-encoded Linux x64 shellcode sample using Ghidra.

The objective was to identify the XOR decoder, recover the obfuscated code within an isolated virtual-machine environment, and investigate the recovered instructions for network-related behavior.

## Laboratory Environment

| Component | Details |

| Sample Generation | Kali Linux |
| Analysis Environment | FlareVM |
| Reverse Engineering Tool | Ghidra 12.1.2 |
| Sample Generation Tool | msfvenom |
| Architecture | Linux x64 |
| File Format | ELF |
| Obfuscation | XOR encoding |

## Analysis Performed

1. Generated an XOR-encoded sample in the isolated Kali Linux environment.
2. Recorded the sample's file size and SHA-256 hash.
3. Verified file integrity after transferring the sample to FlareVM.
4. Imported the sample into Ghidra and examined its initial disassembly.
5. Identified the XOR decoder routine and recovered the encoded region.
6. Used Ghidra's XOR Memory Decryptor script to recover the obfuscated bytes.
7. Examined the recovered instructions using the Listing and Decompiler views.
8. Identified Linux system calls associated with socket creation, connection establishment, file-descriptor redirection, and shell execution.

## Key Findings

Static analysis identified:

- An eight-byte XOR key.
- A decoder loop processing 80 bytes over ten iterations.
- A TCP reverse-shell payload.
- A hardcoded network destination identified as part of the decoded socket address.
- System calls associated with `socket`, `connect`, `dup2`, and `execve`.
- Execution of `/bin/sh` after redirecting standard input, output, and error to the socket.

These findings support the classification of the sample as a Linux x64 TCP reverse shell.

## Skills Demonstrated

- Static Malware Analysis
- Reverse Engineering Fundamentals
- Ghidra CodeBrowser and Decompiler
- XOR Obfuscation Analysis
- Assembly Instruction Analysis
- Linux System Call Identification
- Network Indicator Analysis
- SHA-256 File Integrity Verification
- Technical Security Reporting

## Safety and Scope

This was an academic static-analysis exercise conducted using isolated virtual machines.

The payload was not executed. The project focuses on examining code structure and identifying potential behavior through static analysis.

## Documentation

Refer to the accompanying lab report for the detailed methodology, technical findings, disassembly observations, and supporting screenshots.

**Note:** This project is academic coursework and demonstrates laboratory analysis rather than professional malware incident response experience.
