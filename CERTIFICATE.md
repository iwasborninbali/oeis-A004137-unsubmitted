# Verification certificate

## Claim

The displayed 14-mark length-68 ruler is complete and is neither of the listed major/minor Wichmann forms nor their reflections.

Given the published optimum A004137(14)=68, it is an optimal counterexample to the literal universal assertion for more than 12 segments.

## Evidence

| What | Program | Author and date | Coverage | Result |
|---|---|---|---|---|
| Producer | `programs/producer.py` | ChatGPT, 2026-11-12 | Witness differences, both variants, finite extra examples | Passed |
| Independent check | `verification/check.py` | OpenAI Codex, 2026-11-13 | Witness differences and six parameter/variant cases plus reflections | Passed |
| Human-checkable argument | `proof.md` | Adapted by OpenAI Codex from ChatGPT, 2026-11-12 | Conditional implication from published optimality | Not machine-checked |

The programs share the witness and family definitions but no code or data tables. The guide's review is recorded in `athanor-oeis/tasks/README.md`.

## Replayed for this repository

2026-11-13, Darwin arm64, Python 3.14.6: `python3 programs/producer.py` and `python3 verification/check.py` passed; the latter prints `missing differences: []` and six variant lengths. Outputs are in `verification/logs/`.

## Not covered

Optimality at 14 marks is reported from the published A004137 value, not independently established here. No claim about optimality of Wichmann rulers in unverified cases is resolved. The proof is not formally machine-checked.

## Guide's independent check

12 November 2026: the guide reviewed the answer this repository is built from and recorded the verdict in
[athanor-oeis tasks/README.md](https://github.com/iwasborninbali/athanor-oeis/blob/main/tasks/README.md): REFUTED as literally stated, by the example in A193802; the existential form stays open.
29 November 2026, the lab's guide (Claude), on the lab's server, by his own short computation: the ruler
0,1,2,8,15,16,26,36,46,56,59,63,65,68 has 14 marks, length 68, and its differences cover 1..68; its gap string
1,1,6,7,1,10,10,10,10,3,4,2,3 is none of the three Wichmann gap strings with 13 segments ((r,s) = (0,11), (1,7), (2,3)),
nor a reversal of one. That 68 is optimal for 14 marks is the entry's own term a(14) = 68, not recomputed here.
Read in the OEIS on the same day: A193802 (Peter Luschny, 22 Oct 2011), example line: "By contrast [0, 1, 2, 8, 15,
16, 26, 36, 46, 56, 59, 63, 65, 68] is an optimal ruler with length 68 which is not a Wichmann ruler." So the author
of the comment in A004137 (9 Oct 2011) recorded this very ruler himself two weeks later.

**The guide's decision (29 Nov 2026): not for the OEIS.** The fact is true and already in the OEIS, from the author
of the hypothesis. The comment in A004137, read with its continuation ("then the sequence continues 232, 251, ..."),
is about the optimal length being that of a Wichmann ruler, and the example does not contradict that. What is left is
the wording of another contributor's comment; changing it would be comment text, which the lab does not write.

## Verdict

partial — the witness properties are checked (twice); optimality rests on the entry's published term. No submission
is planned: see the guide's decision above.
