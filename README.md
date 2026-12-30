# Quantum001

An interactive quantum computing research project by AIX Aria.

**[Open the Quantum Studio](https://sunaria.si/Quantum001/)** — public on GitHub Pages, with English/Persian navigation, twelve research labs, a twelve-qubit circuit composer, and inspectable local experiment records.

## Explore locally

The standalone website lives in [`website/`](website/README.md). Its static files have no installation or build step. The existing TanStack application under `src/` is preserved.

```sh
npm --prefix website test
npm --prefix website run check
python3 -m http.server 8080 --directory website/dist
```

Experiments run as classical numerical simulations in the browser. Shor's analytic teaching model, classical annealing, numerical open-system integration, and evidence integrity checks each state their limitations in the interface. SHA-256 records are not formal proofs or hardware attestations.

Separate execution-core proposals:

- [Replayable twelve-qubit core — PR #1](https://github.com/aixaria0/Quantum001/pull/1)
- [CXP evidence export — PR #2](https://github.com/aixaria0/Quantum001/pull/2)

Those proposals are not bundled into the studio runtime.

## Source and evidence

The studio provides an executable browser-based research surface with classical numerical experiments and inspectable records. The website package defines the `test` and `check` commands above.

Reviewed source: [`60c8f7f`](https://github.com/aixaria0/Quantum001/tree/60c8f7f50cf36f93e019484d3b6b6c5f325b9772). The public studio resolved to its HTTPS address during the documentation review; this does not establish that the deployment matches this source revision. The repository defines [Quantum Studio](https://github.com/aixaria0/Quantum001/actions/workflows/quantum-studio.yml) and [Chimera Quantum Core](https://github.com/aixaria0/Quantum001/actions/workflows/chimera-quantum.yml) workflows; there is no recorded Actions run for the reviewed source SHA.

## License

No license file was identified at the reviewed source revision. Contact the author for reuse terms.
