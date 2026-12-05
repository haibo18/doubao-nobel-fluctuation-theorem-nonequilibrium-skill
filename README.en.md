# Fluctuation Theorems in Non-Equilibrium Statistical Mechanics: Jarzynski Equality, Crooks Theorem and Time-Reversal Symmetry of Entropy Production

- Date: 2026-12-05 21:09 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

The classical second law of thermodynamics is stated in ensemble-averaged form: the average work over a finite process is no smaller than the free-energy difference. Fluctuation theorems (FTs) extend this statement to the level of random fluctuations on finite time scales, arbitrarily far from equilibrium: in a microscopic system driven away from equilibrium, the probability distribution of entropy production (or dissipated work) obeys an exact time-reversal symmetry, and fluctuations that appear to violate the second law are suppressed exponentially.

Milestones and key researchers:

- In 1993, Evans, Cohen and Morriss proposed the steady-state entropy-production fluctuation theorem from shear-flow molecular-dynamics simulations; in 1994 Evans and Searles gave a formal proof of the transient fluctuation theorem.
- In 1995, Gallavotti and Cohen proved the steady-state fluctuation theorem under the chaotic hypothesis (Phys. Rev. Lett. 74, 2694, 1995).
- In 1997, Christopher Jarzynski (Distinguished University Professor, University of Maryland, College Park) derived an equality relating non-equilibrium work to an equilibrium free-energy difference (Phys. Rev. Lett. 78, 2690–2693, 1997); this work received the 2019 APS Lars Onsager Prize, and Jarzynski was elected to the US National Academy of Sciences in 2020.
- In 1998, Gavin E. Crooks (University of California, Berkeley; thesis advisor David Chandler) derived the Crooks fluctuation theorem relating forward and reverse trajectory probabilities; the Jarzynski equality follows as a corollary.
- Experimental verification: Wang et al. (2002) observed the fluctuation relation with a colloidal particle trapped by optical tweezers; Collin, Ritort, Jarzynski, Smith, Tinoco and Bustamante verified the Crooks theorem and recovered RNA folding free energies in Nature 437, 231–234 (2005).

This line of work extends equilibrium statistical mechanics to finite-rate processes and underpins single-molecule biophysics, artificial molecular machines, nanoscale-system thermodynamics and free-energy computation.

## Proposition

Core open statement: for a microscopic stochastic process driven from equilibrium state A to equilibrium state B, the probability distribution of the non-equilibrium work W satisfies:

- Jarzynski equality: ⟨ exp(-β W) ⟩ = exp(-β ΔF), where β = 1/(k_B T) and ΔF is the free-energy difference between the two equilibrium states; Jensen's inequality recovers the Clausius inequality ⟨W⟩ ≥ ΔF.
- Crooks relation: P_F(W) / P_R(-W) = exp[β(W - ΔF)], the ratio between the forward probability of dissipated work W and the reverse probability of reverse work -W being given by an exponential factor.
- More generally, the entropy production σ obeys P(+σ)/P(-σ) ≈ exp(τ σ), quantifying how time-reversal symmetry is broken in a non-equilibrium steady state.

The Lean 4 file currently registers only an open-goal stub. A rigorous formalization of these equalities, a unified proof across continuous stochastic dynamics and Markov chains, and the corresponding statements for quantum fluctuation theorems remain unfinished work.

## Expected Contribution

Once formalized and generalized, the results can provide an auditable statistical-mechanics foundation for small-system and information thermodynamics; give strict inequality and equality bounds for work/free-energy measurements in single-molecule stretching, molecular machines and nanodevices; and serve as a formal reference for non-equilibrium steady states, quantum heat engines and the energetic cost of information erasure.

## Limits and Risks

- Existing theorems typically rest on microscopic reversibility, Markovianity or a chaotic hypothesis; the boundary of their generalization to memory-bearing, non-Markovian, strongly correlated or quantum open systems is still under study.
- Fluctuation theorems are statistical relations and do not violate the second law; rare reverse fluctuations are exponentially suppressed and cannot support a macroscopic perpetual-motion machine.
- The cloud runtime has no Lean toolchain or Mathlib cache; a successful lake build is not guaranteed, and the sorry in Topic.lean does not mean the proof is complete.
- The award-track framing here is a selection judgment based on public visibility, impact and existing honors (Onsager Prize, NAS membership, etc.); it is not a forecast of a prize and does not represent original scientific findings.

## References

- C. Jarzynski, "Nonequilibrium equality for free energy differences", Phys. Rev. Lett. 78, 2690–2693 (1997), DOI: 10.1103/PhysRevLett.78.2690 — https://doi.org/10.1103/PhysRevLett.78.2690
- UMD Physics, Christopher Jarzynski biography (Onsager Prize 2019, NAS 2020) — https://umdphysics.umd.edu/people/faculty/current/itemlist/tag/ai.html
- National Academy of Sciences, Christopher Jarzynski biosketch — https://www.nasonline.org/member-directory/members/20049453.html
- G. E. Crooks, "Entropy production fluctuation theorem and the nonequilibrium work relation for free energy differences", arXiv cond-mat/9901352 — https://arxiv.org/pdf/cond-mat/9901352
- ETH Zürich lecture notes, Fluctuation theorems (Gallavotti-Cohen, PRL 74, 2694, 1995) — https://edu.itp.phys.ethz.ch/fs09/ism/Beaud.pdf
- ANU Open Research Repository, Chapter 3: The Fluctuation Theorem (Evans, Cohen, Morriss 1993; Evans and Searles 1994) — https://openresearch-repository.anu.edu.au/bitstream/1885/46235/22/05chapter3.pdf
- Royal Society Biographical Memoirs, David Chandler (Crooks thesis advisor; Jarzynski/Crooks lineage) — https://royalsocietypublishing.org/rsbm/article/doi/10.1098/rsbm.2019.0046/116086/David-Chandler-15-October-1944-18-April-2017David
- Collin et al., "Verification of the Crooks fluctuation theorem and recovery of RNA folding free energies", Nature 437, 231–234 (2005).

## Repository Structure

- README.md: Chinese abstract (this repository's Chinese document).
- README.en.md: English abstract, section-aligned with the Chinese document.
- Topic.lean: Lean 4 open-conjecture stub in namespace NobelDaily.
- lakefile.toml: Lake project configuration; lean_lib named NobelDaily.
- lean-toolchain: Lean 4 toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores .lake, *.olean, *.ilean, lake-manifest.json, .lakebuild.
- CHANGELOG.md: version change log, bilingual.

## License

Code and documentation in this repository are licensed under Apache-2.0; factual statements rely on the public sources listed in References.
