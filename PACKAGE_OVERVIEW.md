# Network-Services Package - Technical Overview

## Summary

**Network-Services** is a comprehensive collection of network protocol implementations written in Python 2.7, designed to demonstrate fundamental networking concepts and socket programming. The package provides three working implementations of common network services: a DNS Proxy Server with caching capabilities, an HTTP GET protocol with client-server components, and a Ping Protocol with packet loss simulation. These tools serve as educational examples and functional implementations of core network communication patterns using Berkeley Sockets.

---

## Architecture Overview

### System Design
The Network-Services package follows a **client-server architecture** pattern, with each tool implementing both client and server components where applicable. All implementations leverage the Python `socket` module built on Berkeley Sockets API.

```
┌─────────────────────────────────────────────────────────────┐
│              Network-Services Package                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────┐│
│  │  DNS Proxy       │  │  HTTP GET        │  │   Ping     ││
│  │  Server          │  │  Protocol        │  │  Protocol  ││
│  ├──────────────────┤  ├──────────────────┤  ├────────────┤│
│  │ • UDP Socket     │  │ • TCP Socket     │  │ • UDP      ││
│  │ • Caching Layer  │  │ • Client Module  │  │   Socket   ││
│  │ • Proxy Logic    │  │ • Server Module  │  │ • Client   ││
│  │                  │  │ • HTML Parser    │  │ • Server   ││
│  └──────────────────┘  └──────────────────┘  └────────────┘│
│                                                               │
│              Berkeley Sockets (Python socket API)            │
└─────────────────────────────────────────────────────────────┘
```

### Transport Layer Protocols
- **TCP (Transmission Control Protocol)**: Used for HTTP GET server and DNS proxy for reliable, connection-oriented communication
- **UDP (User Datagram Protocol)**: Used for Ping protocol to realistically simulate packet loss and delay scenarios

---

## Tool Design Details

### 1. DNS Proxy Server (`dns-proxy-server/`)

**Purpose**: Acts as an intermediate caching layer between the host and the authoritative nameserver to improve DNS query performance.

**Key Components**:
- **Proxy Server Class**: Manages incoming DNS requests and forwards them to the nameserver
- **Cache Implementation**: 
  - Data Structure: Dictionary (hash map) + List (for ordering)
  - Cache Key: DNS query without query ID
  - Cache Value: DNS response without query ID
  - Eviction Policy: FIFO (First-In-First-Out) - oldest entries removed when cache is full
  
**Workflow**:
1. Receive DNS query from host
2. Check if query exists in cache (cache hit)
   - If found: Return cached response immediately
   - If not found: Forward request to nameserver
3. Store nameserver response in cache (if space available, otherwise evict oldest entry)
4. Return response to host

**Configuration**: Requires local DNS configuration to redirect requests to the proxy server

---

### 2. HTTP GET Protocol (`http-get-protocol/`)

**Purpose**: Custom implementation of HTTP GET request/response protocol for serving and downloading HTML files.

#### Server Component (`server.py`)
**Key Classes**:
- **HTTP_REQUEST**: Parses incoming HTTP requests to extract the requested file path
  - Tokenizes request string to extract file path between '/' and space
  
- **HTTP_RESPONSE**: Generates appropriate HTTP responses with headers and content
  - Validates file existence using `FileCheck()` function
  - Returns HTTP 200 with file content if file exists
  - Returns HTTP 404 if file not found
  - Returns HTTP 500 for internal errors
  - Automatically sets Content-Type, Content-Length, and Connection headers

**Server Workflow**:
1. Create TCP socket and bind to HOST:PORT (default: localhost:5000)
2. Listen for incoming connections
3. Accept connection and receive HTTP request
4. Parse request to extract file path
5. Check file existence and generate response
6. Send HTTP response with headers and content
7. Close connection and wait for next request

#### Client Component (`client.py`)
**Key Functions**:
- **extactfiles()**: Parses HTML content to extract all `<a>` tags containing `.html` file links
  - Searches for href attributes in anchor tags
  - Filters for .html file extensions
  
- **downloadfiles()**: Downloads extracted HTML files from the server
  - Limits downloads to 6 files maximum
  - Creates new TCP connection for each file
  - Removes HTTP headers from downloaded content
  - Saves files to local path
  
- **removeheader()**: Strips HTTP header information from response to get pure HTML content

