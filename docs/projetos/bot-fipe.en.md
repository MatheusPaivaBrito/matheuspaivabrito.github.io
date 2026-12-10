# BOT FIPE

## Overview

BOT FIPE automates the collection and organization of public data from Brazil’s **FIPE Table**. It turns repeated vehicle-price lookups into structured data for analysis, queries, or integration.

## Context and problem

An automotive software project needed historical vehicle pricing data. Manual lookups across makes, models, years, and variants made collection repetitive, difficult to scale, and prone to transcription errors.

## Solution

The collector gathers public records and normalizes fields such as make, model, year, variant, and price. The structured output supports historical datasets and downstream backend integrations.

## My work

My work covered the collection bot, data structuring, and support for dataset preparation. I also integrated the outputs of the team’s AI models into the backend and worked on code quality, organization, and maintenance.

## Automation flow

The automation takes public FIPE records through collection, processing, and normalization before the resulting data is used for queries, analysis, or integration.

## High-level architecture

A collector reads from the public source. Processing and normalization prepare a structured dataset for use by the backend and analysis tools.

## Main capabilities

Automated collection, vehicle data normalization, historical dataset preparation, and support for downstream integrations.

## Technical impact

The bot made public pricing data easier to reuse and reduced manual lookup work. It provided structured input for analysis and for integrations in the larger automotive project.

## Skills demonstrated

Web scraping, data collection automation, dataset preparation, normalization, backend integration, integration of model outputs, and maintenance of data processing code.

## Public scope

The case study covers the public data collection component.

## Repository

[View the BOT FIPE repository](https://github.com/MatheusPaivaBrito/FIPE)
