# Concept Recognition


***
:construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction:

This feature is currently under Pull Request review as is not yet available on the default branch.

:construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction: :construction:
***

Deploying LFS with *docker-compose* includes a [ccmbioinfo/NeuralCR](https://github.com/ccmbioinfo/NeuralCR) container. The API for the *NeuralCR* service is made available under `/ncr/` but only if the querying user has authenticated themselves with *LFS* as **admin**.

## Annotating Text

To obtain concept annotations of a given medical text, issue a **GET** request to `/ncr/annotate/?` with the following parameters:

- `text`: The unstructured text to annotate.
- `model`: The concept recognition model trained by the given ontology. The default installation provides:
  - `HPO` - [Human Phenotype Ontology](https://hpo.jax.org/app/)
  - `MONDO` - [Monarch Disease Ontology](https://www.ebi.ac.uk/ols/ontologies/mondo)

#### Example

`GET /ncr/annotate/?text=The+patient+has+diabetes&model=HPO`

## Finding Related Concepts

To obtain a ranked list of top concept ontology classes from a selected ontology that best match a given term, issue a **GET** request to `/ncr/match/?` with the following parameters:

- `text`: The input concept to find matches for.
- `model`: The concept recognition model trained by the given ontology. The default installation provides:
  - `HPO` - [Human Phenotype Ontology](https://hpo.jax.org/app/)
  - `MONDO` - [Monarch Disease Ontology](https://www.ebi.ac.uk/ols/ontologies/mondo)

#### Example

`GET /ncr/match/?text=lung+cancer&model=HPO`