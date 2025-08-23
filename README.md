Artemis Financial Vulnerability Assessment 

Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial is a financial services company that handles sensitive client data and processes international transactions. Their software requirements include secure communication channels, robust authentication and authorization mechanisms, and protection against common web vulnerabilities. The company approached us to perform a vulnerability assessment to identify security weaknesses in their application, ensuring their system maintains confidentiality, integrity, and compliance with financial regulations. The primary issue was to detect and mitigate potential security vulnerabilities that could expose client data or disrupt their operations.

What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

I was thorough in manually inspecting the code and dependencies to identify vulnerabilities such as input validation issues, hardcoded credentials, and outdated libraries. Recognizing these vulnerabilities allowed me to recommend targeted fixes, like input validation and dependency upgrades. Coding securely is very important because it prevents exploitation by attackers, protects sensitive data, and maintains system availability. Strong software security enhances a company's reputation, ensures regulatory compliance, reduces the risk of costly breaches, and ultimately safeguards the company's long-term success.

Which part of the vulnerability assessment was challenging or helpful to you?

The most helpful part was conducting the static dependency check, which revealed outdated and vulnerable libraries. This process helped me understand the importance of keeping dependencies current and the widespread impact of third-party libraries on overall security. The manual code review was challenging, as it required careful inspection of logic and control flows, deepening my understanding of secure coding practices.

How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased security layers by implementing input validation, and updating outdated dependencies. For future assessments, I would incorporate automated static and dynamic testing tools, such as static application security testing and penetration testing, to systematically identify vulnerabilities. Combining automated tools with manual reviews will provide a comprehensive view of security risks and help prioritize effective mitigation strategies.

How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I tested the refactored code through functional testing to ensure all features worked correctly and security testing to verify vulnerabilities were addressed. I re-ran dependency checks post-refactoring to detect any new vulnerabilities introduced during the process.

What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

I used static analysis tools like dependency-check to identify vulnerable libraries, and I followed secure coding practices such as input validation and proper resource management. I also referred to official best practices from OWASP and vendor documentation. 

Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

This assignment demonstrates my ability to conduct comprehensive vulnerability assessments, identify and prioritize security risks, and implement mitigation strategies like dependency upgrades, input validation, and secure coding practices. By using both manual and automated security testing, I can ensure that applications are secure throughout the development lifecycle. 
