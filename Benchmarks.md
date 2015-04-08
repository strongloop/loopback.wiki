# Benchmarks

## Issue

Various reports have been coming in regarding LoopBack memory leaks, performance issues, etc. At this time, we do not have sufficient insight into which particular areas or high level overviews on which areas need attending to.

## Purpose

The purpose of this Wiki is to gather the team's thoughts on how to approach the issue of benchmarking from various angles.

## Ideas

- Multiple depths
  - Module level
    - Each connector
    - Juggler
    - Remoting
  - Integration level
    - LoopBack
- Each repo will contain a `benchmarks` dir
- Performance area coverage
   - CPU
   - Memory usage

## Strategy

### Questions

- Which repos do we cover?
- Which repos do we start with?

### Actionable Items

- [ ] Create a `benchmarks` directory in each LoopBack related repo for module level benchmarks