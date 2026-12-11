# superperm-words

My shortest superpermutations, from my own searches. Where I have several words at my best length that are distinct from every published word, all of them are here.

Status as of 2026-12-11.

| n | my best | status | files |
|---|---|---|---|
| 8 | 46,173 | ties the current record ([Almanac W-0078](https://superpermutations.com/w/W-0078)): six canonical classes distinct from every published 46,173 (W-0078, W-0080, W-0277) | `n8/46173-a.detour` ... `n8/46173-f.detour` |
| 9 | 408,700 | not posted: two below W-0202 (408,702), found after [W-0206](https://superpermutations.com/w/W-0206) (408,698); it replaces my seven 408,717s | `n9/408700.detour` |
| 12 | 522,735,867 | current record ([Almanac W-0286](https://superpermutations.com/w/W-0286)); before it my W-0285 (870), W-0284 (872), W-0264 (886), W-0262 (895), W-0252 (932), W-0236 (989), W-0234 (002) | `n12/522735867.detour` |
| 13 | 6,747,801,734 | previous record | `n13/6747801734.detour` |
| 14 | 93,904,804,289 | previous record | `n14/93904804289.detour` |
| 15 | 1,401,325,411,389 | previous record (beaten by Halfar's 1,401,312,498,364, [Dec 4](https://github.com/jhalfar/superpermutations/tree/ba0feed/words/n15)) | `n15/1401325411389.uplan.xz` |
| 16 | 22,320,795,905,601 | tentative record | `n16/22320795905601.uplan.xz` |

Up to n = 14 every word is in the [Superpermutation Almanac](https://superpermutations.com/)'s Detour format. The words for n = 15 and 16 are too big for that (1.4 TB and 22 TB), so each file is the plan the word is built from. Jakub Halfar's [tools](https://github.com/jhalfar/superpermutations) turn a plan back into its word.

`records.json` lists, for each word, its SHA-256 (for a plan, the SHA-256 of the word it rebuilds to), the checker that passed it, how it was found, and where it was posted.

## License

The words and plans here are released under [CC0 1.0](LICENSE) (public domain dedication).
The Detour format belongs to the Superpermutation Almanac, and the plan tools to their authors.
