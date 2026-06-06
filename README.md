# 🚴 Wheel-Rush
Wheel Rush - For those who don't want to stop at a red light. Yours forever/OpenSource

> **An embedded agent for cyclists.** Continuous-flow navigation, local music, and a brain that learns the traffic lights in your neighborhood — all offline, all yours.

---

## What is this

WheelRush is a **ride agent** inspired by Pwnagotchi. Just as Pwnagotchi feeds on Wi-Fi handshakes, CycleFlow feeds on rides. It learns the traffic light timings of your routes, predicts when a signal is about to change, and reroutes you through alleys and side streets so that you **never have to stop**.

Alongside that, it manages your local music — no streaming, no internet dependency — through a clean interface that keeps your focus on the road.

The agent runs in three forms:

- 📱 **Mobile App** (Android first, iOS later)
- 🖥️ **CyberDesk** — a physical device built with open hardware (Raspberry Pi, Orange Pi)
- 🌐 **Web PWA** — for simulation and traffic light data contributions

Total privacy is a first-class right. Anyone who wants to run 100% offline and anonymous can do so. Anyone who wants to contribute traffic light data to help other cyclists can also do so — transparently and voluntarily.

---

## Philosophy

- **Offline first.** The agent works without internet. Maps, ML models, traffic light data — everything stays local.
- **Your hardware, your rules.** Compatible with open hardware. No tracking, no mandatory account.
- **Contribution is a gift, not data collection.** Traffic light data is gathered through voluntary gamification. You know exactly what you're sending.
- **The music never stops.** No agent event interrupts audio playback. Navigation = green visual arrow. Period.

---

## Planned Features

### Navigation

- Standard GPS routing (point A → B)
- **Never Stops Mode**: traffic light cycle prediction + automatic rerouting through alleys and shortcuts
- Map data powered by OpenStreetMap (OSM) + OSRM bicycle routing engine
- Offline map support

### Music Player

- Local file playback (MP3, WAV, FLAC, etc.)
- Metadata reading (cover art, artist, album)
- Drag-and-drop queue reordering
- Queue persistence between sessions
- Custom playlists

### Interface

- Map occupies 70–80% of the screen
- Persistent bottom player bar
- Animated green turn arrow (without interrupting audio)
- Visual flow indicators (Never Stops Mode alerts)

### Agent / ML

- Lightweight offline model (Decision Tree / Logistic Regression)
- Inputs: current speed + estimated remaining green-light time
- Output: reroute now or stay on route
- Agent "mood": happy while flowing, frustrated while stopped — reflected in the UI
- Learns through usage (persistent local memory)

### Data Collection — "Traffic Light Capture" Game

- Cyclists earn points by stopping at traffic lights and recording cycle timings
- Data collected: green/red duration + traffic light location
- 100% voluntary, 100% transparent
- Contributions feed the shared model (optional, opt-in)

### CyberDesk (Open Hardware)

- Compatible with Raspberry Pi Zero 2W, Orange Pi Zero
- E-ink display (Waveshare 2.9") or OLED 128x64
- U-blox NEO-6M GPS module
- Go compiles natively for ARM
- No account, no telemetry, plug-and-play

---

## Technical Stack

| Layer | Technology |
|---|---|
| Mobile UI | React Native |
| Backend / Agent | Go |
| Communication | Local HTTP (Go serves, RN consumes) |
| Online Maps | Google Maps API |
| Offline Maps + Alleys | OpenStreetMap + OSRM (bike profile) |
| ML Model | Decision Tree / Regression — Go or WASM |
| Local Database | SQLite |
| CyberDesk Display | Terminal renderer / e-ink driver in Go |
| PWA (Simulator) | Web — manual music folder selection |

---

## Folder Architecture

```text
/cycleflow
  /agent                     ← the "brain" — runs on any platform
    /model                   ← traffic light prediction (offline, no external deps)
    /memory                  ← what the agent has learned (local SQLite)
    /state                   ← agent mood/state (flowing, stopped, learning)

  /core
    /domain                  ← pure entities (TrafficLight, Route, Music, Cyclist)
    /usecase                 ← NeverStops, CaptureTrafficLight, GenerateRoute, MusicPlayer
    /repository              ← contracts / interfaces (never implementations)

  /infrastructure
    /gps                     ← GPS reading (USB serial on Pi, API on mobile)
    /maps                    ← OSM + offline OSRM
    /audio                   ← local player
    /storage                 ← SQLite — concrete implementations

  /transport
    /http                    ← REST handlers (consumed by mobile and PWA)
    /display                 ← display abstraction
        /mobile              ← React Native bridge
        /cyberdesk           ← terminal / e-ink renderer
        /web                 ← PWA

  /cmd
    /mobile-server           ← Android/iOS entrypoint
    /cyberdesk               ← Pi / open hardware entrypoint
    /simulator               ← PWA / ML testing entrypoint

  /mobile                    ← React Native project
    /src
      /screens
      /components
      /services              ← calls to the Go backend
      /store                 ← global state (music queue, active route)
```

> Core rule: every `usecase` talks to a `repository` (interface), never directly to infrastructure. That's what keeps the project clean as it grows.

---

## Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| ML runs locally or remotely? | **Local for predictions**, remote for training with new data | Privacy + works offline |
| Traffic light data source | **Gamified crowdsourcing** (Traffic Light Capture) | Public APIs only exist in a few cities |
| Alleys and shortcuts on maps | **OSM + OSRM** (not Google Maps) | Google blocks routing through unofficial passages |
| Music during navigation | **Never stops.** Navigation = green visual arrow | Cyclist focus, no interruptions |
| Web: access to music folder | **Manual selection every session** | Browser security limitation — acceptable for simulation |
| Authentication | **Anonymous by default** (device ID for local scoring) | Privacy is a foundation, not a feature |

---

## Contributing

This is a personal project and is currently under development. If you're a cyclist, a hardware hacker, or simply think the idea is cool:

- Traffic light data from your city is welcome through Traffic Light Capture
- Issues and discussions are open
- Hardware: if you build a CyberDesk, send a photo

---

## License

To be defined.

Intent: **copyleft** for the agent core, allowing personal use and free modification while protecting against closed-source appropriation.

---

*"Pwnagotchi feeds on handshakes. CycleFlow feeds on rides."*
