# First Principles Deconstruction Guide

## 1. Five Questions to Expose Fake Constraints

1. *"If we were starting from scratch today with zero legacy code/ops, would we build this step?"*
2. *"What is the theoretical minimum cost/time if we only paid for raw inputs?"*
3. *"Which part of this workflow exists only to compensate for a broken upstream step?"*
4. *"Is this a hard legal/physical limit, or just 'industry best practice' from 10 years ago?"*
5. *"What happens if we delete this entire requirement?"*

## 2. First Principles vs. 5 Whys

- **5 Whys** digs down to find the *root cause* of a bug or failure.
- **First Principles** strips away *conventions* to find the *building blocks* for a new design.
