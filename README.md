# Spinning Multipole Lab

Interactive companion to the PHY 614 (Classical Electrodynamics II, IIT Kanpur) lecture on
multipole radiation. Open the live page: **https://diptarkadas.github.io/phy614-multipole-lab/**

What it does:

- **Shape → moments:** build a nucleus from its Y<sub>ℓ0</sub> weights (β₂, β₃, β₄) and see Q₀,
  B(E2), B(E3) and the rigid-body moment of inertia, with every equation shown with live numbers.
- **Moments → radiation:** a spinning (ℓ, m) multipole radiates at ω = mΩ; animated spiral fields
  and the line spectrum a distant detector would record.
- **Real data → shape:** the ¹⁵²Dy superdeformed band (ENSDF) worked through six steps, from the raw
  CSV rows to a 1.88 : 1 spheroid; a pear-shaped ²²⁴Ra; the Crab pulsar as a rotating magnetic dipole.

The page, its figures and its numerical analysis were generated with AI tools (Claude Code).

Data: ENSDF evaluations via the IAEA LiveChart API; ATNF Pulsar Catalogue v2.6.1. References:
Twin et al., PRL 57, 811 (1986); Bentley et al., PRL 59, 2141 (1987); Gaffney et al., Nature 497,
199 (2013); Lyne et al., MNRAS 446, 857 (2015).

Single self-contained `index.html`; three.js and MathJax load from cdnjs, so an internet
connection is needed.
