This report documents a hands-on security assessment of a self-selected, intentionally vulnerable virtual
machine, carried out entirely inside an isolated VirtualBox NAT network with no prior information
about the target. Kali Linux was used as the attacking platform. All activities described below: port
scanning, traffic capture, exploitation, and password cracking were performed against the target VM
inside the isolated network; no real or external system was tested, per the ethical and safety rules of this
assignment.
The target machine selected for this assessment was Metasploitable2, a deliberately vulnerable Linux
distribution published by Rapid7 for security training and widely used in Network Security coursework.
It was identified during system discovery (Phase 2) from its characteristic open-port fingerprint and was
independently confirmed by nmap's host information.
[A[A[A[A[A[A[A[A[A[A
[A[A[B[D[B[B[B[B[B[B[B[B[B[B[B[B[B[B[B[B[B[B[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[B[B[B










