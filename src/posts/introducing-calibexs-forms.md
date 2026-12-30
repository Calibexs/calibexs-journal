---
title: "introducing calibexs forms"
description: "building a self-hosted form builder with custom questionnaires, file uploads, response management, and email notifications."
date: 2026-12-30
tags: post
---

# introducing calibexs forms

one of the newest additions to calibexs is **forms.calibexs.com**, a self-hosted platform for creating forms, collecting responses, and managing questionnaires.

i wanted something similar to the convenience of existing online form builders, but running entirely within my own infrastructure. instead of relying on another platform to manage my forms and submissions, i decided to build something that i could customize and expand myself.

## building the platform

the platform has a private administration dashboard where i can create forms, customize questions, publish questionnaires, and manage responses.

each published form gets its own shareable link, so people can fill it out without needing access to the administration dashboard.

some of the features currently include:

- short and long text questions
- multiple choice and selection fields
- required questions
- customizable form themes and banners
- file and photo uploads
- response management and analytics
- CSV exports
- email notifications
- form duplication and management

i also added support for HEIC and HEIF images, which makes uploading photos from apple devices more convenient.

## creating forms more efficiently

one thing i did not want was to spend a bunch of time manually creating individual questions every time i needed a detailed questionnaire.

to solve that, i added a way to define and import complete forms programmatically.

this means i can generate a structured questionnaire with dozens of questions, import it, and have it ready to share without manually building every field through the dashboard.

one of the first practical uses was creating a detailed website development questionnaire for a residential and light commercial HVAC business.

the goal was to collect everything needed for the project in one place, including business information, services, branding, customer expectations, photographs, and website preferences.

## infrastructure

underneath the interface, the platform uses node.js and postgresql inside docker containers.

i chose postgresql because i wanted a proper persistent database from the beginning rather than building something around temporary files and having to migrate everything later.

forms also integrates with the existing calibexs infrastructure, including nginx, cloudflare, service monitoring, and encrypted local and offsite backups.

email notifications use my existing custom-domain email setup, which allows the application to send notifications without requiring me to operate a separate mail server.

## making it feel connected

i wanted forms to feel like another part of calibexs rather than a completely separate application.

it uses the same dark purple design, existing branding, and favicon. published forms also have their own link preview metadata so shared links display their titles and descriptions in supported messaging applications.

## next

there is still a lot i could add to the platform, but the current version already covers most of what i originally wanted.

the nice thing about building this myself is that whenever i need a new feature, i can add it directly instead of depending on another service.

calibexs is slowly becoming a collection of tools that i actually use rather than just projects that exist for the sake of existing.

**[forms.calibexs.com](https://forms.calibexs.com/)**
