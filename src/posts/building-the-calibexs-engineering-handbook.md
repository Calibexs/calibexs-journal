---
title: "building the calibexs engineering handbook"
description: "creating a private internal documentation platform for the infrastructure, applications, networking, security, and operational procedures behind calibexs."
date: 2026-12-30
tags: post
---

# building the calibexs engineering handbook

at this point, calibexs has grown into something significantly larger than the personal website it originally started as.

between the websites, self-hosted applications, vpn services, monitoring systems, backups, and homelab equipment, there is a lot to keep track of.

most of that information previously existed across terminal history, conversations, configuration files, and whatever i happened to remember.

that works when there are only a few services, but it becomes increasingly difficult to maintain everything as the infrastructure grows.

so i decided to build **docs.calibexs.com**, a private engineering handbook for the entire calibexs ecosystem.

## documenting everything

the initial version contains around 14,200 words across 30 documentation articles.

instead of only explaining what each service does, i wanted to document how everything fits together, why certain engineering decisions were made, and how to maintain or recover services when something goes wrong.

the handbook covers topics including:

- infrastructure architecture
- vps administration
- nginx and reverse proxies
- cloudflare and dns
- docker and persistent storage
- networking and vpn services
- application architecture
- security and identity management
- monitoring and incident response
- backup and disaster recovery
- homelab infrastructure
- deployment and maintenance procedures
- engineering decisions and project history

it also includes operational runbooks, architecture diagrams, configuration references, and command examples.

## building the documentation platform

i wanted the handbook to feel like the internal engineering documentation used by larger technology companies, without introducing unnecessary complexity into my infrastructure.

the entire site is generated from markdown files using python and pandoc.

the result is a static website served through nginx, which means there is no additional database or continuously running application required just to host documentation.

the interface includes searchable documentation, categorized navigation, tables of contents, command copying, and responsive layouts.

the search system currently indexes 176 documentation sections, making it much easier to find specific information without reading through entire articles.

visually, it follows the same dark purple design used throughout calibexs.

## keeping it private

unlike most of my other websites, the engineering handbook is intentionally private.

it contains operational information about the infrastructure, so access is restricted through my existing authentication system.

i also integrated the documentation platform into the private admin dashboard, service monitoring, and encrypted backup configuration.

the source files are maintained in a private git repository so changes can be tracked over time.

## making updates easier

another important part of this project was establishing a simple documentation workflow.

whenever something changes, i can update the relevant markdown article, rebuild the documentation, publish it, and commit the changes to git.

the publishing process is handled through a single command.

that makes maintaining documentation much less of a separate task and allows it to become part of the normal deployment process.

## why this matters

one thing i have realized while building calibexs is that creating infrastructure is only part of the work.

being able to understand it, maintain it, secure it, troubleshoot it, and recover it is just as important.

i do not want the entire system to depend on me remembering how something was configured months ago.

having a centralized engineering handbook makes the infrastructure easier to manage and gives me a clearer picture of everything i have built.

going forward, i want documentation updates to be a normal part of every significant change to calibexs.

it feels like another step toward turning calibexs from a collection of personal projects into a properly maintained ecosystem.
