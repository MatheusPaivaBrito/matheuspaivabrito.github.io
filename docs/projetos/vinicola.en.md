# Winery Monitoring System

## Overview

This project tracks wine barrel temperatures with physical sensors connected to an **ESP32/M5Stack** board. Readings reach a **Python/Flask** backend over **MQTT** and appear in a **React** interface. The project used Google Cloud hosting.

## Context and problem

Temperature readings help a winery monitor storage and fermentation conditions. Manual readings can leave observations scattered across records and make it harder to notice changes as they occur.

## Solution

A DS18B20 sensor and ESP32/M5Stack board capture temperatures. The backend receives and processes readings for display on a real-time web dashboard.

## My work

I developed the project independently, covering sensor and board integration, MQTT communication, the Flask backend, the React dashboard, and Google Cloud setup. The public demonstration is planned around simulated readings.

## Technology stack

DS18B20, ESP32, M5Stack, MQTT, Python, Flask, React, and Google Cloud.

## High-level architecture

Temperature data moves from the sensor and board over MQTT to the application, where the Flask backend prepares readings for the React dashboard.

## Data flow

The device takes a reading and sends a message. The backend processes the reading and the web interface displays it for monitoring.

## Public demonstration

The planned demonstration uses simulated readings. It can illustrate live updates, history, and variation alerts with fictitious monitoring points.

## Technical impact

The project connects physical measurements to a web application. The same engineering problem appears in other monitoring contexts where devices supply data for operational decisions.

## Skills demonstrated

IoT integration, MQTT messaging, Flask backend development, React dashboards, live data processing, cloud hosting, and preparation of a demonstration with simulated data.

## Project status

The project is being reworked for a public demonstration with simulated data.
