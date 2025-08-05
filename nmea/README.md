# Python NMEA 0183 Simulator

A comprehensive Python-based NMEA 0183 data simulator for marine equipment testing, development, and training applications.

## Overview

This project provides a realistic NMEA 0183 data stream simulator that can generate various sentence types with configurable parameters. It's designed with a modular architecture separating the core NMEA library from the simulation engine.

## Features

### Core NMEA Library
- ✅ NMEA 0183 sentence parsing and encoding
- ✅ Comprehensive data types (Position, Time, Speed, Bearing, etc.)
- ✅ Sentence validation and checksum calculation
- ✅ Support for GGA and RMC sentences
- ✅ Extensible architecture for additional sentence types

### Simulation Engine
- ✅ Realistic GPS position simulation with movement variation
- ✅ Time management with configurable speed factors
- ✅ Multi-threaded architecture for concurrent operations
- ✅ Configurable sentence generation rates

### Output Options
- ✅ **File Output**: Log to files with rotation support
- ✅ **TCP Server**: Multi-client TCP server for network distribution
- ✅ **UDP Broadcast**: UDP broadcast/multicast for network distribution

### Configuration System
- ✅ YAML-based configuration files
- ✅ Flexible vessel and movement parameters
- ✅ Configurable sentence types and rates
- ✅ Multiple output handler configuration

### AIS Message Support
- ✅ **Type 1, 2, 3**: Position reports for Class A vessels
- ✅ **Type 4**: Base station reports
- ✅ **Type 5**: Static and voyage data for Class A vessels
- ✅ **Type 9**: Standard SAR aircraft position report
- ✅ **Type 18**: Position reports for Class B vessels
- ✅ **Type 19**: Extended Class B position reports
- ✅ **Type 21**: Aids to navigation reports
- ✅ **Type 24**: Static data reports for Class B vessels

### Multi-Vessel Simulation
- ✅ Support for multiple vessels in a single simulation
- ✅ Configurable vessel types (cargo ships, tankers, fishing vessels, etc.)
- ✅ Realistic movement patterns (linear, circular, random walk, waypoint)
- ✅ Base stations and aids to navigation

### Enhanced Configuration
- ✅ YAML-based scenario configuration
- ✅ Vessel templates for common ship types
- ✅ Predefined scenarios (San Francisco Bay, English Channel)
- ✅ Comprehensive vessel metadata (MMSI, call sign, dimensions, etc.)

### Trace Logging
- ✅ Detailed JSON-based trace logging
- ✅ Message generation tracking
- ✅ Performance analysis tools
- ✅ Error reporting and debugging


## Installation

### Prerequisites
- Python 3.8 or higher
- PyYAML library

### Setup
1. Extract the archive to your desired location
2. Navigate to the project directory:
   ```bash
   cd nmea-simulator
   ```

3. Install dependencies:
   ```bash
   pip3 install pyyaml
   ```

## Quick Start

### 1. Basic File Output Simulation
Run a simple 60-second simulation that outputs to a file:

```bash
python3 examples/simple_simulation.py
```

This will:
- Generate GGA and RMC sentences at 1Hz
- Simulate vessel movement from San Francisco Bay
- Output to `nmea_output.log`
- Display real-time position updates

### 2. Network Distribution Simulation
Run a simulation with TCP and UDP network outputs:

```bash
python3 examples/network_simulation.py
```

This will:
- Start TCP server on port 10110
- Start UDP broadcast on port 10111
- Include built-in test clients
- Display network activity in real-time

### 3. Custom Configuration
Create your own configuration file or modify existing ones:

```bash
# Copy example configuration
cp config/example_config.yaml config/my_config.yaml

# Edit configuration
nano config/my_config.yaml

# Run with custom configuration
python3 -c "
from simulator.core.engine import SimulationEngine
from simulator.config.parser import ConfigParser
from simulator.outputs.factory import OutputFactory

config = ConfigParser.from_file('config/my_config.yaml')
engine = SimulationEngine(config)

if hasattr(config, 'output_configs'):
    handlers = OutputFactory.create_output_handlers(config.output_configs)
    for handler in handlers:
        engine.add_output_handler(handler)

engine.start()
input('Press Enter to stop...')
engine.stop()
"
```

### 4. Basic AIS Simulation
Run script for validation tests: 
```bash
python3 examples/ais_validation.py
```

Run comprehensive simulation:

```bash
python3 examples/comprehensive_ais_simulation.py
```

### 5. Creating custom multi-vessel scenario

```python
from simulator.config.multi_vessel import MultiVesselConfigManager
from simulator.core.enhanced_engine import EnhancedSimulationEngine

# Create configuration manager
config_manager = MultiVesselConfigManager()

# Create scenario
scenario = config_manager.create_scenario("my_scenario", "Custom test scenario")

# Add vessel from template
vessel_config = config_manager.create_vessel_from_template(
    'container_ship', 
    mmsi=367001234, 
    name='TEST VESSEL',
    position=Position(37.7749, -122.4194)
)
config_manager.add_vessel_to_scenario("my_scenario", vessel_config)

# Create and start simulation
engine = EnhancedSimulationEngine(SimulationConfig())
engine.add_vessel(vessel_config)
engine.start()
```

