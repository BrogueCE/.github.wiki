
THIS DOCUMENT IS STILL BEING DRAFTED - IT HAS NOT BEEN APPROVED BY THE MAINTAINERS
====


# Brogue CE Community-Driven Feature Development Process

Brogue CE Maintainers

Dec, 2026 - FIRST DRAFT

## BRIEF

Guidelines and process for new feature proposals to Brogue CE.

## OVERVIEW

The goal of Brogue CE is to maintain the Brogue experience across supported platforms, delivering bug-fixes, and improving quality-of-life for players over the long-term.

There has been no "official" statement about what (if any) new features might be accepted into Brogue CE, and no process by which to judge or select them.

This document is intended to introduce a process and invite the community to engage in the feature progression of Brogue CE.

## GAMEPLAY MODES

Brogue CE currently supports gameplay "modes" and "variants" allowing players to select among different gameplay experiences.  This system would be adjusted to incorporate additional settings for the process described below.

We believe this means, at a minimum, Brogue CE will support the following modes/variants `[NEW-SETTINGS]`:
- Classic mode for existing gameplay (roughly as it exists in v1.16)
- Standard mode for community-approved gameplay
- Experimental mode for gathering opinions on new features


# PROCESS BRIEF

    GOAL: Aim for "consensus" but settle on "consent";
      each voice must be heard and each concern answered.
      Not everyone will agree with the direction,
      but we should all agree to move forward.

## PHASE 1 - PROPOSAL & COMMENTARY

The Brogue CE maintainers will provide a template for new feature proposals `[BROGUE-RFC]`.  Community members (the proposal champions) will gather community feedback about the proposal via a public comment period, catalog concerns (and answer them), and generally push the process along.

    NOTE: The Brogue CE maintainers are NOT the champions of your proposal!

## PHASE 2 - SELECTION & IMPLEMENTATION

Popular proposals will be selected by the Brogue CE maintainers and marked as "approved for implementation" `[PROPOSAL-CRITERIA]`.

Someone will need to implement approved proposals and submit a PR to the Brogue CE GitHub repository.  The maintainers will provide example code with recommended patterns for feature integration `[EXAMPLE-CODE]`.

    NOTE: The Brogue CE maintainers are NOT the implementers for your proposal!

## PHASE 3 - EXPERIMENTAL AVAILABILITY

Every feature has a "forever cost" in keeping the game balanced, playable, and less-buggy.  We must weigh the cost of maintaining features against the community's appreciation of them.

To this end, new features will be explicitly ephemeral - they will be sunset after several versions.  The proposal's champions should continue to engage with the community base to collect opinions, concerns, and discuss the balance of the game under the new feature.

    NOTE: The Brogue CE maintainers are NOT the champions for your proposal!

## PHASE 4 - CONSENSUS TO JOIN STANDARD

As the sunset for a proposal approaches, the champions should collate community feedback on the proposal and request consensus.  The maintainers will provide a forum & process for this (likely a poll via GitHub `[POLL-STANDARD]`).

    NOTE: Once a proposal has joined standard, the Brogue CE maintainers accept the continued maintenance of the feature.

# FEATURE VELOCITY

If we set the bar at 1-in-10, then we might imagine 1-in-10 proposals make it to the experimental phase, and 1-in-10 of those become standard.

Over the last 7 years, Brogue CE has received roughly 1000 issues and PRs.  If all of these were proposals, we could expect to have seen 100 experimental features in that time (about 15 per year), while 10 would join standard (about 1 per year).

We feel this example sets an appropriate expectation for feature velocity, while not explicitly defining a limit.


# PROCESS DETAILS

    -- DRAFT -- DRAFT -- DRAFT --

    Details intended to answer expected questions over what is provided in the process brief.

    -- DRAFT -- DRAFT -- DRAFT --

## PROPOSAL

The Brogue CE maintainers will provide a template for a feature proposal which will need to be filled out over the course of the proposal's lifecycle `[BROGUE-RFC]`.  There's no time limit for filling out a proposal, but the process won't move forward without a completed proposal.  The proposal must be shared on the official platform where the Brogue CE maintainers can monitor and guide the design process `[OFFICIAL-PLATFORM]`.

Additionally, the maintainers will provide a document outlining feature recommendations and limitations to align designers’ concepts with the realities of the Brogue CE game engine `[FEATURE-GUIDE]`.

The template will guide proposal writers to include a description of the feature, why it should exist, how it benefits the game, why it meets the criteria for "Brogue-ness" `[BROGUE-LIKENESS]`, as well as answer for any concerns which are raised about the proposal by the community.  It should show that the designer of the feature has enough experience with Brogue gameplay and systems to imagine the potential pitfalls and have a ready answer to rebalance the systems affected.

