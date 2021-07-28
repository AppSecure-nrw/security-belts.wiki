## Least Privilege 

The concept of least privilege is to assign only the minimum necessary rights to software components and individuals. They should only be able to perform their required functions. Its purpose is to minimize the risk by restricting the number of entities and individuals with access to critical systems.

Further readings:
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#implement-least-privilege
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/least-privilege
* https://www.sciencedirect.com/topics/computer-science/principle-of-least-privilege

## Defense in Depth

The concept of defense in depth refers to an approach in which a variety of security mechanisms are layered on top of each other to protect the confidentiality, integrity, availability, and authenticity of a network and the data it contains. No individual mechanism can prevent all cyber threats. However, they collectively provide protection against a wide range of threats while providing redundancy in the event that one mechanism fails.

Further readings:
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#defense-in-depth
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/defense-in-depth
* https://wiki.owasp.org/index.php/Security_by_Design_Principles#Principle_of_Defense_in_depth

## Fail Securely

The concept of fail securely involves several actions such as *secure defaults*, *transactional security*, and *sanitizing return values*. As a general rule, whenever your software has to handle an occurring error, do not leak internal information and return into a state where the system is good to serve the next request.

Further readings:
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/failing-securely
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#fail-safe-defaults
* https://owasp.org/www-community/Fail_securely

When implementing this principle:

- Disable all debug output in production that is useful during development.
- Configure middleware like application servers to not return version numbers, stacktrace, and technical error messages.
- When receiving a malformed HTTP request, reject it rather than guessing the intended content.

## No Security by Obscurity

The concept of no security by obscurity states that the security of a system must be guaranteed, even if the whole design and source-code is publicly available. The most famous example is Kerckhoffs's Principle regarding encryption algorithms: It is easier to keep a key secret than an algorithm. In case the security is compromised, it is easier to replace the key than to fix the algorithm.

Further readings:
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/never-assuming-that-your-secrets-are-safe
* https://wiki.owasp.org/index.php/Security_by_Design_Principles#Avoid_security_by_obscurity
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#avoid-security-by-obscurity
* https://stackoverflow.com/questions/533965/why-is-security-through-obscurity-a-bad-idea
* https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle

## Detect and Record

The concept of detect and record refers to the fact that logging is essential to provide critical forensic data to investigate a security breach and subsequently can assist in detecting and resolving security issues.

Further readings:
* https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
* https://community.broadcom.com/symantecenterprise/communities/community-home/librarydocuments/viewdocument?DocumentKey=83545d57-eae8-4094-ac0c-ba42ce356896&CommunityKey=1ecf5f55-9545-44d6-b0f4-4e4a7f5f5e68&tab=librarydocuments
* https://owasp.org/www-project-security-logging/migrated_content
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#design-and-implement-audit-mechanisms

## Don't Trust

The concept of don’t trust refers to the assumption that the environment in which a system resides is insecure. Trust in external systems, code or people should always be kept closely and never given loosely. Minimizing trust in other systems can increase the security of applications.

Further readings:
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/reluctance-to-trust
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#dont-trust-infrastructure (Don’t trust infrastructure; Don’t trust services)
* https://wiki.owasp.org/index.php/Security_by_Design_Principles#Don.E2.80.99t_trust_services

## Keep It Simple

Keep it simple to avoid risk. The complexity of a system is one factor in evaluating a system’s security. If the design, implementation, or security mechanisms are highly complex, then the likelihood of vulnerabilities increases.

Further readings:
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/economy-of-mechanism
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#economy-of-mechanism (Economy of mechanism)
* https://wiki.owasp.org/index.php/Security_by_Design_Principles#Keep_security_simple

## Secure the Weakest Link

The concept of secure the weakest link refers to the higher likelihood that attackers target a vulnerability in a software system than to infiltrate a strongly fortified component.

Further readings:
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/securing-the-weakest-link
* https://youtu.be/4qN3JBGd1g8?t=2464

## Decomposition

The concept of decomposition describes the approach to logically partition subsystems. It ensures that a subsystem remains self-contained such that compromise of one subsystem does not result in compromise of another. 

Further readings:
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#compartmentalise (Compartmentalise)

## Separation of Privilege

The separation of privilege refers to the approach that a system should ensure that multiple conditions are met before granting permissions. If an attacker is able to obtain one permission but not a second, the attacker might not be able to launch a successful attack.

Further readings:
* https://us-cert.cisa.gov/bsi/articles/knowledge/principles/separation-of-privilege
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#separation-of-privilege
* https://wiki.owasp.org/index.php/Security_by_Design_Principles#Separation_of_duties

## Use Secure Defaults

The usage of secure defaults when a system goes in error or exception status is necessary. Secure defaults reduce the risk of misconfiguration.

Further readings:
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#establish-secure-defaults
* https://wiki.owasp.org/index.php/Security_by_Design_Principles#Establish_secure_defaults

## Don't Reinvent the Wheel

The principle of don’t reinvent the wheel states that existing security controls should be preferred over custom solutions. Security technology is difficult to create and a specialist job. Avoiding vulnerabilities is difficult.

Further readings:
* https://security-and-privacy-reference-architecture.readthedocs.io/en/latest/08-security-principles.html#use-standard-solutions
* https://youtu.be/4qN3JBGd1g8?t=2373

Also known as: Don't Invent Security Technology 

Even using security technology correctly is hard (e.g., [crypto](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)), correctly implementing them is even harder. Apart from crypto, this applies to other technologies like parsers, unparsers, data formats, and protocols as well. 

If you don't follow this principle, then you have to ensure:
- implement the security technology correctly. This is highly complex due to subtle details hidden by programming languages. 

Notes: maintain, fix bug, detailed knowledge necessary

## Don't Trust Your Supply Chain

(Use mainstream technology like OpenAPI for REST)