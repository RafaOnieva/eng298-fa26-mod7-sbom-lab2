# Module 7 – Lab 2: Maintaining Secure Systems with SBOMs and Patching

**Rafael Onieva Beamonte ENG 298**

## Baseline and Post-Update Results

My Codespace was running Debian 12 (Bookworm). Before patching, dpkg reported 349 installed packages while Syft detected 1,874 packages across the filesystem.

I successfully updated 15 packages using apt. The number of installed packages remained unchanged, but the vulnerability scan showed an improvement.

| Severity | Before | After |
|---|---:|---:|
| Critical | 62 | 57 |
| High | 417 | 387 |
| Medium | 514 | 500 |
| Low | 109 | 108 |
| Negligible | 897 | 897 |
| Unknown | 32 | 32 |
| Total | 2031 | 1981 |

Overall, the vulnerability report contained 50 fewer findings, representing a reduction of 2.46%.

## Updated Packages

| Package | Previous version | Updated version |
|---|---|---|
| apt | 2.6.1 | 2.6.2 |
| libpam0g | 1.5.2-6+deb12u2 | 1.5.2-6+deb12u3 |
| rsync | 3.2.7-1+deb12u6 | 3.5.0+ds1-0+deb12u1 |

After patching, no additional APT updates were available.

## CVE Analysis

One interesting finding was CVE-2023-45853, related to an integer overflow in MiniZip that can cause a buffer overflow. Grype still reported this vulnerability after patching. However, Debian explains that the affected MiniZip code is not built into its Bookworm zlib packages, showing why scanner findings should be verified rather than automatically treated as exploitable vulnerabilities.

Sources:
- https://nvd.nist.gov/vuln/detail/CVE-2023-45853
- https://security-tracker.debian.org/tracker/CVE-2023-45853

## Reflection

**1. Complete mediation**

Complete mediation requires the system to verify a process's permissions whenever it attempts to access a protected file. Patching helps maintain this protection by fixing vulnerabilities that could allow processes to bypass access controls.

**2. SBOM regeneration and assurance**

Generating a new SBOM after patching allows us to verify that the expected package versions have actually been installed. Comparing both vulnerability reports also helps us understand whether the updates improved system security.

**3. Risks of delaying updates**

Delaying updates leaves known vulnerabilities available for attackers to exploit. Even if a system works correctly, outdated components can put its confidentiality, integrity, and availability at risk.

**4. Secure design lifecycle**

This exercise shows that security is a continuous process rather than a one-time task. Identifying vulnerabilities, applying patches, and verifying the results are essential steps in maintaining a secure system throughout its lifecycle.