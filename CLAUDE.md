# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains a single self-contained HTML file: `jica_guide_windows_japanese.html`

It is a guide written in French for JICA (Japan International Cooperation Agency) trainees explaining how to configure Japanese language display and translation features on French-language Windows 10/11 systems.

## File Structure

- Single HTML file with embedded CSS (no external dependencies, no JavaScript, no build process)
- Language: French content (`lang="fr"`)
- Encoding: UTF-8

## Content Structure

The guide covers 5 sections in order:
1. UTF-8 configuration (mandatory first step)
2. Japanese language pack installation (Windows 10 and 11)
3. Browser Japanese display configuration (Chrome and Edge)
4. Translation feature setup (Microsoft Translator, browser translation, Google Translate)
5. Post-configuration verification and troubleshooting

## CSS Conventions

Three semantic highlight box classes are used throughout:
- `.flow-box` (teal border) - process/workflow summaries
- `.important` (red border) - warnings and critical notes
- `.success` (green border) - positive notes and confirmations

Step numbers use `.step-number` (circular blue badge styled with inline-flex).
