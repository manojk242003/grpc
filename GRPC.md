### REST vs GRPC

## REST 
- HTTP/1.1
- high latency
- Data processing overhead (serilaization,deserialization)
- No live stream support
- Req - Response model
- we can have websocket without using GRPC as well


## GRPC (OPEN SOURCE)
- HTTP/2
- protobuf (it's a binary)
- GRPC supports different streaming
  - unary
  - server streaming (food delievery gives updates abt order)
  - client streaming (uploading photos to drive)
  - bi directional streaming (live chat in application)
- 
