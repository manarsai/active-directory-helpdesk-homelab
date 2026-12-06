# Exercise 9: Troubleshooting DNS Problems in Windows

Scenario: An employee at Northstar Solutions reports they cannot access company network resources. It is discovered that their workstation is using the wrong DNS server.

Procedure:

1. Open Command Prompt on CLIENT01 machine.
2. Use ipconfig /all to inspect the network configuration
3. Changed the preferred DNS server to an incorrect address to simulate a DNS problem
4. Used nslookup to test domain name resolution
5. Identified that CLIENT01 was not using the Domain Controller DC01 as its DNS server.
6. Corrected the preferred DNS server to 192.168.10.10 (DC01).
7. Used ipconfig /flushdns to clear the DNS cache.
8. Tested DNS resolution and network connectivity again.
