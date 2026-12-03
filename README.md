# Offensive Security Research

Technical security research, challenge write-ups, and analysis of how implementation mistakes become exploitable vulnerabilities.

This repository documents the path from vulnerable code to a reproducible result, explains the underlying trust boundary, and evaluates fixes against the demonstrated behaviour. Each write-up identifies its setting and separates reported outcomes from independently reproduced observations.

## Research index

| Write-up | Setting | Core issue | Result |
|---|---|---|---|
| [Unicode session validation bypass](writeups/yeswehack-dojo/unicode-session-json-injection.md) | YesWeHack Dojo challenge | UTF-16/UTF-8 length mismatch, JSON structure injection, and query-condition manipulation | An injected object selects the challenge user record containing the flag |

## Featured write-up

The first entry follows a session value through three representations.

1. A JavaScript string is converted to a UTF-8 buffer, but validation uses the string's UTF-16 length.
2. A multibyte prefix hides an unchecked suffix containing JSON syntax.
3. String interpolation makes that suffix part of the parsed object structure.
4. The resulting object becomes a Sequelize `where` condition and selects a different record.

The key lesson is that validation must match the representation being consumed. Safe object construction and explicit query fields also prevent a parser mistake from becoming a database access-control issue.

## What each write-up covers

- The affected code and the assumptions it makes.
- A step-by-step explanation of the exploit chain.
- A proof of concept scoped to the described environment.
- The observed result, evidence limitations, and potential impact.
- Remediation and checks that address the root cause.

## Validation and scope

The YesWeHack Dojo entry is based on the submitted challenge report. Its validation bypass, JSON parsing result, byte-length correction, and safe object construction were reproduced locally with Node.js. The hosted challenge and a live database were not retested while preparing this publication.

The initial entry describes a challenge solution. It does not claim a production vulnerability, a vendor acknowledgement, an awarded bounty, or an assigned CVE.

## Research context

The examples are documented in the context identified by each write-up. Testing against another system requires permission from its owner and compliance with its applicable programme scope. This repository is independently maintained and does not imply affiliation with YesWeHack or other referenced organisations.
