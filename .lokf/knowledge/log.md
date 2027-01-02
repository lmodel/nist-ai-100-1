# Change Log

## 2027-01-02

* **Changed**: the Removed section of CHANGELOG.md names two importers of the old module, lmodel/nist-ai-600-1 and lmodel/nist-ai-rmf, and says nothing of a profiles module; the concept follows.
* **Changed**: README.md's Mappings section now also names a profile's `related_mappings` to OSCAL; the concept follows.
* **Changed**: SECURITY.md names two release assets, not three; the concept drops the Copilot skill zip it no longer mentions.
* **Changed**: the workflow's header comment now says the schedule fires every day and a run goes ahead on one repository-specific weekday, not fixed to Monday; the concept follows.
* **Changed**: the workflow's header comment and its cron line now say the check runs each day, not each week; the concept follows.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The knowledge website workflow, the documentation site and the knowledge sources map describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `nist-ai-100-1.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-05

* **Changed**: Upstream watch (upstream-watch.yaml). The script now limits a redirect's host and the size of a download.
* **Prose**: reworded 1 concept body in plain English after reading all 48. No fact, link, number or frontmatter changed.
* **Removal**: the sidecar's first example service.
* **Removal**: the sidecar's second example service.
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Build and test (main.yaml).
* **Added**: Release.
* **Added**: Documentation site.
* **Added**: Adapt copy.
* **Added**: AI covenant.
* **Added**: Security policy.
* **Added**: Generated artefacts.
* **Added**: Regenerate and test.
* **Added**: Neighbours' adapt copies.
* **Added**: Example data.
* **Added**: NIST AI 100-1, the AI RMF 1.0.
* **Added**: NIST's catalog of the AI RMF in OSCAL.
* **Added**: The NIST AI RMF Playbook.
* **Added**: nist-ai-100-1 LinkML schema.
* **Added**: Base module.
* **Added**: Foundations module.
* **Added**: AI RMF Core module.
* **Added**: Profiles module.
* **Added**: The catalogue.
* **Added**: Copy of the upstream.
* **Added**: Where NIST's catalog departs from the publication.
* **Added**: The schema's adapt copy.
* **Added**: GOVERN 1.1.
* **Added**: Where each part comes from.
* **Added**: Modelling choices.
* **Added**: What the publication lists and what an adopter records.
* **Added**: Scope.
* **Added**: Mappings.
* **Added**: AI RMF.
* **Added**: Function.
* **Added**: Subcategory.
* **Added**: Trustworthiness characteristic.
* **Added**: AI actor.
* **Added**: Playbook.
* **Added**: AI RMF profile.
* **Added**: Residual risk.
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Rebuild the catalogue.
* **Added**: Move to another edition.
* **Added**: Licence and attribution.
* **Added**: Knowledge sources map.
* **Initialization**: Scaffolded the LOKF bundle for nist-ai-100-1 with placeholder
  services. Real concepts to follow.
