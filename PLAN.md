# Shared encoder many heads

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Keep one frozen JEPA encoder on a GPU and serve many small per-robot or per-site prediction models on top.

## Has anyone done it?
Nearly. No company or paper was found that holds one frozen JEPA encoder and runs a separate small predictor per robot or site on top, but Dreamscale and Reactor already host customers' own tuned robot and world-action models, and research points to one shared predictor instead of many.

## What is still missing
Any seller or paper with many separate JEPA predictors on one shared encoder, any customer who has that many, and any test showing that separate predictors beat one shared predictor with a small per-robot input layer. Dreamscale's and Reactor's private setups were not visible.

## The simplest thing people would do instead
Train one predictor that is told which robot or site it is dealing with, as RoboJEPA does, or upload each tuned model to a pay-while-connected robot cloud.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
