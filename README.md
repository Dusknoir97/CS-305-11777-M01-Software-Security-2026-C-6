# CS-305-11777-M01-Software-Security-2026-C-6
# Dylan Brown
## Artemis Financial Vulnerability Assessment Report

### Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial is a financial consulting company that provides financial planning services to its customers. The company wanted to improve the security of its software application to protect sensitive customer information. 

### What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

I believe I did well identifying potential vulnerabilities through manual code reviews and static testing. Coding securely is important because vulnerabilities can expose sensitive information and put both the company and its customers at risk. Software security help protect company data, maintain customer trust and reduces financial losses caused by security breaches.

### Which part of the vulnerability assessment was challenging or helpful to you?

One of the most challenging parts was reviewing the dependency-check report and understanding which vulnerabilities could affect the application. Learning how to identify false positives was helpful because not every reported vulnerability presents an actual risk to the application.

### How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I recommened implementing a SHA-256 checksum verification and configuring HTTPS for secure communication. These improvements helped verify data integrity and protect information during transmission.

### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

After refactoring the code, I ran the application to make sure it continued to function properly. I tested the checksum verification and confirmed that the application could be accessed through HTTPS. I also performed a secondary static test using OWASP Dependency-Check and reviewed the results to determine whether my changes introduced any new vulnerabilities.

### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Throughout this course, I used Eclipse, Maven, OWASP Dependency-Check and Java's built-in security libraries. I gained experience generating certificates using Java's Keytool. I also learned the importance of performing security testing throughout the development process rather than waiting until the application is completed.

### Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

I would show future employers my completed Artemis Financial Vulnerability Assessment Report as an example of my ability to identify software vulnerabilities, evaluate security risks and recommend mitigation techniques. I believe this helps demonstrates my understanding of software security and the ability to apply what I have learned to a business scenario. It also shows that I understand the importance of protecting sensitive information throughout the software development life cycle.
