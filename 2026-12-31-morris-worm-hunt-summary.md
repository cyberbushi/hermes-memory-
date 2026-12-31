---
type: hermes-memory
created: 2026-12-31
updated: 2026-12-31 12:00
tags: [cybersecurity, morris-worm, malware-history]
---

# Hunting for the Worm - Article Summary

**Source:** https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm/

**Author:** Sebastian Garcia (@eldraco)
**Published:** December 28, 2026

## The Discovery

One of the most important moments in cybersecurity history was the execution of the Morris worm in 1988. For 38 years, all historical reports were incomplete because no researcher had ever seen its original source code.

Sebastian Garcia discovered that the original source code obtained for Robert Morris's trial was declared "too dangerous" and then lost. Everything previously known about the Morris Worm came only from decompilations.

## Why All Previous Sources Were Wrong

The single available decompilation on the CERIAS FTP site at Purdue is heavily censored:
- `crypt()` function was emptied: "These might not be copyrighted, but I'm not taking the chance."
- Host functions were removed for copyright concerns
- Network interface and routing code sections are empty or cut short
- Sendmail reply parsing incomplete

**Key revelation:** The real reason the Morris worm took down the Internet is NOT the commonly repeated one about "one in seven" copies failing to check for existing infections. That story is wrong.

## Author's Research Journey

Sebastian Garcia spent over two years researching the Morris Worm:
1. Started reading about it more than two years ago
2. Read countless papers and historical accounts
3. Discovered no one had seen original source code in 38 years
4. Investigated Robert Morris's trial code archives
5. Found they were declared "too dangerous" and lost

## The Hunt for Original Code

Garcia imagined someone still had the original source code and contacted over 30 people involved in the 1988 analysis:
- **Gene Spafford:** Archived code to tape in late 1990s, but tape became unreadable ~15 years ago
- **Mark Eichin:** Defenders "did a surprisingly good job of keeping raw materials offline"
- **Keith Bostic:** Had the code "just not easily available"

[Full article text saved to cache]

---
*Reference:* [[Hunting for the Worm - Stratosphere Laboratory]](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm/)
