STATUS IN WORK
# Policy Statement
This policy addresses how Winter, Jülg und Gellweiler - Software Engineering GbR handles security requirements.

This policy reasonably adheres to industry standards and best practices and reasonably provides safeguards against accidental or unlawful destruction, loss, alteration, or unauthorized disclosure or access to covered data. It is designed to provide a consistent application of security policy and controls for Winter, Jülg und Gellweiler - Software Engineering GbR, and all Winter, Jülg und Gellweiler - Software Engineering GbR customers. 

Protection of Winter, Jülg und Gellweiler - Software Engineering GbR proprietary software shall be addressed to ensure the continued availability of data and programs to all authorized parties and to ensure the integrity and confidentiality of impacted data and configuration controls.

# Product Security

## Encryption
To provide data confidentiality in the event of accidental or malicious data loss, all Customer Data should be encrypted. Encryption of data at rest should use at least AES 256-bit encryption. Strong cryptography and security protocols, such as TLS 1.2 or IPSEC, are required to safeguard Customer Data during transmission. The key exchange must use RSA or DSA cryptographic algorithms with a minimum key length of 2048 bits and a minimum digest length of 256. Digital signatures must use RSA, DSS with a minimum key length of 2048 bits, and minimum digest length of 256. Hashed data must use bcrypt for the hashing algorithm. Bcrypt incorporates a salt to protect against rainbow table attacks and is an adaptive function. As such, the iteration count should be balanced to ensure appropriate security vs. performance balance in order to resist brute-force search attacks. The use of any other hashing algorithm must meet industry best practices.

## Development
Manage all code through a version control system to allow viewing of change history and content.
21.6. Develop all web applications (internal and external, including web administrative access to application(s)) based on secure coding best practice. Cover, at a minimum, prevention of common OWASP Top 10 coding vulnerabilities in software development processes, including the following:
21.6.1.1. A1:2017- Injection
21.6.1.2. A2:2017- Broken Authentication
21.6.1.3. A3:2017- Sensitive Data Exposure
21.6.1.4. A4:2017- XML External Entities (XXE)
21.6.1.5. A5:2017- Broken Access Control
21.6.1.6. A6:2017- Security Misconfiguration
21.6.1.7. A7:2017- Cross-Site Scripting (XSS)
21.6.1.8. A8:2017- Insecure Deserialization
21.6.1.9. A9:2017- Using Components with Known Vulnerabilities
21.6.1.10. A10:2017- Insufficient Logging & Monitoring
21.7. Awareness training regarding secure coding must be conducted at least once per calendar year. The curriculum must be approved by Information Security.


## Security Testing
20.4. Use only Deidentified and Strongly Pseudonymized Data for testing and/or development.
20.5. Remove test data and accounts before production systems become active.
20.6. Follow change control procedures for all changes to system components. The procedures should include testing of operational functionality.

# Reliability
## Availability and Redundancy
We host all of our cloud applications with AWS. Their data centers have been designed and optimized to host applications, have multiple levels of redundancy built-in, and run on a separate front-end hardware node on which application data is stored.

Our Atlassian Plugins are hosted with Amazon Web Services (AWS), the industry-leading cloud hosting provider, resulting in an optimal performance with redundancy and failover options globally. 

## Backups
We use AWS Backup as a fully managed backup service that allows us to centralize and automate data protection across our AWS services.

## Business Continuity Plan


# Infrastructure Security
0.2. Development, test, and production environments must be segregated.

20.3. Separation of duties must exist between development, test, and production environments.


# Operational Security
Access to databases containing customer Data should always be authenticated. This includes access by applications/services, administrators, and all other users or sources. Authentication is done via individual passphrase-protected public keys. Unauthorized or inappropriate access to customer data is treated as a security incident. 

# Security Processes 

