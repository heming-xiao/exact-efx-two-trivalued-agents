# Exact EFX for Additive Chores with Two Tri-Valued Agents and an Unrestricted Third Agent

**Heming Xiao** · Independent Research · Preprint v1.0 · 15 December 2026

[Read the paper (PDF)](efx_two_trivalued_agents.pdf) · [LaTeX source](efx_two_trivalued_agents_tex.zip) · [Reproduction archive](efx_two_trivalued_agents_reproduction.zip) · [SHA-256 checksums](SHA256SUMS.txt)

## Result

Consider three agents dividing any finite number of indivisible chores with nonnegative additive costs. Two agents each use at most three distinct costs for individual chores. Their prices and rankings may differ. The third agent may assign a different cost to every chore.

The paper gives a computer-assisted proof that a complete EFX allocation exists under these assumptions. Each chore goes to exactly one agent. After removing any one chore from their own bundle, each agent values the remaining work at no more than either other bundle, using their own costs throughout. This includes removing a chore that costs its owner zero.

## Reproduction

Extract the reproduction archive into a new directory. From the extracted `efx-two-trivalued-agents` folder, run the following with Python 3.13.

```sh
python -B -X utf8 reproduce.py check
```

This checks the internal manifest, selected certificates and recorded results. For a full computational replay, follow the dependency instructions in the archive README and run `python -B -X utf8 reproduce.py replay`. The README also gives separate instructions for the Lean checks.

## Verification status

The proof combines mathematical arguments and computational checks. Lean 4.36.0 covers a conditional restoration lemma and related results. The full theorem has not been formalized in Lean. An independent end-to-end replay of the complete archive and external human review of the proof remain outstanding.

## Contributions

Heming Xiao directed the work of the AI agents and oversaw computational verification. OpenAI Codex agents developed the mathematical proof, implemented the verification code, formalized key lemmas in Lean, and drafted the manuscript.

## Citation and reuse

Heming Xiao (2026). *Exact EFX for Additive Chores with Two Tri-Valued Agents and an Unrestricted Third Agent*. Preprint, version 1.0. [https://doi.org/10.5281/zenodo.25239391](https://doi.org/10.5281/zenodo.25239391)

You may download and cite the work, make local copies and run or modify the code locally to check the results. Please cite the author and version when reporting results based on this release. Public redistribution or sharing adaptations requires separate permission from the relevant rights holder. Third-party licenses, previously granted permissions and uses permitted by law remain unaffected.
