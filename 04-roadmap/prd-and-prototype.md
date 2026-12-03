# camera-first delivery confirmation experience., Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Driver

## 1. The Big Picture
- **Vision:** Confirming a delivery will be a one step process by the driver
- **Press release:** Velocity hears the drivers and drastically simplifies its delivery confirmation flow, from a 3 pages process to a 1 tap, 1 photo process to confirm,
- **Success metric:** Delivery Confirmation Adoption Rate
- **Guardrail:** Existing daily active drivers should not experience a decline in usage

## 2. The Details
### User stories
- As a driver, I want to confirm a delivery by taking a photo of the package, so that I can quickly get on to the rest of my route
- As a driver, I want to easily report an issue in a delivery, so that I can quickly get assistance
- As a driver, I want to get confirmation that the delivery was confirmed, so that I can confidently continue my route
### Screens to build
- delivery screen with two buttons, one to confirm delivery and one to report issue
- Feature core: confirm opens a camera screen on which there is a button to take picture and confirm delivery
- Success confirmation page: confirms to the driver that the delivery is confirmed and has a big button to "resume route"
### Functional requirements
- One-step delivery confirmation with automatic camera opening.
- Capture and submit proof-of-delivery photo.
- Report an issue from the same screen, with predefined issue categories.
- Proceed to the next stop without waiting for synchronization.
- Secure local storage and automatic background upload when connectivity returns.
- Clear pending vs. successfully confirmed status.
- Prevent duplicate submissions and preserve delivery records.
### Smart behaviors (Situation → Outcome)
_if/then logic_
### Technical constraints
_what not to build_

## 3. The Logistics
### Features out
_exclusions_
### Edge cases & safety guard
_unhappy paths_
### Decision log
_scope choices_
### Evals
_success targets_

## MoSCoW scope
- **Must:** Allow drivers to proceed to the next stop immediately after capturing and submitting a delivery confirmation, without waiting for photo upload or backend synchronization.; [ ] Save the photo and delivery event securely on the device when connectivity is unavailable or unstable.; [ ] Automatically upload pending photos and synchronize delivery events when connectivity is restored.; [ ] Clearly distinguish between Pending synchronization and Successfully confirmed.; [ ] Preserve the association between each photo, delivery, driver and timestamp.; [ ] Prevent duplicate submissions when uploads are retried.; [ ] Ensure pending confirmations are not lost if the app closes or the device restarts.
- **Should:** Retain photos locally when connectivity is interrupted.; [ ] Automatic retry of failed photo uploads.; [ ] Clear pending, uploading and successfully synchronized states.; [ ] Monitor upload success and delivery confirmation time.
- **Could:** Attach an additional photo when reporting an issue.; Add optional comments to delivery confirmations.
- **Won't (now):** Photo editing.; Advanced photo preview or editing tools beyond basic retake.; Rich confirmation animations.; Advanced analytics on issue categories.; Full driver app redesign.; AI-powered photo recognition.; Advanced dispatcher dashboards and reporting.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
