# Compared with OWASP and other standards

Checked on 28 December 2026. This is my own comparison, line by line with the code. It is no certificate, and nobody outside has audited it.

*Held:* there is a protection, and a test or the design shows it. *Partly:* there is one, with a known gap. *Open:* not solved yet.

A program that Quench runs has no model in it, so a planted text can't change its steps. What an attacker could try is to *teach* a bad program. That is why teaching, signing and running need three different keys.

## [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)

| | Risk | State | In Quench |
|---|---|---|---|
| ASI01 | Agent goal hijack | partly | no text can change a signed program. A hijacked agent can still teach bad runs, and then a person has to notice it before signing |
| ASI02 | Tool misuse | held | the steps are fixed, a runner calls only the tools on its list, and inputs it doesn't know are refused |
| ASI03 | Identity and privilege abuse | partly | each caller has a key with few rights and a last day. A stolen one works until then, or until it is taken off the list |
| ASI04 | Supply chain | partly | every program is signed and checked before each run. Packages and images by checksum, a scan and a list of parts. The image itself isn't signed yet |
| ASI05 | Unexpected code execution | held | a program is a list of tool names and values. Nothing in it is run as code |
| ASI06 | Memory and context poisoning | partly | ten equal runs, a signature on exactly what a person saw, and ten matches. All those runs may come from one agent |
| ASI07 | Communication between agents | partly | a key for each call, no redirects. Encryption is up to what stands in front |
| ASI08 | Cascading failures | held | anything odd goes back to the agent. Limits for size, pace and storage |
| ASI09 | Human trust in agents | partly | a person sees each step and where each value comes from, before signing. Nobody can make them read |
| ASI10 | Rogue agents | partly | one call stops all runs, and the log names who did what. Nothing notices odd behaviour by itself |

3 held, 7 partly, none open.

## Other lists and protocols

| Standard | How it was used |
|---|---|
| [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/) | compared. Held: excessive agency, unbounded consumption, output handling. Hidden instructions and vectors don't exist here. The rest partly |
| [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) (beta) | compared. Over MCP an assistant can look at programs, and not sign them |
| [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final), zero trust | being in the network gives no rights |
| [OWASP Docker rules](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) | no root, no special rights, read-only disk, limits. Control and the tools can't reach each other, tried from inside the containers |
| [RFC 8032](https://www.rfc-editor.org/info/rfc8032), Ed25519 | the signature on programs and on the list of their states |
| [SLSA](https://slsa.dev/spec/v1.2/) and [RFC 9449](https://www.rfc-editor.org/info/rfc9449), DPoP | not done. They would prove where an image comes from, and make a stolen key useless |

## What this comparison changed

Each line has a test that fails without the change.

| Before | Now |
|---|---|
| one token for teaching, signing and running | a key for each caller. One that teaches is refused the right to sign |
| a signature was given for a number in a list | the steps are shown first, and only exactly those can be signed |
| a password that an agent always sent would have been written into the program | such a task is refused |
| the list of states wasn't signed | it is, and a runner refuses an edited one |
| a runner called whatever tool a signed program named | only those on its list |
| no way to stop everything | one call, with a reason |
| recorded runs were kept for ever, where runners could read them | in a place of their own, for 90 days |
| the log didn't say who | it names the key, and holds no business data |
| any page open in the browser could use the dashboard on the same computer | only its own page can |
