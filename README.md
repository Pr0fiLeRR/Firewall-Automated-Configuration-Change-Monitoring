## Detection as Code - Firewall Automated Configuration Change Monitoring

<img align="left" alt="MITRE ATT&CK Logo" width="120px" src="https://attack.mitre.org/theme/images/mitre_attack_logo.png"/>
<br/>

- [T1562.013 - Impair Defenses: Disable or Modify Network Device Firewall](https://attack.mitre.org/techniques/T1562/013/)

#### Reason for Implementation

- Automate daily manual monitoring of Firewall changes that are performed by the Security Engineer. Additionally, this can be fine-tuned (more on that on next upcoming queries) into an automated rule such as Custom Detection Rule in Defender, Analytics Rule in Sentinel, or Saved Search with Alert Actions within Splunk (SPL) to detect potential changes by unknown authorized individual, which maps to Impair Defenses Technique within Defense Evasion Tactic within MITRE ATT&CK.

##### Associated CVEs

- These vulnerabilities below map to <i>T1562.013</i> because they provide the Initial Access or Privilege Escalation required to execute the technique
    - [CVE-2026-0227 (PAN-OS)](https://nvd.nist.gov/vuln/detail/CVE-2026-0227)
    - [CVE-2024-3400 (PAN-OS)](https://nvd.nist.gov/vuln/detail/cve-2024-3400)

### Query Instructions

- Line 7
    - This is PST but you can change it to a different timezone as well.
- Line 8
    - You can change to go back as many days as you need, this works well after a weekend that you need to go back a few days.
- Line 13-21
    - I renamed the columns to match the exact column that are displayed in the Palo Alto Firewall, but you can rename however works better for you.
- Line 22
    - I rearranged the columns to match the exact order that's displayed in the Firewall. Why? So we don't have to logon to the Firewall to monitor this activity.

<br/>
<img align="left" alt="Detections.ai logo" width="120px" src="https://detections.ai/detections-logo-navbar.svg"/>
<br/>

<p>Changes are initially made to a candidate configuration, which is a temporary, unapplied configuration file. The commit process validates and applies these changes to the active running configuration, making them live. This staged approach enables validating, reviewing (via preview changes), and reverting changes before they affect traffic.</p>

- [Link to this contribution](https://detections.ai/rules/019c4bab-1844-750a-a8f2-3758f7995648)
