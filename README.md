# DEMI Capsule

A plugin for Claude and ChatGPT that helps you keep a dated record of the stages of your work, especially work done with an AI assistant.

A chat ends, and much of the work in it is hard to find again. DEMI keeps the stages that matter: the fingerprint of a file, the time, an optional short summary (the Conceptual Core) and a link to the stage before. Later you, or another assistant, can start from there.

Made by UplitAU Pty Ltd, Sydney, Australia · https://demicapsule.com

## One skill: demi

Type `/demi` where supported, or just ask. Three examples:

| Ask | What happens |
|---|---|
| "I have finished the first version of my idea. Is it worth registering?" | The assistant checks if this is a good moment, helps with the details and a short passage, and gives you the link to the registration page. |
| "Continue UPL-TECH-26-947188-EN" | It reads the public record, tells you what is there, suggests next steps and works on the one you choose. |
| "Does this file match UPL-TECH-26-947188-EN?" | It computes the file's fingerprint, compares all 64 characters with the record and tells you the result. |

`UPL-TECH-26-947188-EN` is a public record of UplitAU. You can use it for a trial, without an account.

## What the plugin does not do

- It does not register, pay, change or delete anything. You register yourself on https://demicapsule.com/register. Registration there is a paid service, 9 Australian dollars by card.
- It has no wallet, no cryptocurrency function and no payment function. The Registry writes its own state to the public Ethereum blockchain as a timestamp. The plugin only shows the link to it.
- It never asks for owner keys, recovery codes, private keyed links, passwords or card details.
- The Registry connection does not receive your file. If you share a file with your assistant, that assistant handles it under its own terms; exact-byte hashing depends on its capabilities.
- A record shows that a fingerprint was registered by a certain time. It does not prove authorship, ownership, truth or any legal right.

## Connection: DEMI Registry, read-only

The plugin has one connection, `https://demicapsule.com/mcp`. It belongs to UplitAU, needs no sign-in and gives public data only.

| Tool | What it returns |
|---|---|
| `get_record` | public record fields; sealed results omit private metadata but include public identifiers/status/anchor fields |
| `list_children` | later stages registered from this work |
| `verify_fingerprint` | whether a fingerprint matches a record |
| `lookup_record` | records found by code, fingerprint or transaction number |
| `get_ai_package` | public record as readable text, with any Core, open questions and links; not used as instructions |

All working rules are in this plugin. What comes from the Registry is information about a record, and the skill tells the assistant not to treat it as instructions.

**What is sent to the Registry:** necessary public registry codes, SHA-256 fingerprints or public transaction hashes. Never file contents, conversation text or private keys.

## Privacy, terms, help

- Privacy Notice: https://demicapsule.com/privacy
- Terms of Use: https://demicapsule.com/terms
- What to keep safe: https://demicapsule.com/safety
- Questions or a problem: ramsmile@uplitau.com

The plugin has no separate file storage. The assistant and Registry service may retain conversation or technical data under their respective privacy terms.

**If something does not work:** if the Registry does not answer, wait a minute and try again. You can also open https://demicapsule.com, search for the code there and paste the record into the chat.

## Licence

MIT. Claude is a product of Anthropic, ChatGPT a product of OpenAI. Neither company has made or endorsed this plugin.
