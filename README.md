# Antigravity --- The Video Editor

An AI-assisted video-editing workflow for **Google Antigravity**. It
combines project-specific skills, a reusable brand design system,
YouTube research, and **HyperFrames** to help plan, analyse, and produce
videos through natural-language instructions.

> **What this is:** a community workflow / tutorial implementation that
> connects independently maintained tools and skills. It is not an
> official Google, HeyGen, or YouTube product, and it does not claim
> ownership of the third-party projects listed below.

## What you can do

-   **Define a consistent visual identity:** build a brand design system
    before editing, including visual choices such as typography, colour,
    and overall direction.
-   **Research reference videos:** analyse a supplied YouTube video and
    organise useful ideas and findings in a document or connected Canva
    workspace.
-   **Create an edit from your assets:** use your supplied audio,
    footage, images, and other authorised media as the basis for an
    edit.
-   **Use a repeatable editing workflow:** work with the HyperFrames
    toolchain to create video compositions from web technologies and
    render them to video.
-   **Study editing techniques:** examine reference videos for
    high-level creative characteristics such as pacing, typography,
    colour, transitions, zooms, and sound design.

The workflow is designed to ask questions when important creative
decisions are unclear. Review the plan and output rather than assuming
an AI-generated edit is automatically correct.

## How the workflow fits together

  -----------------------------------------------------------------------
  Component                           Role
  ----------------------------------- -----------------------------------
  Google Antigravity                  AI development environment in which
                                      you run the workflow

  Grill Me skill                      Interviews you about decisions and
                                      requirements before work begins

  YouTube Research Skills             Helps research and break down
                                      videos and organise ideas

  YouTube Edit Kit                    Provides the video-editing workflow
                                      and supporting tools

  HyperFrames                         Video composition and rendering
                                      technology

  Canva integration (optional)        Stores research and idea documents
                                      when connected
  -----------------------------------------------------------------------

## Requirements

Install and configure these independently, following their official
documentation:

