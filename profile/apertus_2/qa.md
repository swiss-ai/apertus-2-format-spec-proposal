# Apertus 2 Profile: Questions and Answers

This living Q&A explains the [Apertus 2 profile](apertus_2.md), drawing on
team questions and GitHub issues. The initial answers summarise the profile
discussions; add source issue links as further questions are resolved.
The profile remains the source of requirements. See the
[maintenance convention](../../README.md#profile-questions-and-answers).

## Table of Contents

- [What is the difference between the format and a profile?](#what-is-the-difference-between-the-format-and-a-profile)
- [Does the model have to wait for another user turn?](#does-the-model-have-to-wait-for-another-user-turn)
- [Why do inputs enter only after wait?](#why-do-inputs-enter-only-after-wait)
- [Does the model see its earlier reasoning?](#does-the-model-see-its-earlier-reasoning)

## What is the difference between the format and a profile?

The [format](../../spec.md#part-i-the-format) defines message envelopes,
control tokens, and generation mechanics. A profile selects message types,
headers, payload conventions, trust ranks, and interaction rules for a model.
See [what a profile defines](../../spec.md#6-what-a-profile-defines).

## Does the model have to wait for another user turn?

No. Although inputs enter only before the first burst and after `<|wait|>`
(mid-burst insertion at `<|/out|>` boundaries is deferred to a later
revision), any queued input can resume the model after `<|wait|>`,
including a `result`, `host` notice, or `document`, without waiting for
another `user` turn. When several inputs are ready together, the harness
delivers them in category order (`host`, `result`, `document`, and `user`),
with first-in, first-out (FIFO) arrival order within each category. See
[Bursts and Delivery Order](apertus_2.md#bursts-and-delivery-order).

## Why do inputs enter only after wait?

Delivering queued inputs after `<|wait|>`, with tool results before user
messages (and FIFO order within each category), is widely supported across
standard serving engines, inference libraries, and agent harnesses. Current
serving defaults and libraries do not insert inputs into a running
generation, so requiring mid-burst input would mean training the model for a
case that standard stacks do not support. Keeping `v1` simple lets supervised
fine-tuning (SFT) and reinforcement learning (RL) focus on the standard
post-`<|wait|>` case, while leaving mid-burst insertion open for a later
revision. See
[Bursts and Delivery Order](apertus_2.md#bursts-and-delivery-order).

## Does the model see its earlier reasoning?

Yes. Apertus 2 keeps every think message in context, including those from
earlier turns. The post-training team decided this on 2026-10-21: keeping
each conversation as one sample simplifies SFT and RL, and the model can
reuse options it already explored. Deployments that need to reclaim context
compact it instead. See
[Context and Memory Policy](apertus_2.md#context-and-memory-policy).
