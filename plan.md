# Repo summary
This repo will contain two small projects.

## Project 1: Simple Rust Server with API for Pi/Esp32 device
  - Should be Hex architecture with an adapter exposing a set of simple GRPC endpoints.
  - Should have a simple HTTP server that responds to client web requests, so the camera (or other service) settings can be adjusted.

  - There will be a 'device' adapter which has an implementation of functions mapped to the esp or pi devices.
  - Probably a persistance adapter, and the 'main' file will read a .config file (or toml, whichever is convenient) for configuration settings.

# Project 2: Simple 'front end' service to expose the camera stream, settings, and control over the device, as well as ability to select from the multiple rust servers.
  - Language choice has not been decided.