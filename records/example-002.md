---
title: "Example-002: The Corridor"
summary: A corridor whose length changes with the number of people inside.
category: Euclid
order: 2
facts:
  - label: Class
    value: Euclid
  - label: Testing clearance
    value: SC-2
  - label: Risk
    value: Moderate
  - label: Escort
    value: 1 guard
---
## Description

A service corridor that measures 12 meters when empty and grows longer with each person who walks in.

## Containment

Both doors stay locked. No more than four people may enter at a time.

## Discoveries

- Objects alone do not change its length.
- It returns to 12 meters a few seconds after the last person leaves.
