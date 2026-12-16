[![CI tests](https://github.com/emmo-repo/domain-crystallography/actions/workflows/ci_tests.yml/badge.svg)](https://github.com/emmo-repo/domain-crystallography/actions/workflows/ci_tests.yml)
[![Docs](https://github.com/emmo-repo/domain-crystallography/actions/workflows/cd_ghpages.yml/badge.svg)](https://emmo-repo.github.io/domain-crystallography/)
[![DOI](https://zenodo.org/badge/357254456.svg)](https://zenodo.org/badge/latestdoi/357254456)



Crystallography Domain Ontology
===============================
A crystallography domain ontology based on [EMMO][1] and the [CIF core][2] dictionary.
It is implemented as a formal language.


Status
------
- [ ] Proposal
- [X] accepted, under development
- [ ] official

This domain ontology is work-in-progress (WIP), it is in the process
of being accepted as a task group by the EMMC.

* Application submitted: 15 June 2020
* Application accepted on: TBD


Imported Ontologies
-------------------
This ontology builds on top of EMMO. See the following table for version
compatibilies:

| Crystallography | [EMMO][1] | Status |
| --------------- | --------- | ------ |
| 0.1.0           | 1.0.4     | Development | 
| 0.0.1           | 1.0.0-beta (and [CIF ontology][2] 0.1.0) | Development |

From version 0.1.0 the CIF ontology is no longer imported, since it is not yet
available for EMMO 1.0.4. It will be added back when it is. The links to the
CIF core dictionary are kept as annotations (`cifLabel` and `cifMatch`).



Obtaining the Crystallography Domain Ontology
---------------------------------------------
The Crystallography Domain Ontology can be accessed or opened in Protege
using its IRI

    https://w3id.org/emmo/domain/crystallography

or a specific version, e.g. https://w3id.org/emmo/domain/crystallography/0.1.0.

It can also be cloned from its [GitHub repository][3].  With [ssh
access to GitHub][github-ssh] set up, the Crystallography Domain
Ontology can be cloned with

    git clone git@github.com:emmo-repo/domain-crystallography.git

With [EMMOntoPy](https://github.com/emmo-repo/EMMOntoPy) it can be loaded with

```python
from ontopy import get_ontology

# Loading crystallography from local repository
cryst = get_ontology('/path/to/crystallography.ttl').load(url_from_catalog=True)

# Loading crystallography from web
cryst = get_ontology('https://w3id.org/emmo/domain/crystallography').load()
```


Documentation
-------------
The documentation of the Crystallography Domain Ontology is published at
https://emmo-repo.github.io/domain-crystallography/.

It is generated with `ontokit` from [EMMOntoPy](https://github.com/emmo-repo/EMMOntoPy).
The configuration is in `.ontokit_conf.yml`.

To build the documentation locally (output in `public/`):

```sh
pip install "EMMOntoPy[ontokit]"
ontoconvert -sawe --namespace="emmo:https://w3id.org/emmo#" \
    --namespace="cryst:https://w3id.org/emmo/domain/crystallography#" \
    --base-iri="https://w3id.org/emmo/domain/crystallography#" \
    --iri="https://w3id.org/emmo/domain/crystallography" \
    crystallography.ttl build/crystallography.ttl
ontokit docs --iri-regex=https://w3id.org/emmo/domain/crystallography .
```


Repository content
------------------
- `crystallography.ttl`: the ontology.
- `crystallography-dependencies.ttl`: imports the ontologies that
  crystallography depends on (EMMO 1.0.4).
- `catalog-v001.xml`: maps the IRIs to the local files, for Protégé and EMMOntoPy.
- `.ontokit_conf.yml`: configuration for `ontokit`.
- `.github/workflows/`: CI tests (`emmocheck`), publishing of the
  documentation to GitHub Pages and release of new versions.


Attributions and credits
------------------------
The Crystallography Domain Ontology is developed and maintained by the
[EMMC][EMMC] Crystallography Domain Ontology Task Group within the [EMMC Focus
Area Interoperability][EMMC-interoperability].

### Contributors
- Jesper Friis, SINTEF
- Francesca Lønstad Bleken, SINTEF
- Casper Welzel Andersen, EPFL

### Projects
- Demystify ontologies - Internal project at [SINTEF](https://www.sintef.no)
- [OntoTrans](https://ontotrans.eu/);
  Grant Agreement No: 862136
  <img src="https://ontotrans.eu/wp-content/uploads/2020/05/ot_logo_rosa_gro%C3%9F.svg" height="50">
- [MarketPlace](https://www.the-marketplace-project.eu/);
  Grant Agreement No: 760173
  <img src="https://www.the-marketplace-project.eu/content/dam/iwm/the-marketplace-project/images/MARKETPLACE_LOGO_300dpi.png" width="120">
- [BIG-MAP](https://www.big-map.eu/);
  Grant Agreement No: 957189
  <img src="https://avatars1.githubusercontent.com/u/72801303?s=200&v=4" height="50">
- DYNCAT;
  funded by the Research Council of Norway (FRIPRO) under grant agreement 356805 .


License
-------
The crystallography domain ontology is released under the [Creative
Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license (CC BY 4.0).


[1]: https://github.com/emmo-repo/EMMO
[2]: https://github.com/emmo-repo/domain-cif
[3]: https://github.com/emmo-repo/domain-crystallography
[github]: https://github.com/
[github-ssh]: https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
[EMMC]: https://emmc.eu/
[EMMC-interoperability]: https://emmc.eu/activities/emmc-focus-areas/interoperability
