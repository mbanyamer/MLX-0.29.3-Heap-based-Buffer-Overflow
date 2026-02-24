# MLX <= 0.29.3 – Heap-based Buffer Overflow in .npy Parser  
**CVE-2025-62608**

## 👤 Author
**Mohammed Idrees Banyamer**  
Security Researcher  

- GitHub: [https://github.com/mbanyamer](https://github.com/mbanyamer)  
- Instagram: [https://instagram.com/banyamer_security](https://instagram.com/banyamer_security)

![Author](https://img.shields.io/badge/Author-Mohammed%20Idrees%20Banyamer-red)
![Role](https://img.shields.io/badge/Role-Security%20Researcher-blue)
![Country](https://img.shields.io/badge/Country-Jordan-black)
![Platform](https://img.shields.io/badge/Platform-Python-orange)
![Vulnerability](https://img.shields.io/badge/Vuln-Heap%20Buffer%20Overflow-critical)
![CVE](https://img.shields.io/badge/CVE-2025--62608-orange)
![Status](https://img.shields.io/badge/Exploit-PoC-success)
![License](https://img.shields.io/badge/License-MIT-green)

## Attack Flow Diagram

```mermaid
flowchart TD
    A[User opens malicious .npy file] --> B[mlx.core.load() called]
    B --> C[Parser reads magic + version]
    C --> D[Reads header length (118 bytes)]
    D --> E[Parses header string → early \\x00 truncates std::string]
    E --> F[Accesses fixed offset in header (e.g. position ~34)]
    F --> G[Out-of-bounds heap read (~13 bytes past buffer)]
    G --> H[Crash (segfault) or ASan heap-buffer-overflow report]
    style H fill:#ff6666,stroke:#333,stroke-width:2px
```

## Exploit Details

- **CVE**: CVE-2025-62608  
- **Date**: 2026-02-24  
- **Exploit Author**: Mohammed Idrees Banyamer  
- **Country**: Jordan  
- **Instagram**: @banyamer_security  
- **GitHub**: [mbanyamer](https://github.com/mbanyamer)  
- **Vendor Homepage**: https://github.com/ml-explore/mlx  
- **Package**: https://pypi.org/project/mlx/  
- **Affected versions**: mlx <= 0.29.3  
- **Fixed in**: mlx >= 0.29.4  
- **Tested on**: Ubuntu 22.04 / Python 3.11 + mlx 0.29.3  
- **Category**: Denial of Service / Local  
- **Platform**: Linux / macOS (Apple Silicon)  
- **CWE**: CWE-122 (Heap-based Buffer Overflow)  
- **CVSS**: 5.5 (Medium) – AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:H (estimated)  
- **Exploit Type**: Proof of Concept  

**Description**  
During parsing of NumPy `.npy` files in `mlx::core::load()`, an early null byte (`\x00`) in the header prematurely truncates the `std::string` used for header parsing.  
A later fixed-offset memory access (around header position 34) then reads beyond the actual buffer → resulting in a heap out-of-bounds read.  
On vulnerable versions this typically causes a segmentation fault or is reported by AddressSanitizer as a heap-buffer-overflow.

**Reference**  
https://github.com/ml-explore/mlx/security/advisories/GHSA-w6vg-jg77-2qg6

**Important notes**  
- Local vulnerability — requires the user/application to open/load a malicious `.npy` file  
- Impact: crash (DoS), possible limited heap memory leak in some conditions  
- No remote exploitation vector without user interaction

## Usage

The exploit demonstration is provided in a separate file:  
→ `cve-2025-62608.py` (or `exploit.py`)

```bash
# 1. Install vulnerable version (for testing / research purposes only!)
pip install mlx==0.29.3

# 2. Generate malicious file & trigger
python3 cve-2025-62608.py

# Or directly (after file is generated):
python3 -c "import mlx.core as mx; mx.load('exploit.npy')"
```

On vulnerable versions you should observe:  
→ Segmentation fault  
or (with ASan):  
→ `heap-buffer-overflow READ 13 bytes past buffer`

## Recommendation

**Upgrade immediately** to **mlx >= 0.29.4**

Applications using `mlx.core.load()` should:

- Only load `.npy` files from trusted sources  
- Consider validating NumPy headers before passing to MLX (if possible)  
- Run untrusted model/data loading in sandboxed environments

## License
MIT License

Copyright © 2026 Mohammed Idrees Banyamer
