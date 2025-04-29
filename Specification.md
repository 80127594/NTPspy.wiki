# NTPspy Protocol Specification (Version 3)

## 1. Introduction

This document defines the message format and processing rules for the NTPspy protocol. NTPspy is a covert protocol that operates by embedding its messages within standard Network Time Protocol (NTP) datagrams. This specification details the format of NTPspy messages, their encapsulation within NTP, and the rules governing message processing.

## 2. Message Format

### 2.1. Encapsulation

NTPspy messages are encapsulated within standard NTP datagrams. This encapsulation provides several benefits:
- Avoids blocking by firewalls that permit NTP traffic  
- Appears as standard NTP traffic to automated network inspection tools  
- Bypasses some content-filtering methods  

### 2.2. Message Structure

An NTPspy message consists of eight fields which are maps to fields of equal or greater width in a standard NTP datagram:

| NTPspy Field      | NTP Field            | Size (bits)|Description                                 |
|-------------------|----------------------|------------|--------------------------------------------|
| status            | leap                 | 2          | Message type                               |
| function          | poll                 | 8          | Operation type                             |
| version           | precision            | 8          | NTPspy protocol version                    |
| magic             | rootdelay            | 32         | Magic number                               |
| session_id        | refid                | 32         | Session identifier                         |
| sequence_number   | reftime (lower dword)| 32         | Data chunk offset                          |
| payload           | xmt (lower dword)    | 32         | Message payload data                       |
| length            | rootdispersion       | 16         | Length of payload in bytes                 |

### 2.3. Field Specifications

#### 2.3.1. Status Field
All functions: Indicates the type of message or result of previous operations:  
- NORMAL (0): Default state, normal operation  
- SUCCESS (1): Previous operation succeeded  
- FATAL_ERROR (2): Unrecoverable error, session should be terminated  
- ERROR (3): Previous message failed, but may retry  

#### 2.3.2. Function Field
Specifies the operation to be performed:  
- PROBE (0): Check server version  
- XFER_DATA (1): Transfer primary data  
- CHECK_DATA (2): Verify data integrity  
- XFER_TEXT (3): Transfer text data (typically filename)  
- CHECK_TEXT (4): Verify text integrity  
- RENAME (5): Finalize and name the transferred file  
- NEW_SESSION (6): Request a new session ID  
- ABORT (9): Terminate current session  

#### 2.3.3. Version Field
All functions: The NTPspy protocol version, valid range 1-15. Current version is 3.

#### 2.3.4. Magic Field
All functions: Specified at runtime. A 32-bit value used to distinguish NTPspy messages from regular NTP traffic. This field maps to the NTP 'root delay' field. The higher the value, the less likely to collide with legitimate NTP traffic, but also the more abnormal. 

#### 2.3.5. Session ID Field
PROBE: (unused)  
NEW_SESSION: client: (unused), server: new session ID (1-0xFFFFFFFF)  
XFER_DATA, XFER_TEXT, CHECK_DATA, CHECK_TEXT, RENAME, ABORT: Identifier for session on which the named function will be/was performed.

#### 2.3.6. Sequence Number Field
PROBE, CHECK_DATA, CHECK_TEXT, ABORT, RENAME: (unused)  
XFER_DATA, XFER_TEXT: A 32-bit value indicating the sequence position of this message within a session. Valid range is 0-0xFFFFFFFF. Used to calculate offset to write payload.

#### 2.3.7. Payload Field
PROBE, NEW_SESSION, RENAME, ABORT: (unused)  
XFER_DATA: Chunk of incoming file data  
XFER_TEXT: Chunk of metadata about incoming file (typically original filename)  
CHECK_DATA, CHECK_TEXT: CRC32 of contents of data or text buffer

#### 2.3.8. Length Field
PROBE, RENAME, ABORT, CHECK_DATA, CHECK_TEXT: (unused)  
NEW_SESSION: Total required storage for incoming file (file size + filename length (if present))  
XFER_DATA, XFER_TEXT: Length in bytes of valid data in payload field. Typically max-chunksize (4) except for final chunk of a particular stream.

## 3. Protocol Operations

### 3.1. Session Initialization
A client initiates a new transfer session by first sending a PROBE message to confirm the presence of NTPspy on the remote host. If the server responds with the matching magic number and protocol version, the client requests a session ID by  sending a NEW_SESSION message. The server allocates a session ID and returns it to the client.

### 3.2. Filename Transfer (Optional)
If the transferred file has a name, i.e. it is not being read from standard input, the client will split the filename into substrings up to length 4 and transfer them with a series of XFER_TEXT messages in sequence.

### 3.3 Data Transfer
The client will then transfer the target file in 4-byte chunks with XFER_DATA messages in sequence, with the sequence number and length fields set accordingly.

### 3.3. Integrity Verification
After transferring data, the client should send CHECK_DATA and, if applicable, CHECK_TEXT messages to verify data integrity. 

### 3.4. Session Finalization
When a transfer is complete, the client sends a RENAME message to finalize the session and assign a name to the transferred file.

### 3.5. Session Termination
A client can abort an active session by sending an ABORT message with the session id field set to the corresponding session.

## 4. Server Processing Rules

### 4.1 All NTP Datagrams

If pkt.rootdelay matches self.magic, decapsulate NTPspy message and send to NTPspy message handler. Process timestamps as NTP v3 datagram, set mode to server. Embed the result, if present, of the NTPspy message processing into the response according to the mapping in 2.2

### 4.2 All NTPspy messages

Start by copying all input fields to the response. Set response.version to self.version. If the server is unable to process the message further, e.g. due to a lack of storage or protocol version mismatch, set response.status to FATAL_ERROR and return message to NTP handler. Process remaining messages according to value of function field.

### 4.3 Probe message

Set response version to server version and return to NTP handler.

### 4.4 New session message

Set status to FATAL_ERROR and return to NTP handler if:
- the server lacks storage capacity for the amount of data in message payload
- there are no session IDs available

Set response.session to a valid session ID not currently in use and return to NTP handler.

### 4.5 Transfer Data or Transfer Text

Set status to FATAL_ERROR and return to NTP handler if:
- the session ID is not valid
- the server is out of storage capacity

Set status to ERROR and return to NTP handler if:
- the storage provider fails to save the payload in a non-fatal way

Save the payload to the data or text buffer, depending on the function, associated with the session_id in such a way that preserves the sequence_number. Echo the provided message back.

### 4.6 Check Data or Check Text

Set status to FATAL_ERROR and return to NTP handler if:
- the session ID is not valid

Reassemble if needed the data or text buffer (depending on the function) associated with the session_id and calculate its CRC32. Copy this value to the response payload and return to the NTP handler.

### 4.7 Rename Message

Set status to FATAL_ERROR and return to NTP handler if:
- the session ID is not valid

Generate the permanent handle of the transferred data:
- the contents of the text buffer associated with that session, if present
- a procedurally generated name based on timestamp + session ID

Reassemble the contents of the data buffer associated with that ID and store using the permanent handle. Set status to OK and return.

### 4.8 Abort Message

Set status to FATAL_ERROR and return to NTP handler if:
- the session ID is not valid

Delete the data and text buffers associated with the session_id. Release the session ID for reuse.