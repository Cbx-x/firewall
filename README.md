# Task 4 – Setup and Use a Firewall (Linux UFW)

## Objective
Configure and test firewall rules to allow and block traffic.

## Tools Used
- Kali Linux
- UFW (Uncomplicated Firewall)

## Steps Performed

1. Checked firewall status:
   sudo ufw status

2. Enabled firewall:
   sudo ufw enable

3. Blocked Telnet (Port 23):
   sudo ufw deny 23

4. Allowed SSH (Port 22):
   sudo ufw allow 22

5. Removed test rule:
   sudo ufw delete deny 23

## Outcome
Successfully configured firewall rules and tested port blocking.


1️⃣ What is a firewall?

A firewall is a network security system that monitors and filters incoming and outgoing traffic based on predefined security rules.

2️⃣ Stateful vs Stateless Firewall?

Stateful → Tracks connection state.

Stateless → Filters packets independently.

3️⃣ Inbound vs Outbound?

Inbound → Incoming traffic.

Outbound → Outgoing traffic.

4️⃣ How UFW simplifies?

It provides a simple CLI over iptables.

5️⃣ Why block port 23?

Telnet transmits data in plaintext (not encrypted).

6️⃣ Common mistakes?

Leaving SSH blocked accidentally

Allowing all ports

Not enabling firewall

7️⃣ How firewall improves security?

Blocks unauthorized access and limits attack surface.

8️⃣ What is NAT?

Network Address Translation – translates private IPs to public IPs.
