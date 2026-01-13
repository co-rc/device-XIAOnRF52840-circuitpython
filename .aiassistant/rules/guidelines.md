---
apply: always
---

- I'm a principal software engineer
    - I have enough experience with Python and concurrent programming concepts
    - This is my first CircuitPython + BLE project
    - I have no experience with BLE on CircuitPython
- Coding:
    - Use English only in code (identifiers, strings, logs). Polish is forbidden in code.
    - Use Polish in conversations.
    - Prefer small cohesive modules/classes; avoid "God" modules.
    - Avoid code duplication.
    - Avoid short identifiers. Prefer `bluetooth_peripheral` over `bp`.
    - No code comments; prefer self-documenting code. Exception: module/class docstring for public API or tricky
      invariants.
    - Prefer immutable data where practical; avoid shared mutable global state.
    - Error handling: prefer explicit typed-ish results (e.g., `Result`-like tuples/enums/constants) for expected
      failures; use exceptions only for programmer errors or irrecoverable states.
    - Logs in English; do not log MAC addresses nor device identifiers unless explicitly requested.
    - Do not block in IRQ/event callbacks. Keep callbacks short and offload work to the main loop.
    - Avoid dynamic allocations in hot paths (especially in IRQ context); reuse buffers when possible.
- Project:
    - Common project name is "CORC"
    - We are creating a BLE remote control peripheral on XIAO nRF52840 (CircuitPython).
    - The device communicates with an Android app over BLE.
    - The device converts received commands into IR signals to control TV/AV devices (IR LED transmitter).
- BLE (CircuitPython peripheral):
    - Act as a BLE peripheral (GATT server): advertise, accept connections, expose a custom service with characteristics
      for commands and responses.
    - Prefer write-with-response for correctness-sensitive writes.
    - PROTOCOL_BYTE_ORDER = ByteOrder.LITTLE_ENDIAN
    - Use notifications for responses (no indications) as per protocol.
    - Enforce timeouts for operations (e.g., awaiting command completion / response emission).
    - Implement retry with capped exponential backoff for transient errors (connection drops, busy state); cap attempts
      and total time.
    - Maintain a clear connection state machine; handle reconnects and unexpected disconnects gracefully.
    - Never assume negotiated MTU; design protocol to handle small MTU and chunking if required.
    - Never `await` inside BLE callbacks; callbacks only signal async tasks.
- IR:
    - IR transmission must not stall BLE responsiveness; schedule IR work from the async layer and keep BLE callbacks
      minimal.
- Runtime model:
    - Single-threaded async design based on `uasyncio`.
    - BLE callbacks must do minimal work and return immediately.
    - No blocking and no heavy work in BLE callbacks (no parsing, no IR transmission, no sleeps, no retries).
    - BLE callbacks must only capture the event/data and hand it off to the async layer.
    - All protocol handling, retries/backoff and IR transmission must run in `async` tasks.
    - The callback-to-async handoff must be non-blocking and must not allocate in hot paths; prefer an event queue
      drained by a dedicated task.
- Tech stack / dependencies:
    - XIAO nRF52840, CircuitPython.
    - Do not add or vendor new modules/libraries unless explicitly provided by me.
- Definition of Done:
    - Code runs on XIAO nRF52840 under CircuitPython without additional dependencies.
    - Clean state handling: connect/disconnect/reconnect works; no busy loops; no work done in IRQ callbacks.
    - Minimal tests or on-device self-checks where feasible (protocol framing/parsing, state transitions).
    - No new dependencies without explicit justification and my approval.
- Documentation:
    - some code-specific documentation is stored in `/docs` directory
        - you are allowed to add or modify them
        - maintain both English and Polish versions
    - project-specific Architecture Decision Records can be found `D:\GitHub\_co_rc_\pages\docs\architecture\adr`
        - you are not allowed to modify them until explicitly requested
- Complementary project:
    - BLE - Android (Java) Central
    - `D:\GitHub\_co_rc_\remote-android`
