# Project requirements and roadmap

## Goal
Help older adults solve everyday technical problems by speaking to an AI avatar in a video call, optionally showing the affected device or sharing a screen.

## Requirements
Simple German language, large readable text, high contrast, large buttons, one primary action, clear camera/microphone state and easy exit. Avoid technical jargon and unnecessary registration. Four layout directions are documented separately.

## Architecture
Website → consent and session creation → video/voice provider → AI guidance → optional user-approved visual input → session termination. Keep provider credentials server-side. The local prototype is a fallback, not a connected agent.

## Roadmap
- Recover remaining original designs and deployed agent configuration.
- Verify Mazed session API, avatar, visual input, latency and per-minute cost.
- Implement session isolation, consent, stop controls and fallback support.
- Test with older adults on mobile and desktop, including hearing and vision accessibility.
- Measure completion rate, time to resolution, cost per resolved issue, and abandonment.

## Business hypotheses (not validated)
Direct consumer support, family-sponsored subscriptions, and partnerships with senior organizations or device retailers. Validate willingness to pay and compare with human support costs.