## Configuration Guide

### Basic Configuration Structure

```yaml
simulation:
  duration: 300        # Simulation duration in seconds
  time_factor: 1.0     # Speed multiplier (1.0 = real-time)
  start_time: null     # ISO format or null for current time

vessel:
  name: "My Vessel"
  initial_position:
    latitude: 37.7749   # Decimal degrees
    longitude: -122.4194
  initial_speed: 10.0   # Knots
  initial_heading: 45.0 # Degrees true

movement:
  speed_variation: 2.0     # Speed variation in knots
  course_variation: 10.0   # Course variation in degrees
  position_noise: 0.00001  # GPS noise in degrees

sentences:
  - type: GGA           # Sentence type
    talker_id: GP       # Talker ID (GP, GL, GA, etc.)
    rate: 1.0          # Generation rate in Hz
    enabled: true

outputs:
  - type: file
    enabled: true
    path: "output.log"
    
  - type: tcp
    enabled: true
    host: "0.0.0.0"
    port: 10110
    
  - type: udp
    enabled: true
    host: "255.255.255.255"
    port: 10111
    broadcast: true
```

### Output Handler Options

#### File Output
```yaml
- type: file
  enabled: true
  path: "nmea_output.log"
  append: true                    # Append to existing file
  auto_flush: true               # Auto-flush writes
  rotation_size_mb: 10           # Rotate when file exceeds size
  rotation_time_hours: 24        # Rotate every N hours
  max_files: 5                   # Keep N rotated files
```

#### TCP Server Output
```yaml
- type: tcp
  enabled: true
  host: "0.0.0.0"               # Bind address
  port: 10110                   # Port number
  max_clients: 10               # Maximum concurrent clients
  client_timeout: 30.0          # Client timeout in seconds
  send_timeout: 5.0             # Send timeout in seconds
```

#### UDP Broadcast Output
```yaml
- type: udp
  enabled: true
  host: "255.255.255.255"       # Broadcast address
  port: 10111                   # Port number
  broadcast: true               # Enable broadcast
  multicast_group: null         # Multicast group (optional)
  multicast_ttl: 1              # Multicast TTL
  send_timeout: 1.0             # Send timeout in seconds
```

### Vessel Templates
The simulator includes predefined templates for common vessel types:
- `cargo_ship`: General cargo vessels
- `container_ship`: Container ships
- `tanker`: Oil/chemical tankers
- `fishing_vessel`: Fishing boats
- `pleasure_craft`: Recreational boats (Class B)
- `pilot_vessel`: Pilot boats
- `tug`: Tugboats

### Scenario Files
Scenarios can be defined in YAML format:
```yaml
name: my_scenario
description: "Custom simulation scenario"
duration: 1800  # 30 minutes
vessels:
  - template: container_ship
    mmsi: 367001234
    name: "TEST VESSEL"
    position:
      latitude: 37.7749
      longitude: -122.4194
    initial_heading: 90
    initial_speed: 15.0
```

## NMEA Sentence Types

### Currently Supported

#### GGA - Global Positioning System Fix Data
Contains position, time, fix quality, and satellite information.

Example: `$GPGGA,120044,3746.4953,N,12225.1625,W,1,8,1.2,50.0,M,19.6,M,,*4A`

#### RMC - Recommended Minimum Navigation Information
Contains position, time, date, speed, course, and status information.

Example: `$GPRMC,120044,A,3746.4953,N,12225.1625,W,5.0,43.3,260625,6.1,E,A*20`

## AIS Message Details

### Message Timing
The simulator follows ITU-R M.1371 timing requirements:
- **Type 1/2/3**: 2-10 seconds (speed dependent)
- **Type 4**: Every 10 seconds
- **Type 5**: Every 6 minutes
- **Type 18**: 30 seconds (Class B)
- **Type 21**: Every 3 minutes
- **Type 24**: Every 6 minutes

