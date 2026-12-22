<h1 align="center">Gforce Axxess - Power Quality Event Capture for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Gforce Axxess - power quality analysis, event capture, electrical network monitoring, Windows 10/11</i></p>

<p align="center"><img src="./assets/cover.png" alt="Gforce Axxess on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://oliviax11.github.io/gforce-axxess/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A protection and controls engineer at a regional utility, using Gforce Axxess for four years to capture and analyze voltage sags, swells and other disturbances across substation feeders.
​
## Opening question

> Q: What does a normal day with Gforce Axxess actually look like?

Most mornings start with a quick pass over the event log from overnight. The user sets triggers per feeder, sags below a threshold, swells above another, and Gforce Axxess records only what matters. Then it is a couple of waveform reviews and a short note to the operations team before field work.

## On the workflow

> Q: How do you start a new project in Gforce Axxess?
​
Start with a site profile and map each monitored feeder to its network point. The user usually defines trigger thresholds per feeder rather than global ones, because a rural line and a downtown feeder misbehave differently. Once the profile is saved, capture runs without babysitting.

> Q: What keeps you busy in the middle of a session?

Narrowing down waveforms. The user opens the event list, sorts by duration, then overlays the captured waveform against a reference in the analyzer view. The honest middle of a session is comparing two events side by side and deciding which one is the real culprit and which is just a switching transient.

> Q: How do you finish and hand off the results?

The user exports selected events to a report with the waveform thumbnails and timestamps attached, then saves the session for the record. The export dialog lets you pick which channels and time windows go in, which keeps the report readable for people who do not live in the analyzer.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Trigger thresholds | worth tuning per feeder, not once |
| Event log | ignore the default sort order |
| Waveform overlays | best kept at defaults |
| Auto reports | overrated for routine captures |
| Session naming | worth learning early |

## Closing question
​
> Q: What would you tell someone starting with Gforce Axxess today?

> Set your trigger thresholds per feeder on day one and leave them alone until you have a month of data. It sounds slow, but the event log stays clean, and every later review is easier because you trust what you are looking at.

## Notes

Gforce and Gforce Axxess are trademarks of their respective owner. Product behavior and event capture details may differ by version. This page is an independent write-up and is not affiliated with the vendor.

<!-- m:5b32466d60 -->
