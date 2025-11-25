# AI Copilot Instructions - Strafrechtketen Ecosystem

## Project Overview

This is a **semantic knowledge ecosystem** for the Dutch criminal justice system (strafrechtketen). It models legal domain concepts using RDF/Turtle format with a three-tier semantic architecture aligned with the **Dutch MIM standard**.

## Architecture: Three-Tier Semantic Stack

The project separates concerns across three directories, each handling domain-specific aspects:

### 1. **CIM/** - Conceptual Information Model (MIM-based)
- Maps domain concepts to the **MIM metamodel** (Metamodel for Information Modeling)
- Uses `mim:Objecttype`, `mim:Relatietype`, `mim:Eventtype` to define data structures
- Links to ontology (`mim:duidtAan`) and concept scheme (`mim:heeftBegrip`)
- **Example**: `cim/srk/srk-cim.ttl` defines `NatuurlijkPersoonOT` (natural person object type)

### 2. **ONT/** - Domain Ontology (gUFO-based)
- Defines semantic meaning using **gUFO** (Generalized Unified Foundational Ontology)
- Classifies concepts: `gufo:Kind` (substance), `gufo:Role`, `gufo:Event`, `gufo:Relator`
- Establishes relationships: `gufo:mediates`, `gufo:bringsAbout`
- **Example**: `ont/srk/srk-ont.ttl` defines legal events like `Verdenking` (suspicion) as a `gufo:Relator` that mediates suspect and criminal act

### 3. **VOC/** - Concept Scheme (SKOS-based)
- Vocabulary/thesaurus using **SKOS** (Simple Knowledge Organization System)
- Provides human-readable labels (`skos:prefLabel`) in Dutch
- Cross-references ontology via `skos:exactMatch`
- **Example**: `voc/srk/srk-voc.ttl` defines multilingual concept terms linked to ontology

**Critical data flow**: CIM → ONT → VOC (each layer builds on the previous)

## Multi-Domain Structure

Each domain has parallel structure across all three tiers:
- **SRK** (Strafrecht - Criminal Law): Primary criminal justice concepts
- **CJIB**: Traffic law enforcement
- **DJI**: Prison service
- **OM**: Public prosecution
- **Politie**: Police
- **UFO**: Foundational ontology layer (gUFO)

## Coding Patterns & Conventions

### Prefix Declaration
Always declare all required prefixes at file start:
```turtle
@prefix srkvoc: <https://data.justitie.nl/voc/srk/srk-voc#> .
@prefix srkont: <https://data.justitie.nl/ont/srk/srk-ont#> .
@prefix cim: <https://data.justitie.nl/cim/srk/srk-cim#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix gufo: <https://nemo-ufes.github.io/gufo/> .
@prefix mim: <https://docs.geostandaarden.nl/mim/def#> .
```

### Naming Conventions
- **CIM**: Suffix with `-OT` (object type), `-RT` (relation type), `-ET` (event type)
- **ONT**: Use PascalCase concept names (e.g., `Verdachte`, `StrafbaarFeit`)
- **VOC**: Match concept names to ONT, use camelCase with prefix

### Semantic Linking Pattern
Each layer references the layer below:
1. **CIM references ONT**: `mim:duidtAan def:ConceptName`
2. **ONT uses gUFO types**: `a gufo:Kind | gufo:Role | gufo:Event | gufo:Relator`
3. **VOC references ONT**: `skos:exactMatch srkont:ConceptName`

### Event Modeling
Use gUFO event patterns for temporal/causal relationships:
```turtle
def:Aanhouding a gufo:Event ; 
    gufo:bringsAbout def:Verdenking .  # Event causes state change
```

## Domain-Specific Notes

### Strafrecht (SRK) Core Concepts
- **Verdachte** (Suspect): A `gufo:Role` - not a primary substance, but a role someone plays
- **Verdenking** (Suspicion): A `gufo:Relator` - mediates between suspect and criminal act
- **Aanhouding** (Arrest): A `gufo:Event` - triggers the suspicion relationship
- **StrafbaarFeit** (Criminal Act): Core substance (`gufo:Kind`)

## Development Workflow

### File Organization
- Keep CIM, ONT, VOC aligned by domain folder
- Follow existing domain boundaries (cjib/, dji/, om/, politie/, srk/)
- Use consistent naming: `{domain}-cim.ttl`, `{domain}-ont.ttl`, `{domain}-voc.ttl`

### Validation Approach
- Turtle syntax: Valid RDF triple format with proper prefix usage
- Semantic coherence: Verify CIM→ONT→VOC linking chain is complete
- Domain alignment: Check new concepts fit established gUFO patterns

### Adding New Concepts
1. **Define in ONT first** with appropriate gUFO type
2. **Create CIM mapping** using `mim:Objecttype/Relatietype/Eventtype`
3. **Add VOC term** with Dutch labels and `skos:exactMatch` link

## Key Files to Reference

- **CIM Foundation**: `cim/srk/srk-cim.ttl` (demonstrates MIM pattern)
- **Ontology Reference**: `ont/srk/srk-ont.ttl` (shows gUFO usage)
- **Vocabulary Reference**: `voc/srk/srk-voc.ttl` (SKOS pattern)
- **UFO Base**: `voc/ufo/gufo-voc.ttl` (foundational concepts)

## Common Tasks

**Adding a new legal concept to SRK**:
- Add to `ont/srk/srk-ont.ttl` with `gufo:Kind/Role/Event`
- Map in `cim/srk/srk-cim.ttl` with `mim:duidtAan`
- Define in `voc/srk/srk-voc.ttl` with `skos:exactMatch`

**Understanding concept relationships**:
- Trace `gufo:mediates` for n-ary relationships
- Check `gufo:bringsAbout` for causal event chains
- Use `skos:exactMatch` to find linked terminology

## Language Note
Dutch is used throughout for labels and documentation. Prefixes use English (`def`, `kb`, `gufo`) but concept names are Dutch (e.g., `Verdachte`, `Verdenking`, `StrafbaarFeit`).
