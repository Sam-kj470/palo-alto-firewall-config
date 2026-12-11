# Palo Alto Firewall Configuration

Configuration of a Palo Alto Networks firewall to segment a lab network and control application traffic.

## Goal

Set up a firewall from the ground up so that traffic between network segments is controlled by clear security policies, and confirm that the policies work as intended.

## What I Did

### Network Setup

- Configured interfaces and assigned them to security zones.
- Segmented the lab network into separate zones to limit traffic between them.
- Set up source NAT so internal hosts could reach outside networks.

### Security Policies

- Created Security policies using App-ID to allow or block traffic based on the application, not just the port.
- Configured URL filtering to control access to web categories.

### Security Profiles

Applied the following profiles to the allowed traffic:

- Antivirus
- Anti-spyware
- Vulnerability protection
- File blocking
- WildFire analysis

### Logging and Testing

- Enabled logging on the policies.
- Tested connectivity between zones to confirm that allowed traffic passed and blocked traffic was stopped.
- Reviewed traffic and threat logs to verify the policies were being applied.

## Tools Used

- Palo Alto Networks firewall (PAN-OS web interface)

## Repository Contents

- `screenshots/` - Screenshots of the interface, zone, NAT, policy and profile settings
- `docs/` - Notes on the configuration steps and test results

## What I Learned

- How security zones and interfaces work together on a Palo Alto firewall
- The difference between port-based rules and App-ID based rules
- How source NAT is configured and tested
- How Security Profiles add another layer of inspection to allowed traffic
- Why logging and testing are needed to prove a policy actually works

## Note

This configuration was built in a lab environment. IP addresses and settings shown are for lab use only.