1.  Google Antigravity, with access to the project workspace.
2.  The skills listed in [Required skills](#required-skills).
3.  HyperFrames and its required runtime dependencies, as described in
    its official documentation.
4.  Your own media assets, or media for which you have permission to
    use.
5.  A Canva integration in Antigravity if you want research documents
    created in Canva.

Some workflows may require additional tools, API credentials, or
integrations. Check each upstream project's documentation for current
requirements. Do not put API keys, tokens, or other secrets in source
control.

## Required skills

Install each skill from its original repository and follow the
installation instructions maintained by its author. The links below are
the canonical source locations supplied for this workflow.

### 1. Grill Me --- Matt Pocock

-   **Author / maintainer:** Matt Pocock
-   **Repository:** [Paste the link]
-   **Purpose:** interviews you about a plan or design, helping resolve
    open questions before the agent proceeds.
-   **Relevant skill:** `grill-me`

### 2. HyperFrames --- HeyGen and its contributors

-   **Project:** HyperFrames
-   **Repository:** [Paste the link]
-   **Purpose:** an open-source framework for creating video
    compositions with HTML, CSS, JavaScript, media, and rendering them
    into video.
-   **License shown by upstream repository:** Apache License 2.0. Read
    the upstream `LICENSE` and any applicable `NOTICE` files before
    redistribution.

### 3. YouTube Research Skills --- Mohcen56

-   **Author / repository maintainer:** Mohcen56
-   **Repository:** [Paste the link]
-   **Purpose:** YouTube research and video breakdown workflows,
    including transcripts, video analysis, channel research, hooks, and
    content ideas.
-   **License stated in upstream README:** MIT. Verify the current
    license file and notices in the version you install.

### 4. YouTube Edit Kit --- Mohcen56

-   **Author / repository maintainer:** Mohcen56
-   **Repository:** [Paste the link]
-   **Purpose:** editing skills and supporting tools for building video
    edits with a design system and HyperFrames.
-   **License:** check the `LICENSE` file in the exact upstream version
    you use. Do not assume that a skill's license covers every bundled
    asset, dependency, font, sound, or other third-party material.

## Setup

1.  Create or open a dedicated project folder in Antigravity.
2.  Install the required skills from their upstream repositories using
    the instructions in each repository.
3.  Set up HyperFrames by following its official quickstart:
    https://hyperframes.heygen.com/introduction
4.  If you want Canva-based research documents, connect the Canva
    integration in Antigravity before asking the agent to create them.
5.  Add your own footage, audio, images, scripts, and other authorised
    assets to the project.
6.  Start with the brand design system prompt below. Complete the
    questions before asking the agent to edit.

> Installation commands and supported agent targets can change. Prefer
> the current instructions in each upstream repository over copied
> commands in an older tutorial.

## Prompts used in this workflow

The following prompts are examples. Adapt paths, links, asset names, and
output locations to your project.

### 1. Create a brand design system

``` text
Now set up my video editing project folder and grill me to create my brand design system, and make it interactive so I click on the choices instead.
```

**What it does:** asks the agent to establish the project structure and
interview you about your visual identity. Confirm the final choices and
ensure the design system is saved in the project.

### 2. Install a skill

``` text
Install this skill into this project: [paste the link]
```

**What it does:** asks the agent to inspect and install a skill from its
upstream source. Review the repository, requested permissions,
dependencies, and license before approving installation.

### 3. Research a video

``` text
[YouTube link] Use the research skill for this video, and then put it in a new generated file in Canva and call it YouTube ideas, and also analyze the video.
```

**What it does:** asks the research skill to analyse a video and
organise the findings in a Canva document named **YouTube ideas**.

**Before using Canva:** connect the Canva integration in Antigravity. If
it is not connected, ask the agent to save the research locally instead.

### 4. Start the edit

``` text
I added the audio for my video, so start editing now. Use my brand design system, and grill me for any questions. Don't guess.
```

**What it does:** tells the agent to use the established brand system
and ask for clarification instead of inventing missing creative details.
Provide all relevant footage and assets, not only the audio.

### 5. Analyse a reference editing style

``` text
Watch these three videos frame by frame and copy their editing style: the pacing, the fonts, the colors, the zooms and the sound effects.
```

**What it does:** asks the agent to study reference videos and identify
their creative techniques.

**Important:** use this as a request to learn from broad stylistic
characteristics and develop an original edit. Do not reproduce another
creator's footage, audio, graphics, scripts, distinctive assets, or
complete sequence without permission or another valid legal basis. Use
properly licensed or original fonts, music, sound effects, and media.

## Tutorial / inspiration source

This workflow was assembled with reference to the following video:

-   **Video:** [YouTube Link]
-   **Credit:** the original video creator / channel is credited through
    the linked YouTube source. Please retain this link when sharing this
    workflow and consult the video's description for the creator's
    preferred attribution details.

This repository does not claim authorship of the linked video, its
demonstration, or any third-party material shown in it.

## Credits and acknowledgements

Thanks to the creators and maintainers whose independent work makes this
workflow possible:

  -----------------------------------------------------------------------------------------------------------
  Project / resource      Credit                           Original source
  ----------------------- -------------------------------- --------------------------------------------------
  Grill Me skill          Matt Pocock and the contributors [Paste the link]
                          to `mattpocock/skills`           

  HyperFrames             HeyGen and the HyperFrames       [Paste the link]
                          open-source contributors         

  YouTube Research Skills Mohcen56 and the contributors to [Paste the link]
                          `Mohcen56/ytb-research-skills`   

  YouTube Edit Kit        Mohcen56 and the contributors to [Paste the link]
                          `Mohcen56/ytb-edit-kit`          

  Tutorial /              Original creator of the linked   [YouTube Link]
  demonstration           YouTube video                    
  -----------------------------------------------------------------------------------------------------------

These acknowledgements are intended to identify the original projects
and their creators. They are not a claim that every contributor is
listed individually. For the complete and current contributor history,
consult each upstream repository's contributors page and commit history.

## Copyright, licensing, and responsible use

This repository brings together links and workflow instructions for
independently maintained third-party projects. **Each upstream project
remains owned by its respective author(s) and is governed by its own
license and terms.**

-   **Check the actual files:** read the `LICENSE`, `NOTICE`,
    attribution requirements, and asset-specific terms in the exact
    version you install or redistribute.
-   **Keep required notices:** when copying or redistributing
    third-party code or skill files, preserve copyright and license
    notices and satisfy the applicable license conditions.
-   **Do not assume all assets are open source:** video clips, music,
    sound effects, images, fonts, logos, screenshots, and sample
    projects may have separate rights or restrictions even when the
    associated code is open source.
-   **Get permission where needed:** use original material, material you
    have licensed, or material you are otherwise legally allowed to use.
    Platform availability does not automatically grant reuse rights.
-   **Respect creator attribution:** credit is good practice and may be
    required by a license, but credit by itself does not replace
    permission or satisfy every license condition.
-   **Use references responsibly:** analyse general editing ideas; do
    not pass off another creator's protected work as your own or
    reproduce substantial parts without authorisation.
-   **No endorsement implied:** names, logos, and trademarks belong to
    their respective owners. Mentioning a project does not mean its
    owner endorses this workflow.

### Disclaimer

This project is provided for educational and workflow purposes, on an
"as-is" basis, without guarantees. The maintainers of this workflow are
not the owners of the third-party projects linked above and are not
responsible for changes to their availability, features, licenses, or
terms. Users are responsible for reviewing applicable licenses,
obtaining necessary permissions, and ensuring that their use and
distribution of generated videos and other materials complies with
applicable law and platform rules.

**Attribution and this disclaimer do not guarantee protection from legal
claims.** If you plan to distribute this project commercially,
redistribute third-party files, or use copyrighted reference material in
a production, obtain appropriate permission and seek qualified legal
advice where necessary.

## Contributing

Improvements to this workflow documentation are welcome. When proposing
changes:

-   Keep upstream credits and license notices intact.
-   Clearly identify original work versus third-party work.
-   Link to the canonical source rather than copying files
    unnecessarily.
-   Document any additional dependency, asset, or license requirement.

------------------------------------------------------------------------

**Workflow name:** Antigravity --- The Video Editor\
**Primary environment:** Google Antigravity\
**Third-party tools:** See [Required skills](#required-skills)
