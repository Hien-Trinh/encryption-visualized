# Encryption Visualized

An animated, step-by-step explainer of how cryptography works, for developers who can code but have never studied it.

## Language

**Topic**:
One primitive or protocol that has its own tab and its own steps.
_Avoid_: Page, lesson, module

**Primitive**:
A single cryptographic algorithm with one job, such as AES, RSA, Diffie-Hellman or SHA-256.
_Avoid_: Encryption method, algorithm, cipher (a cipher is one kind of primitive)

**Protocol**:
A real-world exchange between actors that combines several primitives to reach a goal, such as the TLS 1.3 handshake behind HTTPS.
_Avoid_: Encryption method, real-world example

**High level**:
The view of a topic as a plain-language outline of steps and actors, with no values shown.
_Avoid_: Overview, simple mode

**Low level**:
The view of a topic that shows real values: computed values at each step for a primitive, wire-level bytes for a protocol.
_Avoid_: Detail mode, advanced mode

**Black box**:
A part of a protocol shown only by its inputs and outputs, with no low level steps of its own.
_Avoid_: Skipped step, placeholder

**Step**:
One stop of playback: one caption plus one visible change on the canvas, after which the animation rests.
_Avoid_: Frame, stage, slide

**Run**:
The complete ordered set of steps a topic produces from one input.
_Avoid_: Trace, execution, playthrough

**Default example**:
The input values a topic's run starts from before the viewer changes anything.
_Avoid_: Sample, preset, demo input

**Actor**:
A named party in a topic who holds values and sends or receives them: Alice, Bob and the eavesdropper Eve in a primitive; Browser, Server and Eve in a protocol.
_Avoid_: User, participant, node