### Binary Encoding
All AIS messages are properly encoded using 6-bit ASCII as specified in ITU-R M.1371:
- Binary data packed into 6-bit values
- ASCII characters 48-119 (0-9, :;<=>?@A-W, `a-w)
- Proper padding for incomplete 6-bit groups
- Multi-part message support for long payloads

### NMEA Compliance
Generated AIVDM sentences follow NMEA 0183 standard:
```
!AIVDM,1,1,,A,13HOI:0P1kG?Vl@EWFk3NReh0000,0*75
```
- Proper sentence structure
- Correct checksums
- Channel assignment (A/B)
- Multi-part message sequencing


## Testing Network Outputs

### TCP Client Test
```bash
# Connect to TCP server and display received sentences
telnet localhost 10110
```

### UDP Client Test
```bash
# Listen for UDP broadcasts (Linux/Mac)
nc -u -l 10111

# Or use Python
python3 -c "
import socket
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
    s.bind(('', 10111))
    while True:
        data, addr = s.recvfrom(1024)
        print(f'{addr[0]}: {data.decode()}'.strip())
"
```

## Output Formats

### File Output
```
$GPGGA,123456.789,3746.4953,N,12225.1625,W,1,8,1.2,50.0,M,19.6,M,,*48
$GPRMC,123456.789,A,3746.4953,N,12225.1625,W,12.3,89.0,020725,0.0,E*6B
!AIVDM,1,1,,A,13HOI:0P1kG?Vl@EWFk3NReh0000,0*75
```

### Network Streaming
- **TCP**: Port 10110 (configurable)
- **UDP**: Port 10111 (configurable)
- Real-time sentence streaming
- Multiple client support

### Trace Logging
```json
{
  "timestamp": "2025-07-04T03:09:12.123456",
  "event_type": "message_generated",
  "vessel_mmsi": 367001234,
  "message_type": 1,
  "sentences": ["!AIVDM,1,1,,A,13HOI:0P1kG?Vl@EWFk3NReh0000,0*75"],
  "input_data": {"mmsi": 367001234, "latitude": 37.7749, ...},
  "processing_time_ms": 1.23
}
```

## Project Structure

```
nmea-simulator/
├── nmea_lib/                    # Core NMEA library
│   ├── sentences/               # Sentence implementations
│   │   ├── gga.py              # GGA sentence
│   │   └── rmc.py              # RMC sentence
│   ├── types/                  # Data types
│   │   ├── position.py         # Position handling
│   │   ├── datetime.py         # Time/date handling
│   │   ├── units.py            # Speed/bearing/distance
│   │   └── enums.py            # Enumerations
│   ├── base.py                 # Base classes
│   ├── parser.py               # Sentence parsing
│   ├── validator.py            # Validation utilities
│   └── factory.py              # Sentence factory
├── simulator/                  # Simulation engine
│   ├── core/                   # Core components
│   │   ├── engine.py           # Main simulation engine
│   │   └── time_manager.py     # Time management
│   ├── generators/             # Data generators
│   │   └── position.py         # Position generation
│   ├── outputs/                # Output handlers
│   │   ├── base.py             # Base output handler
│   │   ├── file.py             # File output
│   │   ├── tcp.py              # TCP server output
│   │   ├── udp.py              # UDP broadcast output
│   │   └── factory.py          # Output factory
│   └── config/                 # Configuration
│       └── parser.py           # Config file parser
├── config/                     # Configuration files
│   ├── example_config.yaml     # Basic example
│   └── network_config.yaml     # Network example
├── examples/                   # Usage examples
│   ├── simple_simulation.py    # Basic file output
│   └── network_simulation.py   # Network distribution
├── tests/                      # Unit tests
│   └── test_nmea_lib.py        # Core library tests
└── docs/                       # Documentation
```

## Development and Testing

### Running Unit Tests
```bash
python3 -m unittest tests.test_nmea_lib -v
```

### Validating NMEA Output
```bash
# Check generated sentences
python3 -c "
from nmea_lib import SentenceValidator
with open('nmea_output.log') as f:
    for i, line in enumerate(f):
        if line.startswith('\$'):
            valid = SentenceValidator.is_valid(line.strip())
            print(f'Line {i+1}: {valid} - {line.strip()[:50]}...')
"
```

### Adding New Sentence Types
1. Create new sentence class in `nmea_lib/sentences/`
2. Register with factory in `nmea_lib/sentences/__init__.py`
3. Add generator method to simulation engine
4. Update configuration parser if needed

### Test Coverage
- All AIS message types (1,2,3,4,5,9,18,19,21,24)
- Multi-part message handling
- Error conditions and edge cases
- Performance under load
- Network reliability


## Troubleshooting

### Common Issues

#### "Permission denied" on network ports
- Use ports > 1024 for non-root users
- Check firewall settings
- Ensure ports are not already in use

#### "Module not found" errors
- Ensure you're running from the project root directory
- Check Python path and imports
- Install required dependencies

#### TCP clients can't connect
- Verify server is running and listening
- Check host/port configuration
- Test with telnet first

#### UDP broadcasts not received
- Check network configuration
- Verify broadcast addresses
- Test on localhost first

### Debug Mode
Enable verbose output by modifying the examples:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

## Performance Notes

- File output: ~1000+ sentences/second
- TCP output: ~500+ sentences/second per client
- UDP output: ~1000+ sentences/second
- Memory usage: ~10-50MB depending on configuration

## License

This project is open source. See LICENSE file for details.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## Support

For issues and questions:
1. Check this README and configuration examples
2. Review the unit tests for usage patterns
3. Examine the example scripts
4. Check the troubleshooting section

## Version History

- v1.0.0: Initial release with GGA/RMC support and network outputs
- Core NMEA library with parsing and validation
- Multi-threaded simulation engine
- File, TCP, and UDP output handlers
- YAML configuration system

