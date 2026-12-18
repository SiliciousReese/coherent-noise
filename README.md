# coherent-noise

This is a personal project in its early design phase.

A year from now, I may have something I can share with others as a privacy tool. Longer term, coordinated participation by multiple users may also make decoy signals harder to isolate than one person acting alone.

## Overview

Most privacy tools try to reduce data collection. This project explores the opposite layer: once commercial profiles already exist, can coherent decoy signals make those profiles less accurate, less confident, and less useful for advertising and recommendation systems?

The core idea is not random clicking. Random noise is easy to discount. The hypothesis is that a sustained, internally consistent decoy interest profile may be harder for systems to separate from real behavior, especially when it shares the same account, browser, device, or household identifiers as the profile it is meant to dilute.

As part of the project, I plan to document data sources and user information that should be considered for privacy, and to run controlled tests against ad providers to measure how effectively some of this data is currently used.

## Goals

- Make personal ad and recommendation profiles less reliable.
- Measure whether decoy activity changes inferred interests, recommendations, autocomplete, and ad explanations.
- Understand which identifiers actually join data across services.
- Design ephemeral profiles for signups and purchases so future data is easier to compartmentalize.
- Explore whether profile dilution could impose real costs on advertisers through worse targeting and wasted spend.

## Proposed architecture

    Persona engine
        |
        v
    Scheduler and rate limits
        |
        v
    Endpoint agent in a real browser or account context
        |
        v
    Measurement against baseline profiles

Later components may include:

- Persona engine: generates coherent decoy interests over time instead of isolated random actions.
- Endpoint agent: performs bounded, human-paced activity in a designated browser or account context.
- Home node: optional DNS, scheduling, and household-level controls.
- Measurement layer: tracks inferred topics, recommendations, search suggestions, and ad explanations before, during, and after an experiment.
- Containment layer: topic blocklists, daily caps, stop conditions, and separation from sensitive categories.

## Starting experiment

Before automation, run a small human-in-the-loop test:

1. Inventory accounts, devices, browsers, advertising IDs, location sources, purchase accounts, and inferred ad topics.
2. Build an identifier graph showing which sources can be joined by email, phone, device, payment token, address, login, or household IP.
3. Record a baseline of ad topics, recommendations, and search suggestions.
4. Choose one benign decoy interest cluster.
5. Perform a small number of coherent decoy searches and completed decoy video views each day.
6. Measure whether the decoy cluster appears in inferred interests, recommendations, autocomplete, or ad explanations.
7. Watch for discounting signals such as missing history entries, CAPTCHAs, rate limits, account warnings, or recommendations snapping back to baseline.

## Ephemeral profiles

A second track is preventing future data from joining cleanly:

- Throwaway profiles for one-off signups and low-value purchases.
- Durable pseudonymous profiles where recovery, reputation, or order history matters.
- Unique email aliases, guest checkout, separate browser containers

The goal is to reduce easy data joining.

## Risks and open design decisions

- Decoy activity may pollute recommendations enough to reduce everyday usefulness.
- Platforms may detect and discount the noise, or learn from it.
- Making open-web measurement unreliable could push advertisers further into logged-in walled gardens.
- Advertiser spend caused by invalid or low-quality signals may be credited back, reducing economic impact.
- The primary target profile, success metric, decoy cluster, and history-reset strategy are still undecided.

## Roadmap

Phase 0: project description, threat model, and data inventory template.

Phase 1: manual fourteen-day dilution experiment and measurement notes.

Phase 2: identifier graph template and baseline comparison tooling.

Phase 3: persona definitions and scheduling rules.

Phase 4: bounded endpoint prototype with strict caps and stop conditions.

Phase 5: public write-up of results, including negative results.

## Principles

- Measure before automating.
- Prefer coherent signals over random noise.
- Keep sensitive categories out of decoy profiles.
- Do not collect data about other people.