**Client Usage**:
```bash
# With command line arguments
python client.py <HOST> <PORT> <FILEPATH>

# Without arguments (defaults to localhost:5050)
python client.py
```

**Client Workflow**:
1. Connect to server at specified HOST:PORT
2. Send HTTP GET request for specified file
3. Receive and parse HTML content
4. Extract all .html file links from the page
5. Download up to 6 linked HTML files
6. Save files locally

---

### 3. Ping Protocol (`ping-protocol/`)

**Purpose**: UDP-based ping implementation that simulates realistic network conditions including packet loss and delay for testing and demonstration.

#### Server Component (`server.py`)
**Configurable Parameters**:
- `AVERAGE_DELAY`: Simulated network delay (default: 0.00004 seconds)
- `LOST_RATE`: Implicitly controlled by randomly selecting packets to drop

**Packet Loss Simulation**:
1. Randomly determine number of packets to drop (1-10)
2. Randomly select which packet indices to drop
3. Log dropped packet information for analysis

**Message Format**:
- Protocol identifier: "UDP"
- Client address (16 chars, zero-padded)
- Port number (4 chars, zero-padded)
- Server timestamp
- Platform information
- Status message

**Server Workflow**:
1. Create UDP socket and bind to localhost:8000
2. Randomly select packet indices to drop (simulation setup)
3. Listen for incoming packets (max 10 packets)
4. For each received packet:
   - If packet index is in drop list: Ignore (simulate loss)
   - If packet index not in drop list: Add delay and respond
5. Close socket after 10 packets

#### Client Component (`client.py`)
**Key Features**:
- **Threading**: Uses separate thread to handle timeout scenarios
  - Main thread controls timing (1-second intervals)
  - Worker thread sends/receives data with timeout
  - Global flag indicates packet receipt status
  
- **RTT Calculation**: Tracks Round-Trip Time for each successful ping
  - Calculates MIN RTT, MAX RTT, and average
  - Maintains list of all RTT values
  
- **Packet Sequencing**: Adds sequence number to detect out-of-order packets

**Client Workflow**:
1. Send 10 ping packets at 1-second intervals
2. For each packet:
   - Create worker thread to send packet and wait for response
   - Main thread sleeps for 1 second (timeout period)
   - If response received: Calculate and record RTT
   - If no response: Mark as "REQUEST TIMED OUT"
3. After all packets sent, print statistics:
   - Total packets sent/received
   - Packet loss percentage
   - Min/Max/Average RTT

**Protocol Design Philosophy**:
- Uses UDP for realistic packet loss scenarios (no built-in reliability)
- Threading enables timeout detection without blocking
- Mimics behavior of standard Linux `ping` utility

---

## Technical Requirements

- **Language**: Python 2.7
- **Operating System**: Any OS with Berkeley Sockets distribution (Linux, macOS, Windows)
- **Dependencies**: Standard Python libraries only
  - `socket`: Network communication
  - `sys`: System operations and command-line arguments
  - `time`: Delays and timing
  - `datetime`: Timestamps
  - `thread`/`threading`: Concurrent execution
  - `random`: Simulation randomness

---

## Usage Guidelines

### Running the Tools

**DNS Proxy Server**:
```bash
cd dns-proxy-server
python server.py
# Configure local DNS to point to proxy
```

**HTTP GET Protocol**:
```bash
# Terminal 1 - Start server
cd http-get-protocol
python server.py

# Terminal 2 - Run client
python client.py <HOST> <PORT> <FILEPATH>
```

**Ping Protocol**:
```bash
# Terminal 1 - Start server first
cd ping-protocol
python server.py

# Terminal 2 - Run client
python client.py
```

---

## Package Structure

```
Network-Services/
├── README.md                          # Package readme
├── PACKAGE_OVERVIEW.md               # This document
├── dns-proxy-server/
│   ├── README.md                     # DNS proxy documentation
│   └── server.py                     # DNS proxy implementation
├── http-get-protocol/
│   ├── README.md                     # HTTP GET documentation
│   ├── client.py                     # HTTP client implementation
│   └── server/                       # Server files and HTML content
│       └── server.py                 # HTTP server implementation
└── ping-protocol/
    ├── README.md                     # Ping protocol documentation
    ├── protocoldesign.txt           # Detailed protocol design notes
    ├── client.py                     # Ping client implementation
    └── server.py                     # Ping server implementation
```

---

*Document Version: 1.0*  
*Created for: codekatte/Network-Services*
