# Changelog

## December 22, 2026 — Version 1.5

This update comes from using Open D3 on a real product and building an AI dev factory with it.

### Fixed
- lessons are now saved where Discovery and the Orchestrator read them
- specs now have one location: `.ai/[product]/plans/active/`
- removed references to a setup script and templates that weren't included
- removed fixed model names, which went out of date

### Added
- the spec skill, with mini specs for small changes and a way to correct a spec that proves wrong
- build rules: wrong code goes back to the build, wrong specs go back to the spec
- one fix attempt before a person steps in
- "couldn't run the tests" now counts as a fail
- protected areas that always need a person's review
- file templates for setup

### Changed
- three gates can't be skipped: spec approval, tests really passing, and protected area review
- all other gates are flexible, and skips are logged
- tracking files are optional, except in enterprise mode
- everything now ships in one file, `open-d3-framework.skill`, with a [guide](docs/open-d3-skill-guide.md)

## December 21, 2026 — AI Dev Factory Guide

- added a guide to building an AI dev factory with four agents
- updated the README with a Guides section and the current repository structure

## May 16, 2026 — Open D3 Framework Evolution

### Framework Packaging
- transitioned from loosely connected standalone skills toward a unified Open D3 framework package
- introduced bundled companion skill resolution within the framework package
- improved portability and framework consistency through embedded workflow references and supporting knowledge

### Philosophy Alignment
- aligned framework language around Open Discovery-Driven Delivery (Open D3)
- reinforced Delivery Zero concepts and execution risk reduction
- increased emphasis on:
  - discovery
  - validation
  - iterative refinement
  - feedback loops
  - human-guided AI execution

### Workflow Improvements
- expanded prototype and validation positioning within the workflow lifecycle
- clarified separation between framework philosophy and orchestration behavior
- improved synchronization and orchestration workflow references

### Reference System Improvements
- expanded supporting workflow references for:
  - verification patterns
  - boundary testing
  - gate logic
  - context synchronization
  - feedback loop evolution
  - orchestration conflict handling

### Repository Updates
- updated README to reflect:
  - unified framework packaging
  - revised workflow lifecycle
  - Open D3 terminology alignment
  - Delivery Zero positioning
  - bundled framework direction

## December 21, 2026 — AI Dev Factory Guide

- added a guide to building an AI dev factory with four agents
- updated the README with a Guides section and the current repository structure

## May 16, 2026 — Open D3 Framework Evolution

### Framework Packaging
- transitioned from loosely connected standalone skills toward a unified Open D3 framework package
- introduced bundled companion skill resolution within the framework package
- improved portability and framework consistency through embedded workflow references and supporting knowledge

### Philosophy Alignment
- aligned framework language around Open Discovery-Driven Delivery (Open D3)
- reinforced Delivery Zero concepts and execution risk reduction
- increased emphasis on:
  - discovery
  - validation
  - iterative refinement
  - feedback loops
  - human-guided AI execution

### Workflow Improvements
- expanded prototype and validation positioning within the workflow lifecycle
- clarified separation between framework philosophy and orchestration behavior
- improved synchronization and orchestration workflow references

### Reference System Improvements
- expanded supporting workflow references for:
  - verification patterns
  - boundary testing
  - gate logic
  - context synchronization
  - feedback loop evolution
  - orchestration conflict handling

### Repository Updates
- updated README to reflect:
  - unified framework packaging
  - revised workflow lifecycle
  - Open D3 terminology alignment
  - Delivery Zero positioning
  - bundled framework direction
