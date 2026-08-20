# Rocco Stoney

CEO of [Provarion](https://github.com/Provarion).

## Main focus

### Provarion

Provarion builds financial intelligence software that turns connected business data into explainable insights, reviewed decisions, and governed actions.

`provarion_dev_monorepo` is the core engineering workspace for the platform.

#### Applications

| Project | Description |
| --- | --- |
| Relay Web | Primary browser workspace for sources, insights, reviews, artifacts, planning, and financial operations. |
| Relay Desktop | Tauri-based desktop experience for Relay workflows and tightly scoped native capabilities. |
| Relay Mobile | Expo and React Native client for reviewing insights, sources, tasks, and operating activity on mobile. |
| Provarion Merchant | Shopify-focused financial workspace for monitoring orders, margin, cash, and inventory. |

#### Services

| Project | Description |
| --- | --- |
| Cortex | Integration and context layer for ingesting source data, normalizing it, and exposing governed platform capabilities. |
| Agents | Reasoning and orchestration services that produce evidence-backed insights while preserving human review boundaries. |

#### Shared platform packages

| Project | Description |
| --- | --- |
| MCP Contract | Typed resources, tools, and validation contracts for controlled model and assistant access. |
| Relay API | Shared client layer for sources, reviews, watches, and platform operations. |
| Relay Design | Cross-platform design tokens and visual-system primitives. |
| Relay Domain | Core product types and validators for insights, reviews, artifacts, workflows, and financial operations. |
| Relay Fixtures | Clearly labeled deterministic scenarios used for development, demos, and verification. |
| Relay Platform | Framework-independent platform configuration and capability boundaries. |
| Relay UI Web | Reusable React components for source controls and exact-review workflows. |
| Schemas | Canonical entity, relationship, vocabulary, identity, and provenance contracts. |
| Shared | Small framework-independent utilities shared across Provarion services. |

### Comr

Comr is a privacy-first, pseudonymous social network for publishing, private communication, and locally governed communities. The current engineering focus is a controlled early-access release across web and iOS.

| Project | Description |
| --- | --- |
| Comr Web | Next.js application for identity, publishing, discovery, communities, messaging, moderation, and account controls. |
| Comr iOS | Native SwiftUI client and App Store release candidate for the core social experience. |
| OpenMLS Core | Rust implementation of the native messaging protocol foundation. |
| OpenMLS FFI | Foreign-function interface connecting the Rust protocol layer to native clients. |
| Transactional OpenMLS Core | Transaction-oriented protocol state and persistence boundary for native messaging. |
| Transactional OpenMLS FFI | Native bridge for the transactional protocol implementation. |
| Video Processing Worker | Isolated service for bounded processing of user-uploaded video media. |
