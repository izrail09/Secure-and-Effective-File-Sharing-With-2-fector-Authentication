📘 Introduction
Cloud computing is a virtualized system that enables on-demand access to software and digital resources over the internet. It offers advantages like easy accessibility, scalability, cost reduction, and operational efficiency. However, as sensitive data is often stored in the cloud, security and privacy are critical.

Traditional password-based authentication is not sufficient, especially when computers are shared (e.g., in hospitals or universities), as credentials can be stolen or compromised by spyware or malware. To address this, attribute-based access control (ABAC) and two-factor authentication (2FA) can be used.

ABAC allows access based on user attributes rather than fixed credentials, offering anonymous authentication. Combined with 2FA (e.g., secret key + one-time password or trustee acceptance), the system becomes more secure against unauthorized access, especially in shared environments.

📝 Project Abstract
This project introduces a secure file-sharing system for web-based cloud services using two-factor authentication. Key features include:

2FA Mechanism: Requires both a secret key and a trustee acceptance certificate for user access.

Attribute-Based Access Control: Grants access based on user attributes, enhancing privacy and security.

Encrypted File Uploads: Files are encrypted before uploading to the cloud, ensuring that the server cannot identify the user’s exact identity—only that access conditions are met.

Practical Implementation: Users can upload and access files securely using the proposed 2FA system.

This system enhances security in shared computing environments and provides a privacy-preserving method for accessing sensitive data in the cloud.