A proposal needs a champion, someone who cares enough about the feature to be willing to drive it to completion.  It also requires flexibility to change and adjust the proposal as concerns are raised by the community.

    NOTE: It is expected that the Brogue CE maintainers will keep an eye on proposals and raise concerns early if the proposal would be dead-on-arrival for some technical reason.  Everyone's time is precious, let's keep each other honest about what's possible.

To proceed to the next step, a proposal will require (at minimum) `[PROPOSAL-CRITERIA]`:
- Completed template
- No fatal flaws
- Sufficient evidence that the champion(s) have engaged with the community to gather feedback
- Sufficient time has passed for that feedback to appear
- All concerns have been answered

## SELECTION

During the selection process, the Brogue CE maintainers will advise on how an implementation of the proposal might best integrate with the project.  This may require multiple rounds of edits, which may raise new concerns from the community, and so on.

Exact criteria haven't been defined, but here are some questions to expect `[SELECTION-CRITERIA]`:
- COMPLEXITY: How complex is the feature to implement?
- SYNERGY:    Does it work in synergy with existing systems in the Brogue codebase?
- BALANCE:    Does it shift the balance of a specific build or play style?
- OPTIONAL:   Can it be disabled without affecting "classic" gameplay?
- TESTABLE:   Can it be tested without having to play the game and spawn the feature?
- FLOW:       Does it require new UI interactions, alerts, or other interruptions?

## IMPLEMENTATION

As with any contribution to Brogue CE, someone will need to implement the feature and submit a PR (a Pull Request, the code that implements the feature).  Any PR associated with a proposal marked for implementation will be welcomed for review.  This also answers what happens to new feature PRs which are NOT associated with proposals marked for implementation - they will be rejected and the author pointed to this document.

    NOTE: The Brogue CE maintainers are NOT the implementers for your proposal!  We MAY choose to implement proposals, but it is best to assume that the "job" of Brogue CE maintainers is maintenance only.

Part of the implementation requirements will be to ensure the feature can be enabled and disabled without affecting classic mode gameplay, and that the existing tests continue to work `[TESTING]`.

## EXPERIMENTAL

Once a proposal is merged into Brogue CE, the next "minor" version release will contain that proposal as an opt-in feature for games started in experimental mode (a minor version is the "Y" in a version number "X.Y.Z").

Experimental features have a pre-designated sunset version. For example, if a feature is given a lifetime of two "minor" versions and becomes available in v1.17, it would remain in v1.18 and be removed in v1.19.

Sunsetting reduces the "forever cost" of maintaining an ever-growing set of new features.  It allows the Brogue CE maintainers a safety net if the feature proves to be unbalanced, buggy, or abandoned by its champions.

## STANDARD

Consensus to join standard is a much higher bar and will require evidence that:
- The community appreciates the feature
- It is used regularly
- It maintains game balance (not overly favoring one build or play style)
- Adequately meets the "Brogue-like" standard `[BROGUE-LIKENESS]`

    NOTE: Exact mechanics are not decided yet, but this step is likely to have some kind of voting process by the community `[POLL-STANDARD]`.

Proposals which do not pass the bar for standard MAY be given an extended sunset version if the maintainers feel that additional play-testing and community feedback could resolve the issues.

Proposals that are accepted into standard will be enabled by default for all games started in standard mode as of the next minor release, but players may explicitly opt-out of the feature in the first version.  This provides a safety valve if the larger audience finds issues that weren't caught during the experimental phase.

If all goes well, the opt-out flag will be removed in the next minor release.

## CLASSIC

It can be imagined that some proposals are so well received that the community chooses to bring the proposal into the "classic" Brogue experience.  Exactly how that happens is undecided, but we can assume it will require 10x more evidence that the feature truly fulfills the design criteria for Brogue-likeness and community acceptance.  Given the 1000 proposals in 7 years example earlier, just one feature would be expected to make it into classic.


# APPENDIX

[FEATURE-GUIDE]         See "Brogue CE Feature Guide" document.

[BROGUE-LIKENESS]       See "Brogue and Brogue-Likeness" document.

Needs discussion:

[PROPOSAL-CRITERIA]     Needs some refinement, but likely as-written.

[SELECTION-CRITERIA]    Needs some refinement, but likely as-written.

[OFFICIAL-PLATFORM]     Probably GitHub.  Requires an account, may be a burden to some contributors.

[POLL-STANDARD]         Probably GitHub poll, or comments on the proposal doc.  Requires an account.

Needs to be written:

[NEW-SETTINGS]

[BROGUE-RFC]

[EXAMPLE-CODE]

[TESTING]
