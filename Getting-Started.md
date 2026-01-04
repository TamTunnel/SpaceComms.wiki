# Getting Started

## Quick Start

### Prerequisites

- Rust 1.83+ (`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`)

### Build and Run

```bash
# Clone the repository
git clone https://github.com/TamTunnel/SpaceComms.git
cd SpaceComms

# Build the core service
cd spacecomms-core
cargo build --release

# Start a node with example config
cargo run -- start --config ../examples/config.yaml
```

## Running Demos

### Quick CLI Demo

Demonstrates CDM propagation between two nodes.

```bash
cd examples
./demo.sh
```

### GUI Demo

Launches a visual dashboard with real-time network visualization.

```bash
cd examples
./demo-gui.sh
# Open http://localhost:3000
```

### Secure Demo (mTLS)

Demonstrates secure peer communication with mutual TLS.

```bash
cd dev-certs && ./generate-certs.sh
cd ../examples
./demo-secure.sh
```

For more details, see the [Demo Guide](https://github.com/TamTunnel/SpaceComms/blob/main/docs/demo-guide.md).
