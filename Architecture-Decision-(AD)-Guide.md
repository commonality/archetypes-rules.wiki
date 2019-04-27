<!--
  * browser: architecture-decision-record
  * tracker: 2bd6622ec3beeeddd8ff55cf0ccf2efc
  * version: 1.2.0
  * updated: 2018-12-25T02:39:34Z
  * contact: Joel Parker Henderson (http://joelparkerhenderson.com)
  * options: commentable
-->

# Architecture Decision (<abbr>AD</abbr>) Guide

> <dfn id="def-architecture-decision-record">An architectural Decision Record (<abbr>ADR</abbr>) is a document that captures an important architectural decision made along with its context and consequences.</dfn>

## Table of Contents

<!-- toc -->

- [1. Definitions](#1-definitions)
- [2. Architecture Decision Workflows](#2-architecture-decision-workflows)
  * [2.1. Distribute Design Authority with Architecture Decision Records](#21-distribute-design-authority-with-architecture-decision-records)
  * [2.2. From ADR to ASR: Implementing and Enforcing Decisions](#22-from-adr-to-asr-implementing-and-enforcing-decisions)
- [3. How to start using ADRs](#3-how-to-start-using-adrs)
  * [3.1. Identification](#31-identification)
  * [3.2. Decision making](#32-decision-making)
  * [3.3. Documentation](#33-documentation)
  * [3.4. Enactment and Enforcement](#34-enactment-and-enforcement)
  * [3.5. Sharing (optional)](#35-sharing-optional)
  * [3.6. Layout Consistency](#36-layout-consistency)
  * [3.7. Guidance](#37-guidance)
- [4. Tools to help you with ADRs](#4-tools-to-help-you-with-adrs)
  * [4.1. Google Drive](#41-google-drive)
  * [4.2. Project/Issue Tracker](#42-projectissue-tracker)
  * [4.3. Wikis](#43-wikis)
  * [4.4. Version Control: Using Git for ADRs](#44-version-control-using-git-for-adrs)
- [5. ADR Style Guidelines and Conventions](#5-adr-style-guidelines-and-conventions)
  * [5.1. File Name Conventions](#51-file-name-conventions)
    + [5.1.1. Format](#511-format)
    + [5.1.2. Syntax](#512--syntax)
  * [5.2. File Content Conventions by Section](#52-file-content-conventions-by-section)
    + [5.2.1. Title](#521-title)
    + [5.2.2. Decision Date](#522-decision-date)
    + [5.2.3. Status](#523-status)
    + [5.2.4. Context](#524-context)
    + [5.2.5. Decision](#525-decision)
    + [5.2.6. Consequences](#526-consequences)
    + [5.2.7. References and Attributions _optional_](#527-references-and-attributions-_optional_)
- [6. Suggestions for writing good ADRs](#6-suggestions-for-writing-good-adrs)
  * [6.1. General Characteristics](#61-general-characteristics)
  * [6.2. Context](#62-context)
  * [6.3. Consequences](#63-consequences)
- [7. Changing Decisions: ADR Deprecation](#7-changing-decisions-adr-deprecation)
- [8. ADR Sample Templates](#8-adr-sample-templates)
- [9. More information](#9-more-information)
  * [9.1. Justifications for ADRs](#91-justifications-for-adrs)
  * [9.2. ADR Templates](#92-adr-templates)
  * [9.3. In-depth Resources](#93-in-depth-resources)
  * [9.4. Tools](#94-tools)
  * [9.5. Examples](#95-examples)
  * [9.6. See also](#96-see-also)
- [10. References and Attributions](#10-references-and-attributions)

<!-- tocstop -->

<!-- tocend -->

## 1. Definitions

<dl>

  <dt>Architecture Decision (<abbr>AD</abbr>)</dt>
  <dd>A software design choice that addresses a significant functional or non-functional requirement.</dd>

  <dt>Architecture Decision Record (<abbr>ADR</abbr>)</dt>
  <dd>A document that captures an important architectural decision made⏤<em><dfn id="def-adr-state[proposed]">proposed</dfn></em>, <em><dfn id="def-adr-state[accepted]">accepted</dfn></em>, <em><dfn id="def-adr-state[rejected]">rejected</dfn></em>, or <em><dfn id="def-adr-state[deprecated]">deprecated<dfn></em> and <em><dfn id="def-adr-state[superceded]">superseded by</dfn> ${ADR-ID}</em>⏤along with its <em>context</em> and <em>consequences</em>.</dt>

  <dt>Architecture Decision Log (<abbr>ADL</abbr>)</dt>
  <dd>The collection of all ADRs created and maintained for software products, as well as the teams and organizations that design, develop, assess, maintain, and distribute software products.</dd>

  <dt>Architecturally-Significant Requirement (<abbr>ASR</abbr>)</dt>
  <dd>A requirement that has a measurable effect on a software system's architecture.</dd>

</dl>

## 2. Architecture Decision Workflows

Architecture Decision Records are resulting artifacts of community-driven, lightweight workflow.

### 2.1. Distribute Design Authority with Architecture Decision Records

```mermaid
graph TD

subgraph ADR Workflow
A(("start")) --> B(Significant requirement, challenge, or change)
B --> C("Create GitLab Issue (with the ADR Template)")
C --> D("Field Comments and Discussions")
D --> E("Vote (lazy consensus)")
E --> F{"Tally 👍  👎  reactions"}
F --> |"👍 majority 'accepted'"| G("Apply badge 'ADR accepted'")
F --> |"👎 majority 'rejected'"| H("Apply badge 'ADR rejected'")
G --> I
H --> I("Merge ADR into `master`")
I --> J(("stop"))
end
```

### 2.2. From ADR to ASR: Implementing and Enforcing Decisions

In many cases, the Architecture Decision will require:

- Software changes, e.g., refactoring source code

- Constraint enforcement, e.g., detect and prevent data-leakage before committing to source control.

```mermaid

graph TD

  subgraph ASR Workflow
  A(("start")) --> B("Create GitLab Issue (with 'Feature' Template)")
  B --> |Think about the consequences of the decision| C("Express consequences as Acceptance Criteria")
  C --> |Apply label 'help wanted'| D("Develop validation software ('Fitness Functions')")
  D --> E{"Test"}
  E --> |Pass| F("Deploy")
  E --> |Fail| D
  F --> G("Invoke Fitness Function as CI Job or Webhook")
  G --> H(("stop"))
  end
```

## 3. How to start using ADRs

To start using ADRs, talk with your teammates about these areas.

### 3.1. Identification

  * How urgent and how important is the AD?

  * Does it have to be made now, or can it wait until more is known?

  * Both personal and collective experience, as well as recognized design methods and practices, can assist with decision identification.

  * Ideally maintain a decision todo list that complements the product todo list.

### 3.2. Decision making

  * A number of decision making techniques exists, both general ones and software and software architecture specific ones, for instance, dialogue mapping.

  * Group decision making is an active research topic.

### 3.3. Documentation

  * Many templates and tools for decision capturing exist.

  * See agile communities, e.g. M. Nygard's ADRs.

  * See traditional software engineering and architecture design processes, e.g. table layouts suggested by IBM UMF and by Tyree and Akerman from CapitalOne.

### 3.4. Enactment and Enforcement

  * ADs are used in software design; hence they have to be communicated to, and accepted by, the stakeholders of the system that fund, develop, and operate it.

  * Architecturally evident coding styles and code reviews that focus on architectural concerns and decisions are two related practices. 

  * ADs also have to be (re-)considered when modernizing a software sytem in software evolution.

### 3.5. Sharing (optional)

  * Many ADs recur across projects.

  * Hence, experiences with past decisions, both good and bad, can be valuable reusable assets when employing an explicit knowledge management strategy.

  * Group decision making is an active research topic.

### 3.6. Layout Consistency

  * Many templates and tools for decisison capturing exist.

  * See agile communities, e.g. M. Nygard's ADRs.

  * See traditional software engineering and architecture design processes, e.g. table layouts suggested by IBM UMF and by Tyree and Akerman from CapitalOne.

### 3.7. Guidance

  * The steps above are adopted from the Wikipedia entry on [Architectural Decision](https://en.wikipedia.org/wiki/Architectural_decision)

  * A number of decision making techniques exists, both general ones and software and software architecture specific ones, for instance, dialogue mapping.

## 4. Tools to help you with ADRs

You can start using ADRs with tools any way you want.

### 4.1. Google Drive

If you like using Google Drive and online editing, then you can create a Google Doc, or Google Sheet.

### 4.2. Project/Issue Tracker

If you like using project planning tools, such as Atlassian Jira, then you can use the tool's planning tracker.

### 4.3. Wikis

If you like using wikis, such as MediaWiki, then you can create an ADR wiki.

### 4.4. Version Control: Using Git for ADRs

If you like using git version control, then here is how we like to start using ADRs with git for a typical software project with source code.

1.  Create a directory for ADR files:

    ```sh
    mkdir adr
    ```

1.  For each ADR, create a text file, such as `database.txt`:

    ```sh
    vi database.txt
    ```

1.  Write anything you want in the ADR. See the templates in this repository for ideas.

1.  Commit the ADR to your git repo.

## 5. ADR Style Guidelines and Conventions

If you choose to create your ADRs using typical text files, then you may want to come up with your own ADR file name convention.

### 5.1. File Name Conventions

#### 5.1.1. Format

We follow the _**kebab-case**_ format.

_Examples:_

-   <samp>choose-database.md</samp>

-   <samp>format-timestamps.md</samp>

-   <samp>manage-passwords.md</samp>

-   <samp>handle-exceptions.md</samp>

#### 5.1.2.  Syntax

Always use:

-   **Present tense verbs**

    _Why:_

    > The name has a present tense imperative verb phrase. This helps readability and matches our commit message format.

-   **Lowercase words separated by dashes**

    _Why:_

    > The name uses _lowercase_ and _dashes_ (just like this repo). This is a balance of readability, usability, SEO, and commit message consistency.

-   **`.md` File Extension**

    _Why:_

    > The extension is markdown. Markdown renders consistently, and it's easy to read even as raw text.

### 5.2. File Content Conventions by Section

There are five (6) _required_ sections in every ADR: _Title_, _Decision date_, _Status_, _Context_, _Decision_, and _Consequences_.

You may include an optional _References_ section immediately following the _Consequences_ section if you need to cite other works.

#### 5.2.1. Title

-   **Prefix the title with "Architecture Decision Record: "**

    _Why:_

    > This helps search engines index ADRs consistently, and it clearly identifies the purpose of each ADR in isolation.

-  **Keep the File Name and Title Consistent**

   _How:_

   > If you named an ADR file
   >
   > <samp>format-timestamps.md</samp>
   >
   > then your Title section SHOULD read 
   > 
   > Architecture Decision Record: Format Timestamps

   _Why:_

   > File names that differ from their titles are confusing, and SEO results rank higher when there is consistency.

#### 5.2.2. Decision Date

...

#### 5.2.3. Status

...

#### 5.2.4. Context

...

#### 5.2.5. Decision

...

#### 5.2.6. Consequences

...

#### 5.2.7. References and Attributions <sup>_optional_</sup>

...

## 6. Suggestions for writing good ADRs

### 6.1. General Characteristics

1.  **Stateful**: Identify when the AD was made using ISO8601 <samp>YYYY-MM-DD</samp>

1.  **Rational** Explain the reason for making the particular AD.

1.  **Immutable**: The decisions made in a previously published ADR should not be altered

1.  **Specific**: Each ADR should be about a single AD

### 6.2. Context

1.  Explain your organization's situation and business priorities

1.  Include rationale and considerations based on social and skills makeups of your teams

### 6.3. Consequences

1.  Right approach - "We need to start doing X instead of Y"

1.  Wrong approach - Do not explain the AD in terms of "Pros" and "Cons" of having made the particular AD

## 7. Changing Decisions: ADR Deprecation

A new ADR may take the place of a previous ADR when an AD is made that replaces or invalidates a previous ADR, a new ADR should be created.

## 8. ADR Sample Templates

ADR example templates that we have collected on the net:

  * [ADR template by Michael Nygard](adr_template_by_michael_nygard.md) (simple and popular)

  * [ADR template by Jeff Tyree and Art Akerman](adr_template_by_jeff_tyree_and_art_akerman.md) (more sophisticated)

  * [ADR template for Alexandrian pattern](adr_template_for_alexandrian_pattern.md) (simple with context specifics)

  * [ADR template for business case](adr_template_for_business_case.md) (more MBA-oriented, with costs, SWOT, and more opinions)

  * [ADR template MADR](adr_template_madr.md) (more Markdown)

  * [ADR template using Planguage](adr_template_using_planguage.md) (more quality assurance oriented)

## 9. More information

### 9.1. Justifications for ADRs

  * [Architectural decision (wikipedia.org)](https://wikipedia.org/wiki/Architectural_decision)

  * [Architecturally significant requirements (wikipedia.org)](https://wikipedia.org/wiki/Architecturally_significant_requirements)

### 9.2. ADR Templates

  * [Documenting architecture decisions - Michael Nygard (thinkrelevance.com)](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions)

  * [Markdown Architectural Decision Records (adr.github.io)](https://adr.github.io/madr/) - provided by the [adr GitHub organization](https://adr.github.io/)

  * [Template for documenting architecture alternatives and decisions (stackoverflow.com)](http://stackoverflow.com/questions/7104735/template-for-documenting-architecture-alternatives-and-decisions)

### 9.3. In-depth Resources

  * [ADMentor XML project (github.com)](https://github.com/IFS-HSR/ADMentor)

  * [Architectural Decision Guidance across Projects: Problem Space Modeling, Decision Backlog Management and Cloud Computing Knowledge (ifs.hsr.ch)](https://www.ifs.hsr.ch/fileadmin/user_upload/customers/ifs.hsr.ch/Home/projekte/ADMentor-WICSA2015ubmissionv11nc.pdf)

  * [The Decision View's Role in Software Architecture Practice (computer.org)](https://www.computer.org/csdl/mags/so/2009/02/mso2009020036-abs.html)

  * [Documenting Software Architectures: Views and Beyond (resources.sei.cmu.edu)](http://resources.sei.cmu.edu/library/asset-view.cfm?assetID=30386)

  * [Architecture Decisions: Demystifying Architecture (utdallas.edu)](https://www.utdallas.edu/~chung/SA/zz-Impreso-architecture_decisions-tyree-05.pdf)

  * [ThoughtWorks Technology Radar: Lightweight Architecture Decision Records (thoughtworks.com)](https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records)

### 9.4. Tools

  * [Command-line tools for working with Architecture Decision Records](https://github.com/npryce/adr-tools)

### 9.5. Examples

  * [Repository of Architecture Decision Records made for the Arachne Framework](https://github.com/arachne-framework/architecture)

### 9.6. See also

  * REMAP (Representation and Maintenance of Process Knowledge)

  * DRL (Decision Representation Language)

  * IBIS (Issue-Based Information System)

  * QOC (Questions, Options, and Criteria)

  * IBM’s e-Business Reference Architecture Framework

## 10. References and Attributions

_GitLab Markdown | GitLab_. (2019). _Docs.gitlab.com_. Retrieved 8 March 2019, from <https://docs.gitlab.com/ee/user/markdown.html>

This document is an adaptation of _joelparkerhenderson/architecture_decision_record_. (2019). _GitHub_. Retrieved 8 March 2019, from <https://github.com/joelparkerhenderson/architecture_decision_record/blob/master/README.md#architecture-decision-record-adr>


[adr-accepted-badge]: https://flat.badgen.net/badge/ADR/accepted/44AD8E
[adr-proposed-badge]: https://flat.badgen.net/badge/ADR/proposed/AC900D
[adr-rejected-badge]: https://flat.badgen.net/badge/ADR/rejected/D9534F
[adr-deprecated-badge]: https://flat.badgen.net/badge/ADR/deprecated/7F8C8D
