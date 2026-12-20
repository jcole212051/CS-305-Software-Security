# CS 305: Software Security

James Cole \| Artemis Financial \| Project Two: Practices for Secure
Software

## Who was the client, and what did they need?

Artemis Financial is a financial consulting company that helps customers
plan for savings, retirement, investments, and insurance. The company
wanted to modernize its web application while protecting customer
information. My part of the project focused on securing communication
and providing a way to detect changes to data.

## What did I do well, and why does secure coding matter?

I did a good job separating two problems that sounded similar at first:
keeping information private and checking whether it changed. For
example, a customer needs a financial plan to stay confidential, but
they also need to know that the numbers in it are correct. Secure coding
helps protect customer trust and reduces the risk of financial losses,
downtime, and damage to the company’s reputation.

## What was challenging about the vulnerability assessment?

The most challenging part for me was deciding what to do with the
findings in a dependency report. Getting a list of warnings is one
thing. Figuring out which library introduced a problem and whether an
update might break something else takes more work. I found it helpful to
look at the Maven dependencies alongside the report.

## How did I add layers of security?

I configured HTTPS with TLS and a self-signed certificate for local
testing. I also implemented a SHA-256 checksum so that data could be
compared against a trusted reference value. The checksum does not
encrypt the data or prove who sent it. In future assessments, I would
use OWASP Dependency-Check, review the affected code, and prioritize
fixes based on severity, exposure, and the potential impact on
customers.

## How did I check functionality and security after refactoring?

I tested the checksum code with an input that had a known SHA-256
result. I also changed the input and checked that the digest changed. I
used before-and-after dependency scans to look for new warnings
following the changes. Those checks cover different risks: a passing
checksum test cannot tell me whether a library has a known
vulnerability. I would also verify the running HTTPS endpoint before
treating the application as ready for deployment.

## What tools and practices will I use again?

I worked with Java, Eclipse, Maven, Spring Boot, Java Keytool, and OWASP
Dependency-Check. One habit I plan to keep is saving a baseline scan
before changing dependencies. It makes troubleshooting much easier than
trying to remember what the report looked like several changes ago.

## What would I show a future employer?

I would share my Practices for Secure Software Report and walk through
the checksum tests and TLS configuration. I would also explain why a
self-signed certificate was useful for local testing and why I would use
a certificate from a trusted authority in production. That gives me a
concrete example of how I make security decisions and explain their
limits.
