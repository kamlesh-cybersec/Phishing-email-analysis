# Phishing Email Analysis – SOC L1 Practice Lab

## Objective
To understand how to investigate suspicious emails and identify potential phishing attempts.

## Tools Used
- Gmail – Email header inspection
- VirusTotal – URL and file reputation checks

## Investigation Areas

1. **Sender Analysis:** Review From, Reply-To and Return-Path fields.
2. **Email Header Analysis:** Examine Received and Message-ID fields.
3. **SPF:** Check whether the sending server is authorised.
4. **DKIM:** Verify the email's digital signature.
5. **DMARC:** Understand the email authentication policy and handling of failures.
6. **URL Analysis:** Inspect suspicious links safely without opening them.
7. **IOC Identification:** Identify suspicious IP addresses, domains, URLs and file hashes.

## Investigation Workflow

1. Review the sender and email content.
2. Inspect the email headers.
3. Check SPF, DKIM and DMARC results.
4. Compare sender and reply addresses.
5. Inspect URLs and attachments using safe methods.
6. Identify potential indicators of compromise.
7. Check reputation using VirusTotal.
8. Document findings and recommend escalation if required.

## Important Learning

Passing SPF, DKIM and DMARC checks does not guarantee that an email is safe. A legitimate email account may also be compromised.

## Conclusion

This practice lab helps develop a structured approach to phishing email investigation, email security analysis and SOC incident documentation.

**Note:** This is a learning and practice exercise, not production SOC experience.
