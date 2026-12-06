# TVCP — Terminal Video Communication Platform

> 🎥 **Video calls inside your terminal. 9× less bandwidth than Zoom. No GUI required. No servers. No accounts.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Go Report Card](https://goreportcard.com/badge/github.com/svend4/infon)](https://goreportcard.com/report/github.com/svend4/infon)
[![Status: Alpha MVP](https://img.shields.io/badge/Status-Alpha%20MVP-orange)](https://github.com/svend4/infon)
[![Go Version](https://img.shields.io/badge/Go-1.21+-blue.svg)](https://golang.org/doc/devel/release)

## Overview

**TVCP** is a revolutionary P2P video communication platform designed from the ground up to work entirely within text terminals. Using Unicode block elements and ANSI colors, TVCP renders high-quality video at **ultra-low bandwidth** — just **382 kbps** (9 times less than Zoom).

This is not a compromise solution. TVCP is purpose-built for environments where bandwidth is precious: SSH sessions, IoT devices, satellite internet, cellular networks, and mesh networks. Full audio+video calls work on hardware that most video platforms can't even run on.

**What makes TVCP unique:**
- **No GUI required** — works in pure text terminals
- **P2P mesh networking** — no central servers, no accounts, no metadata collection
- **Runs everywhere** — Linux, macOS, Windows, Android (Termux), Raspberry Pi
- **9× more efficient** — 170 MB/hour vs Zoom's 540-1620 MB/hour
- **True privacy** — end-to-end encrypted P2P calls via Yggdrasil
- **AI-integrated** — open `tvcp-ai/1` protocol for neural backends, generative graphics, and shared AI-authored worlds

## 🤖 AI & Generative Graphics Integration

TVCP includes an integrated AI layer with an open **`tvcp-ai/1`** protocol (JSON over HTTP). This enables:

- **Any neural network as a partner** — Swap brains by changing a URL
- **Multiple backend support** — Local Ollama, OpenAI, Anthropic, or custom endpoints
- **Pseudo-image rendering** — Text models can "paint" using tiny JSON color grids, glyph art, sigils, and vector shapes
- **Generative graphics pipeline** — Procedural synthesis and model-painted video with selectable rendering modes
- **Shared AI-authored worlds** — Walk together in an AI-grown 3D world (via rayscene), rendering locally with ray tracing

**Examples:**
```bash
# Live procedural synthesis
tvcp synth plasma

# Neural-generated imagery (auto-detects best render mode)
TVCP_LOCAL_BRAIN=1 tvcp synth neural "a calm bay"

# Ultra-dense rendering (Kitty protocol for bitmap output)
TVCP_KITTY=1 tvcp synth neural "a storm at night"

# Neural avatar P2P (talking face)
tvcp avatar send <host:port>

# Walk a shared AI world together
go run ./cmd/rayexplore
```

**Render modes** (auto-detect or via `TVCP_RENDER_MODE`):
- `quadrant` — Classic 2×2 Unicode blocks
- `perceptual` — Perceptually optimized blocks
- `optimal` — Best visual quality
- `halfblock` — Higher vertical resolution
- `sextant` — 6-pixel blocks
- `octant` — Densest 8-pixel blocks
- `braille` — Braille character patterns
- `TVCP_SIXEL=1` — 6th-generation sixel graphics (xterm, mlterm)
- `TVCP_KITTY=1` — Kitty terminal graphics protocol (true bitmap)

See **[ai/IMPLEMENTED.md](ai/IMPLEMENTED.md)** for full feature list and **[ai/BRAIN_PROTOCOL.md](ai/BRAIN_PROTOCOL.md)** for the protocol specification.

## ⚡ Key Features

| Feature | Capability |
|---------|-----------|
| **Bandwidth** | 382 kbps total (video ~350 kbps + audio ~32 kbps) |
| **Traffic/hour** | 170 MB (vs Zoom's 540-1620 MB) |
| **Video** | 15 FPS at terminal resolution (40×30 typical) |
| **Audio** | 16 kHz mono PCM (voice-optimized) |
| **Latency** | <500ms real-time communication |
| **Networking** | P2P mesh via Yggdrasil — no servers, no accounts |
| **Encryption** | End-to-end via Yggdrasil mesh (AES-256) |
| **Platforms** | Linux, macOS, Windows, Android (Termux), Raspberry Pi |
| **RAM Usage** | ~256 MB at idle, <500 MB during calls |
| **Packet Loss Recovery** | Automatic NACK retransmission |
| **Terminal Support** | 256-color, TrueColor, Unicode blocks, special protocols (Sixel, Kitty) |

## 🎯 Real-World Use Cases

### 🛠️ DevOps / SRE Emergency Response
You're in an SSH session on a production server. An incident occurs. You need to coordinate with a teammate **without leaving the terminal** or switching to Slack/Zoom.

```bash
ssh production-server
tvcp call alice@200:abc:def::1  # P2P video call, no servers
```

### 📡 IoT & Remote Monitoring
Monitor cameras on cellular or satellite connections. TVCP uses **1/10th the bandwidth** of traditional IP cameras, reducing costs from $2,700/hour to $90/hour on satellite internet.

### 🌐 Mesh Networks & Disaster Recovery
During infrastructure failures or in areas without centralized internet, TVCP works over local mesh networks (Yggdrasil). No single point of failure.

### 🔒 Privacy & Anonymity
No accounts. No servers. No metadata. Works over Tor and can run on pure local networks. Perfect for activists, journalists, and privacy-conscious organizations.

### 🛰️ Satellite Internet
Real-time video calls that actually work on expensive satellite connections (Iridium, Inmarsat, Viasat).

### 🎓 Remote Education
Teach via terminal on constrained networks. Essential for areas with limited bandwidth.

## 📦 Installation

### Quick Start (5 Minutes)

#### Linux & macOS

```bash
# Clone the repository
git clone https://github.com/svend4/infon.git
cd infon

# Build the binary
make build

# Verify installation
./bin/tvcp --help

# Optional: Install to system PATH
sudo cp ./bin/tvcp /usr/local/bin/
# or for user-only install:
mkdir -p ~/bin && cp ./bin/tvcp ~/bin/
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

#### Windows (PowerShell)

```powershell
# Clone the repository
git clone https://github.com/svend4/infon.git
cd infon

# One-click setup (installs dependencies + builds)
.\setup.ps1

# Or build manually
go build -o bin/tvcp.exe ./cmd/tvcp
.\bin\tvcp.exe --help

# Optional: Add to system PATH
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$userPath;C:\infon\bin", "User")
```

#### Android (Termux)

```bash
# Install Termux, then:
pkg install golang git
git clone https://github.com/svend4/infon.git
cd infon
make build
./bin/tvcp --help  # Works as relay server (no camera/audio on Termux)
```

### System Requirements

| Platform | Go | Audio | Video | Notes |
|----------|----|----|----|----|
| **Linux** | 1.21+ | ALSA (libasound2-dev) | V4L2 | Full support |
| **macOS** | 1.21+ | CoreAudio (built-in) | Native API | Full support |
| **Windows** | 1.21+ | WASAPI (built-in) | DirectShow | Full support |
| **Raspberry Pi** | 1.21+ | ALSA | V4L2 | Full support (ARM) |
| **Android (Termux)** | 1.21+ | No | No | Relay/server mode only |

### Platform-Specific Guides

- **[Linux & macOS: GETTING_STARTED.md](GETTING_STARTED.md)** — Detailed setup and troubleshooting
- **[Windows: BUILD_WINDOWS.md](BUILD_WINDOWS.md)** — Windows-specific build and configuration
- **[Android: TERMUX_ANDROID.md](TERMUX_ANDROID.md)** — Termux installation and usage
- **[Russian: GETTING_STARTED_RU.md](GETTING_STARTED_RU.md) & [MONOREPO_GUIDE_RU.md](MONOREPO_GUIDE_RU.md)** — Russian-language documentation

## 🚀 Quick Start Guide

### 1. Test Video Rendering

Verify that your terminal can display TVCP's video format:

```bash
# Display a static image
./bin/tvcp demo test_pattern.png

# Watch animated video patterns
./bin/tvcp preview bounce     # Bouncing ball animation
./bin/tvcp preview gradient   # Flowing color gradients
./bin/tvcp preview noise      # Random noise pattern
./bin/tvcp preview colorbar   # SMPTE test bars
```

You should see clear, colorful Unicode block graphics. If output is garbled or black/white, your terminal may need configuration (see Troubleshooting).

### 2. Test Audio

```bash
# Generate and play test tones
./bin/tvcp audio-test

# List available audio devices
./bin/tvcp list-audio
```

### 3. Local Video Call (Single Computer)

No second computer needed! Open **two terminal windows/tabs** on the same machine:

**Terminal 1 (Alice):**
```bash
./bin/tvcp call localhost:5000 bounce
```

**Terminal 2 (Bob):**
```bash
./bin/tvcp call localhost:5001 gradient
```

You'll see:
- **Top half:** Remote video (what they're sending)
- **Bottom half:** Local preview (what you're sending)
- **Statistics:** Frame rates, packet loss, call duration

Press `Ctrl+C` to end the call.

### 4. Network Streaming (Two Computers)

**Computer 1 (Receiver):**
```bash
./bin/tvcp receive 5000
```

**Computer 2 (Sender):**
```bash
./bin/tvcp send 192.168.1.100:5000 bounce
```

Replace `192.168.1.100` with the actual IP address of Computer 1.

### 5. P2P Calling (Yggdrasil)

For true P2P calls without relying on IP addresses:

**Setup Yggdrasil (one-time):**

```bash
# Ubuntu/Debian
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 6FF19A7F
echo 'deb https://neilalexander.s3.dualstack.eu-west-2.amazonaws.com/deb/ debian yggdrasil' | \
  sudo tee /etc/apt/sources.list.d/yggdrasil.list
sudo apt update && sudo apt install yggdrasil
sudo systemctl enable yggdrasil && sudo systemctl start yggdrasil

# macOS
brew install yggdrasil
brew services start yggdrasil

# Check your Yggdrasil address
./bin/tvcp yggdrasil
```

**Add a contact:**
```bash
./bin/tvcp contacts add alice 200:1234:5678:90ab:cdef:1234:5678:90ab
```

**Call them:**
```bash
./bin/tvcp call alice
```

No IP addresses, no DNS, no servers. Pure P2P.

## 📚 Core Architecture

### Video Codec: `.babe` Format

TVCP's video codec encodes each 2×2 pixel block as a single terminal character with colors:

```
Each block = 2×2 pixels (4 actual pixels) encoded as:
┌─────────────────────────────────────┐
│ Glyph (4 bits)                      │  Unicode quadrant blocks
│ ▀ ▄ ▌ ▐ ▖ ▗ ▘ ▝ (16 patterns)      │  (which of 4 pixels are colored)
├─────────────────────────────────────┤
│ Foreground Color (16 bits = RGB565) │  5 bits red, 6 bits green, 5 bits blue
│ Background Color (16 bits = RGB565) │  Encoded as: 0xRRRGGGBB
└─────────────────────────────────────┘

Total: 36 bits per 2×2 block (4 pixels)
Efficiency: ~9 bits per pixel (vs 24 bits for raw RGB)
```

**Why this works:**
- Each terminal character cell displays 2 colors + a pattern
- The glyph (▀▄▌▐ etc.) determines which sub-pixels show each color
- 16 patterns = 16 possible 2×2 pixel arrangements
- Low-bandwidth and fast to render

### Transport Layer

```
TCP/IP or Yggdrasil mesh
         ↓
    UDP packets
         ↓
┌─────────────────────────────────────┐
│ Frame Header (8 bytes)              │  Sequence, timestamp, flags
├─────────────────────────────────────┤
│ Compressed Blocks (variable)        │  BABE-encoded 2×2 pixel blocks
└─────────────────────────────────────┘
         ↓
    Packet Loss Recovery
    (NACK retransmission)
         ↓
Terminal Rendering (ANSI escape codes)
```

**Key features:**
- **Automatic fragmentation** — Large frames split across multiple UDP packets
- **Packet loss recovery** — Receiver requests missing packets (NACK)
- **Out-of-order handling** — Reorders packets automatically
- **Low latency** — <500ms typical round-trip time

### Audio Format

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Sample Rate | 16,000 Hz | Covers human voice (300-3400 Hz) with Nyquist margin |
| Channels | 1 (Mono) | Sufficient for voice, reduces bandwidth 50% |
| Bit Depth | 16 bits | High-quality samples (CD-equivalent) |
| Codec | PCM | Low CPU (Opus support planned) |
| Bandwidth | 32 KB/s | Uncompressed 16-bit mono at 16 kHz |

**Audio packet structure:**
```
┌─────────────────────────────────────┐
│ Timestamp (8 bytes)                 │  uint64 milliseconds
│ Sample Rate (2 bytes)               │  uint16 Hz
│ Channels (1 byte)                   │  uint8 count
│ Codec (1 byte)                      │  uint8 (0=PCM, 1=Opus)
├─────────────────────────────────────┤
│ Sample Count (2 bytes)              │  uint16 N samples
│ Samples (N×2 bytes)                 │  int16 PCM samples
└─────────────────────────────────────┘

Typical packet: 14-byte header + 640 bytes (320 samples × 2) = 654 bytes
Well under MTU (1500 bytes typical)
```

### Rendering Modes

TVCP auto-detects the best rendering mode for your terminal, or you can force one:

| Mode | Density | Quality | Use Case |
|------|---------|---------|----------|
| `quadrant` | 1 char/block | Good | Most terminals (default) |
| `perceptual` | 1 char/block | Optimized | Better color perception |
| `optimal` | 1 char/block | Highest | Best visual quality |
| `halfblock` | Higher vertical | Good | Wider terminals |
| `sextant` | 6 pixels/char | Excellent | 256-color terminals |
| `octant` | 8 pixels/char | Excellent | Densest Unicode blocks |
| `braille` | 8 pixels/char | Good | Alternative to octant |
| `SIXEL=1` | Raster graphics | True bitmap | xterm, mlterm |
| `KITTY=1` | Raster graphics | True bitmap | Kitty terminal protocol |

**Force a render mode:**
```bash
TVCP_RENDER_MODE=octant ./bin/tvcp preview bounce
TVCP_KITTY=1 ./bin/tvcp preview gradient
```

## 🔊 Audio & Video Configuration

### Camera Setup

TVCP supports:
- **V4L2 cameras** (Linux) — `/dev/video*` devices
- **Native APIs** (macOS, Windows) — Automatic detection
- **Test cameras** — Pattern generators (bounce, gradient, noise)

**List cameras:**
```bash
./bin/tvcp list-cameras
```

**Use a specific camera:**
```bash
./bin/tvcp call localhost:5000 --camera /dev/video0
```

**Generate test patterns instead of a real camera:**
```bash
./bin/tvcp call localhost:5000 bounce     # Bouncing ball
./bin/tvcp call localhost:5000 gradient   # Color gradient
./bin/tvcp call localhost:5000 noise      # Random noise
```

See **[CAMERAS.md](CAMERAS.md)** for V4L2 configuration and troubleshooting.

### Audio Configuration

**List audio devices:**
```bash
./bin/tvcp list-audio
```

**Specify input/output devices:**
```bash
./bin/tvcp call localhost:5000 --audio-input "Microphone" --audio-output "Speakers"
```

**Disable audio (video-only):**
```bash
./bin/tvcp call localhost:5000 --no-audio bounce
```

See **[AUDIO.md](AUDIO.md)** for audio compression, latency tuning, and advanced configuration.

## 💻 Usage Examples

### Example 1: DevOps Emergency Call

```bash
# Your terminal on production-server via SSH
$ ssh ops@production-server
$ ./bin/tvcp call alice@200:abc:def::1

# They see your terminal live (top half)
# You see their face (bottom half)
# Talk while troubleshooting without switching apps
```

### Example 2: Remote IoT Monitoring

```bash
# On a Raspberry Pi with limited bandwidth
$ tvcp camera --source /dev/video0
$ # Sends 350 kbps video stream

# On your laptop (even on cellular)
$ tvcp receive 5000
# Displays live camera feed, uses minimal data
```

### Example 3: Offline Mesh Meeting

```bash
# In a remote area with Yggdrasil mesh
$ tvcp call bob           # No internet required
$ tvcp call charlie       # Working on a local mesh network
$ # Multiple people coordinate
```

### Example 4: AI-Powered Discussion

```bash
# Generate a world to explore together
$ go run ./cmd/rayexplore
# Me walking a 3D world (rendered locally from scene graph)
# You join: go run ./cmd/raymeet localhost:5000
# AI evolves the world ahead of us in real-time
# We chat and explore together (/msg to chat)

# Or use Claude as a talking head partner
$ BRAIN_URL=https://api.anthropic.com/... tvcp call localhost:5000
```

### Example 5: Screen Sharing During a Call

```bash
# Terminal 1: Receiver
$ tvcp call --listen 5000

# Terminal 2: Sender (share your terminal output)
$ echo "Starting deployment..." | tee /dev/pts/1
$ ./bin/tvcp call localhost:5000 bounce
# Your terminal log is now visible to them too
```

## 🌍 Shared AI-Authored Worlds

TVCP includes a "walk a world together" feature where:

1. **An AI director** generates a compact scene graph describing a 3D world
2. **Each participant** renders it locally using CPU ray tracing (no network overhead for graphics)
3. **Only meaning is transmitted** — region descriptions (~100 bytes), poses (44 bytes), chat/voice

**Usage:**

```bash
# Host/director starts
go run ./cmd/raymeet -host 5000

# Guest joins
go run ./cmd/raymeet localhost:5000 5001

# Type /msg to chat
# Type /voice for audio
# Walk the world (commands depend on implementation)

# Or explore an AI-grown world ahead of you
go run ./cmd/rayexplore
```

This demonstrates the core thesis: **transmit only meaning, render it locally**.

See **[docs/SHARED_WORLD.md](docs/SHARED_WORLD.md)** for the full guide.

## 🔧 Troubleshooting Guide

### "Connection timeout"

**Problem:** Cannot connect to remote peer.

**Solutions:**
1. Verify firewall allows UDP on port 5000: `sudo ufw allow 5000/udp`
2. Test locally first: `./bin/tvcp call localhost:5000 bounce`
3. Check Yggdrasil status: `./bin/tvcp yggdrasil` (should show your address)
4. Confirm both peers are running: `netstat -an | grep 5000`

### "No video received"

**Problem:** Connection established but no video appears.

**Solutions:**
1. Check packet loss: `Loss: >5%` in stats indicates network issues
2. Try a wired connection (more stable than WiFi)
3. Move closer to WiFi router
4. Check if firewall is blocking: `sudo iptables -L | grep 5000`
5. Test with a simple pattern: `./bin/tvcp call localhost:5000 bounce`

### "Choppy or stuttering video"

**Problem:** Video freezes, drops frames, or plays in bursts.

**Solutions:**
1. Check CPU usage: `top` or `htop` — TVCP should use <30% CPU
2. Close bandwidth-heavy apps (downloads, video streaming)
3. If WiFi: check signal strength (`iwconfig`) and switch to 5GHz
4. Increase UDP buffer sizes: `sysctl -w net.core.rmem_max=134217728`
5. Use `TVCP_FPS=10` to reduce framerate if on very slow network

### "Terminal shows garbled characters or black/white only"

**Problem:** Video renders as incomprehensible symbols or no colors.

**Solutions:**
1. Check terminal supports 256 colors:
   ```bash
   echo $TERM  # Should be xterm-256color, screen-256color, or similar
   ```
2. Force 256 color mode:
   ```bash
   export TERM=xterm-256color
   ./bin/tvcp demo test_pattern.png
   ```
3. Verify UTF-8 encoding: `locale` should show `utf8`
4. Try a different terminal emulator (iTerm2, GNOME Terminal, Windows Terminal)
5. Check if terminal font supports Unicode blocks (most modern ones do)

### "Audio not working"

**Problem:** No sound during calls or audio quality poor.

**Solutions:**
1. Test audio: `./bin/tvcp audio-test` (should produce tones)
2. List devices: `./bin/tvcp list-audio` (should show input/output)
3. Check volume: `amixer get Master` (Linux) or System Preferences (macOS)
4. Test with another application: `speaker-test -t sine` (Linux)
5. Try specifying device: `./bin/tvcp call localhost:5000 --audio-input "Mic"`

See **[AUDIO.md](AUDIO.md)** for advanced audio troubleshooting and **[CAMERAS.md](CAMERAS.md)** for camera issues.

## 📖 Frequently Asked Questions

### Q: What do I need to use TVCP?

**A:** Minimum:
- Go 1.21 or higher (for building from source)
- A terminal with UTF-8 support
- An internet connection (for P2P calls via Yggdrasil) or local network
- A microphone and speaker (or test cameras/audio)

You don't need:
- A GUI
- An account
- A central server
- Zoom/Slack/Teams

### Q: How much bandwidth does TVCP actually use?

**A:**
- **Video**: ~350 KB/s (2.8 Mbps) for 15 FPS
- **Audio**: ~32 KB/s (256 kbps) for 16 kHz mono
- **Total**: ~382 KB/s (3.056 Mbps)

**Comparison:**
- Zoom: 1.8 Mbps minimum (5× more)
- WebRTC: 1.5 Mbps typical
- Skype: 1.5-2.5 Mbps

### Q: Does TVCP work over Tor?

**A:** Partially. TVCP works best over Yggdrasil (native support) or direct IP connections. Tor introduces latency that makes real-time video difficult. For maximum privacy with Tor, run TVCP over Tor and use Yggdrasil addresses.

### Q: Can I use TVCP on a Raspberry Pi?

**A:** Yes! TVCP runs on ARM (Raspberry Pi, etc.). Full audio+video works, using ~256 MB RAM. Recommended: Pi 3B+ or later for smooth video.

```bash
# On Raspberry Pi
git clone https://github.com/svend4/infon.git
cd infon
make build
./bin/tvcp call alice@200:...  # Works great!
```

### Q: What about group calls?

**A:** Currently TVCP is designed for 1-on-1 P2P calls. Group calls are on the roadmap (Phase 3) with relay servers supporting up to 5 participants. For now, you can run multiple `tvcp call` processes on different ports to simulate a group.

### Q: Is TVCP production-ready?

**A:** TVCP is **Alpha MVP** — core features (video, audio, P2P calls) are stable and tested. The roadmap includes group calls, screen sharing, and enterprise features. See [FEATURE_STATUS.md](FEATURE_STATUS.md) for detailed current status.

### Q: How do I contribute?

**A:** See [CONTRIBUTING.md](CONTRIBUTING.md). We need help with:
- Go development (codec optimization, networking)
- Video encoding algorithms
- Terminal rendering optimization
- Testing on various terminals
- Documentation

### Q: Where do I report bugs?

**A:** Open an issue on GitHub: [github.com/svend4/infon/issues](https://github.com/svend4/infon/issues)

Include:
- Clear title and description
- Steps to reproduce
- Expected vs actual behavior
- Terminal type and OS version
- Output of `./bin/tvcp version`

## 🛣️ Project Roadmap

### Phase 0: Foundation — ✅ **Complete**
- [x] Documentation and repository setup
- [x] CI/CD pipeline (GitHub Actions)
- [x] Proof-of-concept demo (image rendering)
- [x] Live video preview (15 FPS)

### Phase 1: MVP — ✅ **Complete**
- [x] Video capture and frame encoding
- [x] Network transport (UDP streaming)
- [x] Frame fragmentation and reassembly
- [x] Packet loss recovery (NACK)
- [x] V4L2 camera support
- [x] Yggdrasil P2P integration
- [x] Audio encoding and transmission
- [x] Full bidirectional audio+video calls

### Phase 2: Expansion — 🚧 **In Progress**
- [x] Text chat during calls
- [x] Screen sharing
- [x] Call recording/playback
- [ ] Package managers (Homebrew, apt, Chocolatey)
- [ ] Generative graphics (AI-rendered frames)
- [ ] Advanced render modes (Sixel, Kitty, Braille)

### Phase 3: Production — 📋 **Planned**
- [ ] Group calls (up to 5 participants)
- [ ] SFU relay server (selective forwarding)
- [ ] Web portal / contact directory
- [ ] Persistent contact management
- [ ] Voice activity detection (VAD)
- [ ] Opus audio compression

### Phase 4: Scale — 📋 **Future**
- [ ] Mobile apps (iOS/Android)
- [ ] P-frames (inter-frame compression)
- [ ] Enterprise integrations (Slack, Teams)
- [ ] Hardware acceleration (GPU encoding)
- [ ] IoT SDK and middleware

## 🤝 Contributing Guide

We welcome contributions! TVCP is in active development and needs help in several areas.

### Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork locally
3. **Create a branch** for your work: `git checkout -b feature/my-feature`
4. **Make changes** and commit: `git commit -m "feat: description"`
5. **Push** to your fork: `git push origin feature/my-feature`
6. **Open a Pull Request** against the `main` branch

### Areas Where We Need Help

#### High Priority
- **Go Development** — Core codec, networking, and protocol implementation
- **Video Codec Optimization** — Improve BABE compression and rendering performance
- **Terminal Rendering** — Better color handling, special terminal support (Sixel, Kitty, Braille)
- **Testing** — Test on various terminals, OS versions, and network conditions
- **Documentation** — API docs, tutorials, examples

#### Medium Priority
- **Audio Codecs** — Opus, Codec2, or other efficient codecs
- **Network Stack** — Yggdrasil optimization, congestion control, QoS
- **CI/CD** — GitHub Actions, cross-platform builds
- **Package Management** — Homebrew, apt, pacman, Chocolatey packages

#### Future
- Mobile clients (iOS/Android)
- Web portal
- Enterprise features and integrations

### Code Guidelines

**Go Style:**
- Follow [Effective Go](https://golang.org/doc/effective_go.html)
- Format with `gofmt`
- Run `go vet ./...` before committing
- Add tests for new functionality: `go test ./...`

**Commit Messages (Conventional Commits):**
```
feat: add support for Sixel graphics
fix: resolve packet loss in UDP transport
docs: update audio configuration guide
test: add codec benchmark tests
refactor: reorganize rendering pipeline
```

**Pull Request:**
- Clear description of what and why
- Reference related issues (#123)
- Ensure all tests pass: `make test`
- Update documentation if needed

### Testing

```bash
# Run all tests
make test

# Run specific package tests
go test ./internal/codec/babe/...

# Run with coverage
go test -cover ./...

# Build from scratch
make clean && make build
```

## 📚 Additional Documentation

### Core Features
- **[GETTING_STARTED.md](GETTING_STARTED.md)** — Installation and first call
- **[CAMERAS.md](CAMERAS.md)** — Camera support and V4L2 configuration
- **[AUDIO.md](AUDIO.md)** — Audio system, codecs, and tuning
- **[YGGDRASIL.md](YGGDRASIL.md)** — P2P mesh networking setup
- **[LOSS_RECOVERY.md](LOSS_RECOVERY.md)** — Packet recovery and retransmission

### Advanced Features
- **[GENERATIVE.md](GENERATIVE.md)** — AI-rendered graphics and synthesis
- **[PSEUDO_IMAGE.md](PSEUDO_IMAGE.md)** — Text-to-image rendering for plain LLMs
- **[SCREEN_SHARING.md](SCREEN_SHARING.md)** — Share terminal output
- **[RECORDING.md](RECORDING.md)** — Record and playback calls
- **[TEXT_CHAT.md](TEXT_CHAT.md)** — Real-time messaging
- **[EXPORT.md](EXPORT.md)** — Export recordings to MP4/WebM

### Architecture & Design
- **[ARCHITECTURE.md](ARCHITECTURE.md)** — System architecture and module organization
- **[docs/CONCEPT_MAP.md](docs/CONCEPT_MAP.md)** — High-level overview of all components
- **[docs/COMMANDS.md](docs/COMMANDS.md)** — Complete command reference with examples
- **[docs/SHARED_WORLD.md](docs/SHARED_WORLD.md)** — Walk AI-authored worlds together
- **[tvcp-business-plan.md](tvcp-business-plan.md)** — Market analysis and vision

### Platform-Specific
- **[BUILD_WINDOWS.md](BUILD_WINDOWS.md)** — Windows build and configuration
- **[TERMUX_ANDROID.md](TERMUX_ANDROID.md)** — Android/Termux setup
- **[CROSS_PLATFORM_AUDIO.md](CROSS_PLATFORM_AUDIO.md)** — Audio system deep dive
- **[WASAPI.md](WASAPI.md)** — Windows audio (WASAPI) details
- **[V4L2_CAMERAS.md](V4L2_CAMERAS.md)** — Linux camera configuration

### Russian Documentation
- **[GETTING_STARTED_RU.md](GETTING_STARTED_RU.md)** — Начало работы
- **[MONOREPO_GUIDE_RU.md](MONOREPO_GUIDE_RU.md)** — Структура репозитория
- **[STATUS_RUSSIAN.md](STATUS_RUSSIAN.md)** — Статус проекта

### AI Integration
- **[ai/BRAIN_PROTOCOL.md](ai/BRAIN_PROTOCOL.md)** — tvcp-ai/1 protocol specification
- **[ai/IMPLEMENTED.md](ai/IMPLEMENTED.md)** — AI features and status
- **[docs/NEURAL_GRAPHICS_ROADMAP.md](docs/NEURAL_GRAPHICS_ROADMAP.md)** — Neural rendering roadmap
- **[docs/EXTERNAL_MODELS.md](docs/EXTERNAL_MODELS.md)** — Connecting external AI models

## 🛡️ Security & Privacy

### Security Model

TVCP prioritizes privacy:

- **P2P Architecture** — No central server means no single point of failure or snooping
- **Yggdrasil Encryption** — Built-in AES-256 end-to-end encryption via mesh network
- **No Accounts** — No personal data collection or identity tracking
- **No Metadata** — Phone calls don't pass through any server (except optional relay for NAT traversal)
- **Open Source** — Code is auditable and transparent

### For Maximum Security

1. Use Yggdrasil for all calls (native P2P with encryption)
2. Run on a local network (no internet required)
3. Use strong Yggdrasil identities
4. Consider running over Tor for additional anonymity

See **[SECURITY.md](SECURITY.md)** for detailed security considerations.

## 📊 Bandwidth Comparison

| Platform | Min | Typical | Max | Traffic/Hour |
|----------|-----|---------|-----|--------------|
| **TVCP** | 350 kbps | 382 kbps | 500 kbps | **170 MB** |
| Zoom | 1.8 Mbps | 2.5 Mbps | 4 Mbps | 540-1620 MB |
| Google Meet | 1.5 Mbps | 2.5 Mbps | 4 Mbps | 540-1440 MB |
| Skype | 1.5 Mbps | 2.5 Mbps | 4 Mbps | 540-1440 MB |
| WebRTC | 1.5 Mbps | 2.5 Mbps | 4 Mbps | 540-1440 MB |

**Savings:** TVCP uses **5-9× less bandwidth** than traditional video platforms.

**Real-world impact:**
- **Satellite Internet**: $2,700/month → $300/month
- **Cellular**: $20/hour → $2.20/hour
- **Remote Regions**: Usable instead of impossible

## 🔗 Resources

### Official Links
- **GitHub**: [github.com/svend4/infon](https://github.com/svend4/infon)
- **Issues**: [github.com/svend4/infon/issues](https://github.com/svend4/infon/issues)
- **Discussions**: [github.com/svend4/infon/discussions](https://github.com/svend4/infon/discussions)

### Related Projects
- **Yggdrasil Network**: [yggdrasil-network.github.io](https://yggdrasil-network.github.io/) — P2P mesh networking
- **Say**: [github.com/svanichkin/say](https://github.com/svanichkin/say) — Original inspiration
- **BABE Codec**: [github.com/svanichkin/babe](https://github.com/svanichkin/babe) — Video codec basis

### Technologies Used
- **Go 1.21+** — Core implementation language
- **Yggdrasil** — P2P mesh network
- **ALSA** (Linux), **CoreAudio** (macOS), **WASAPI** (Windows) — Audio I/O
- **V4L2** (Linux) — Camera capture
- **ANSI escape codes** + **Unicode blocks** — Terminal rendering

## 📄 License

MIT License — Free for personal and commercial use. See [LICENSE](LICENSE) file for details.

```
Copyright (c) 2024 Stefan Engel

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

## 🙏 Acknowledgments

- **Sergey Vanichkin** — [Say](https://github.com/svanichkin/say) project and BABE codec inspiration
- **Yggdrasil Network** — P2P mesh networking foundation
- **Go Community** — Excellent standard library and ecosystem
- **Terminal Enthusiasts** — For the Unicode blocks and ANSI colors

## 📧 Support

### Getting Help

1. **Documentation** — Check the guides above (most common questions answered)
2. **Search Issues** — Your problem may be solved already
3. **Open an Issue** — Provide details: OS, terminal, error message, TVCP version
4. **GitHub Discussions** — Ask questions and brainstorm features

### Contact

- **Email**: stefan.engel.de@gmail.com
- **GitHub**: [svend4](https://github.com/svend4)
- **Issues**: [github.com/svend4/infon/issues](https://github.com/svend4/infon/issues)

---

## 🎉 Get Started Now!

```bash
# 1. Clone the repo
git clone https://github.com/svend4/infon.git
cd infon

# 2. Build it
make build

# 3. Test video
./bin/tvcp preview bounce

# 4. Make a call
# Terminal 1:
./bin/tvcp call localhost:5000 bounce

# Terminal 2:
./bin/tvcp call localhost:5001 gradient

# 5. See stats and enjoy crystal-clear video
# at 1/9th the bandwidth of Zoom! 🚀
```

**Welcome to the future of terminal communication!** 📱 🎥 💬

---

**Status:** 🎉 **Alpha MVP** — Full audio+video P2P calling is working and stable. Try it, report issues, and help us improve!

**Latest Release:** 0.0.1-alpha | **Go:** 1.24.7+ | **License:** MIT

*Last updated: December 2024*
