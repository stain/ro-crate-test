# Note taking Profile

| | |
|---|---|
| Version | 0.1 (draft) |
| Identifier | `https://stain.github.io/ro-crate-test/0.1` (TODO: register a w3id permalink before the first release, and use it here and in the Profile Crate) |
| Status | Draft |
| Authors | [Stian Soiland-Reyes](https://orcid.org/0000-0001-9842-9718) |
| Licence | [Apache License 2.0](https://spdx.org/licenses/Apache-2.0) |
| Profile Crate | [`profile/ro-crate-metadata.json`](profile/ro-crate-metadata.json) |
| Rules | [machine-actionable rules](https://stain.github.io/ro-crate-test/profile/rules/) generated from the Profile Crate |
| Repository | <https://github.com/stain/ro-crate-test> |

## Overview

The Note taking Profile is a profile of [RO-Crate 1.3](https://w3id.org/ro/crate/1.3)
for **lab notes taken while working with biological samples**. A crate that
follows it packages one or more notes, each a file that says who took it, when,
and which samples it is about, so that the notes can be found, cited and
reused together with the samples they describe.

The key words MUST, SHOULD and MAY are used as in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

This profile is a draft. Parts that the authors are not sure about are marked
with `TODO:`.

## Intended use

- Researchers and technicians who keep notes about experiments or sampling on
  biological samples, such as water, tissue or DNA extracts, and want to share
  them as an RO-Crate.
- Repositories and tools that need to list the notes of a crate and the samples
  they mention.

The profile does not say how a note is written: a note is a file, such as
Markdown, plain text or PDF. TODO: decide whether to also support notes
written directly in the metadata (as a `Comment`), and whether the profile
should ask for structured protocol steps.

## Requirements

A crate conforms to this profile if it meets all the MUST requirements below.
Conforming crates also follow RO-Crate 1.3.

### Root data entity

1. The root data entity MUST have a `name`, a `description`, a `license`
   (a reference to a contextual entity describing the licence) and a
   `datePublished`.
2. The root data entity MUST list the profile's identifier,
   `https://stain.github.io/ro-crate-test/0.1`, in its `conformsTo`. The
   profile SHOULD also be described by a contextual entity of type
   `CreativeWork` and `Profile` with that `@id` and a `name`.
3. The root data entity MUST list at least one lab note (requirement 4) in
   its `hasPart`.

### Lab note

1. A lab note MUST be a data entity of type `File` that also has the type
   `NoteDigitalDocument`.
2. A lab note MUST have a `name`, an `encodingFormat` (a media type such as
   `text/markdown`), a `dateCreated` (an ISO 8601 date or date and time), and
   at least one `author` that is a `Person` entity.
3. A lab note SHOULD have `about` referencing the samples it describes, as
   `BioSample` entities (see below).

### Person

A `Person` that is the `author` of a note MUST have a `name`. An ORCID, if the
person has one, SHOULD be used as the `@id` of the `Person`.

### Biological sample

1. A sample described by a note SHOULD be a contextual entity of type
   `BioSample`. TODO: `BioSample` is a [Bioschemas](https://bioschemas.org/)
   draft type, not part of the RO-Crate 1.3 context; crates add
   `"BioSample": "https://bioschemas.org/terms/BioSample"` to their
   `@context`. Decide whether to require the Bioschemas BioSample profile with
   `conformsTo` on each sample, or to use another type.
2. A `BioSample` MUST have a `name`.
3. A `BioSample` SHOULD have an `identifier` (for example the lab or biobank
   identifier) and a `description` (for example the species, tissue and how
   it was collected).

## Terms

The profile defines no terms of its own. It uses
[schema.org](https://schema.org/) terms through the RO-Crate context, and the
`BioSample` type from Bioschemas. TODO: if the profile needs terms of its own,
for example for sample storage conditions, define them under
`https://stain.github.io/ro-crate-test/terms/` and never change their meaning.

## Validation

The Profile Crate describes the requirements above as
[MASP](https://github.com/Language-Research-Technology/ro-crate-masp) rules,
which are the source for the generated SHACL shapes and rules page. The
Markdown above is normative; the rules restate it for validators. To check a
crate:

```sh
npx --yes --package @crate-works/ro-crate-masp-validator@0.1.0 masp-validate \
  crate/ro-crate-metadata.json docs/profile/ro-crate-metadata.json
rocrate-validator validate --extra-profiles-path docs/profile/shacl -p note-taking-0.1 crate/
```

`masp-validate` counts only entities that pass their rules, so a note without
an author is reported as an error about the metadata descriptor that
transitively refers to it. The SHACL shapes report each entity that breaks a
rule. The rules cannot check that a note's file exists and has the stated
`encodingFormat`, or that a `BioSample` really is a biological sample.

## Examples

- [Lab notes about DNA extraction from pond water samples](examples/lab-notes/ro-crate-metadata.json)
  (valid): one note with its author and two samples.
- An invalid fixture, `tests/fixtures/note-without-author/` in the repository,
  breaks exactly one requirement: its note has no `author`.

## Licence

The specification, Profile Crate, terms and examples are licensed under the
[Apache License 2.0](https://spdx.org/licenses/Apache-2.0).
