# Exact conjugation of three or more parallel targets

Local research note, 30 December 2026 UTC. **Author:** RuoyuLiu

[Read the 12-page paper](targets.pdf) or inspect the [source](targets.tex). Theorem 4 strengthens the dimension-dependent sufficient condition in Theorem 3. All targets use the same unknown unitary. Parallel describes the tensor product to be implemented. Queries may be interleaved with known gates. Known gates are X, CNOT, Toffoli and the tensor square of the Hadamard. Every additional qubit must be returned to zero.

## Reproduction

Unzip, then run Python 3.11 or later with assertions enabled.

~~~text
python -B verify.py
~~~

The entry point checks the file manifest and runs six standard-library tests covering single-target local identities, amplification, interleaving, the two-group construction, the signed three-group identities and the projection argument. The mathematical proofs cover arbitrary powers of two. The finite tests do not construct a full practical circuit for multiple targets. The proof leaves the clean cost of two targets open for dimensions of eight and higher.

The PDF is included. The LaTeX source uses standard math packages and optional local Times font files with a fallback. No fonts are distributed.
