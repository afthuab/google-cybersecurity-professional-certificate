# AI in Cybersecurity

## 1. Using generative AI in security workflows

Generative AI tools can speed up routine reading, drafting, and coding tasks when used carefully as an assistant rather than a replacement for analyst judgment. Course 8 covers several practical use cases:

| Use case | How an analyst uses AI | What to verify afterward |
|---|---|---|
| Decode security frameworks | Summarize NIST CSF controls or map a requirement to plain English | Check against the official framework publication |
| Identify bugs in scripts | Spot syntax issues, missing edge cases, or unsafe input handling in Python/SQL | Test the script locally on sample data |
| Refine code | Simplify repetitive loops, improve readability, or add brief docstrings | Confirm logic did not change unexpectedly |
| Understand vulnerabilities | Break down a CVE summary or explain how a vulnerability class works | Verify affected versions and patch links on NVD/vendor advisories |
| Prioritize alerts | Draft a checklist comparing asset criticality, severity, and context | Make the final escalation call using real log evidence |
| General workflow speed | Outline incident summaries or turn rough notes into cleaner status updates | Confirm every timestamp, IP, and claim matches the actual logs |

## 2. Example workflow: Reviewing a Python log check

When refining a small Python script (for example, the Course 7 allow-list script), asking an AI tool to inspect for missing edge cases might remind you to guard against a missing file (`FileNotFoundError`) or duplicate IP entries. You still read the suggested diff and run your own test cases before trusting it.

## 3. Safety limits with public AI tools

- **Do not paste sensitive data:** Keep internal logs, customer PII, credentials, API keys, and unredacted incident reports out of public AI tools.
- **Watch for confident mistakes:** AI models can invent command flags, misquote CVE numbers, or suggest outdated settings. Always verify against documentation or test output.
- **Follow employer policy:** Organizations often restrict which AI tools are approved for work data.

## 4. Key point

AI helps analysts move faster on reading, drafting, and script review, while verification and accountability stay with the human analyst.

## References

- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [NIST National Vulnerability Database (NVD)](https://nvd.nist.gov/)
