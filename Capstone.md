**9/2 - Brainstorm** <br />
**IDEA 1** <br />
cryptographic tech <br />
post quantum cryptography <br />
NIST PQC Standardization <br />
how difficult would it be to implement, - could you implement it now, - what effects will it have on IT businesses or even just businesses in general. <br />
Helpful Links: <br />
https://csrc.nist.gov/events/2021/third-pqc-standardization-conference <br />
https://csrc.nist.gov/Events/2019/second-pqc-standardization-conference <br />
https://csrc.nist.gov/Events/2018/first-pqc-standardization-conference <br />
https://www.nccoe.nist.gov/events/virtual-workshop-considerations-migrating-post-quantum-cryptographic-algorithms <br />
To do, for the pqc cons, go through and create a meaningful watch order that includes the basics, general pqc definitions, and information about only the 15 remaining algorithms. Once a base of knowledge is formed, select of from each type of submission(PKE and DSA), go in depth with each one(Contact submitting team?), then see how each would react with the points above. As these would require quantum computing to demonstrate, that is likely a no go. However, I'd like to see if I can use publicly available tools(IBM public access quantum computer) to show a proof of concept? <br />
<br />
**IDEA 2**<br />
APT Detection, Observation, Replication, and Report. <br />
Fairly well sold on the first idea so this is just a back up and comes pretty much straight from the capstone idea page. Nevertheless, this idea revolves around identifying an active APT Group, researching their techniques, and creating a full lifecycle demonstration of all stages of the attack process.  The goal would be to provide documentation, videos, and a test platform as a training and awareness tool for cyber defenders. <br />
As for the place to start I would check various site that index apt groups, such as https://attack.mitre.org/groups/ , before finding individual reports about the apt groups that pique my interest, before finalizing my choice for an apt group <br />
<br />
<br />
***
**9/6**<br />
https://app.inspace.chat/space/63B61273A38392A199E651A5C1E827EB4A06CC46 Meeting on the 16th @1pm <br />
![](https://mindmup-export.s3.us-east-1.amazonaws.com/map.png/out/9622613013fa11ec84c235dd0f77b231.map.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIASNCK5ADRRLRVYR3O%2F20210912%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20210912T185232Z&X-Amz-Expires=93600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJHMEUCIB8RxfhJPHEKlYLm4OPRjsickFMderjKJIXyqELURaHFAiEAyFZkAbr7Eb6uZv6A64MCYKFLJuo78nA6Pxg7yOjsi1kqlQIIHBAAGgwxNjU1MTMzMzA5MTUiDLQdDUGF3sudHIsu8SryAWIbH1huL9YFyC7TiHLBvatdhvZ2Beg%2FtXySczm55NQ%2FlbS3YjYsXXo7wES%2BQm3l4gnD4kj3z2aLxhLKaM4vwaM5DsvdXhLyS0rxn5VGZte3H%2BMlI5Mx6tKSe6HtFGKh3KEsj08foRbiU3RGoXaXNwz9pFD9VAVAoLF38AsOCpD8SRuky4LH%2BooUfU0%2BfNiRxN%2FBM3F1RLKPis7dJh5ln9fBvLSrlCCJnNJXZ311USruh4mIa8fknRXpapsOvCdSGdN%2B3SbA8BK8i0mguMGdWf8jQ9RAOcZENsvnZH5XskVZscM9RxTfnsEzBs6TfNernWMAMKyM%2BYkGOpoBHXMKndXguDwOKn2OZxpgw3uQ0ys5JyNPkd%2BxuqTEcrB7qfS7vUfV2mBe1iiAkHfcjKFcj0jAipG5jD3vkxqhM7Ak09UibcGD8yq9AgwSyaeXmX668H0KV1Qlg6x2jb6Td7rgA2NtMSx6%2BCmdU%2B%2FDAMvNGf6H%2Bo4Hj7LwtsEMJZt7BXkBMvFe1a%2BNwJ%2BoQ%2BM%2BvsPP%2Bwj8%2FE2Bjw%3D%3D&X-Amz-Signature=576e0a563e64ba18958c8554b2cdc5bfe4d8c58101614c0725e39193ece7f987&X-Amz-SignedHeaders=host&x-id=GetObject) <br />

# PQC Standardization

## PQC Encryption

* NIST
	* NIST 8 Finalists|7 Alts
		* (PKE) CRYSTALS-KYBER

			Once conferences have been 'attended' track lifetime of CK. I think I'm gonna focus in on this one(For the purpose of demonstration)
		* (DSA) FALCON

			Same as CK
	* Timeline

		Research - "attend" the 3, 3 day long conferences to catch up.
* Define

	Research - both children here require "attending" the first of the conference's recorded and up loaded to NIST site
	* Digital Signature Algorithms
	* Public key encryption & Key-establishment Algorithms
* Why is it necessary
	* Modern encryption and quantum cracking

		Research both, pick one, probably Shor's to go in-depth with how to break for an actionable deliverable.
		* Shor's algorithm(RSA)
		* Grover's Algorithm(AES)

## actionable deliverable

show something being encrypted by rsa, being broke, then PQC encrypted, not being broken. will need to be a ridiculously small example as powerful public quantum computing not available.

* create a public key encrypted message

	Use 'small' primes to begin the encryption process, so that it can be broken with modern day quantum computing. Maybe just grab a large number that can be factored while making it known how important hard to factor number are to modern day encryption.
	* public access quantum computing

		Research Microsoft Azure Quantum, IBM Quantum, and QSCOUT(Need to learn JAQAL), determine which would best host previously mentioned actionable deliverable.
		* Factor the PKE integer

			What it says on the tin. Specifically with the quantum computing.

## Businesses migrating to PQC Encryption

This is a difficult one, there are many considerations to break down, much more research is needed here, so that I even know what question to ask and follow up on
<br />
***
**9/13**



