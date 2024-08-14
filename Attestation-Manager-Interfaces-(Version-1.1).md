# Attestation Manager Interfaces

On this page, the interfaces between what is defined as the Attestation Manager Core, and its external dependencies will be defined.

The schemas laid out on this page represent the 1.1 release of the MAESTRO JSON Interface.

You may frequently find yourself needing to refer to [the Copland JSON](./Copland-JSON-Interfaces-(Version-1.1)) to fully understand some of the references made here.

## Top Level AM Interface

At the highest level, the Attestation Manager accepts a few types of requests: Running an ASP, Negotiating a protocol to run, and Appraising results.
These different types of requests that can be serviced are outlined below in the
Protocol Run, Negotiate, and Appraise sections.

### Attestation Session
```
JSON.AttestationSession := {
  "Session_Plc": string,  # Plc
  "Plc_Mapping": JSON.Map string string, # Plc => UUID
  "PubKey_Mapping": JSON.Map string string # Plc => PublicKey
} 
```

### Protocol Run

#### JSON.ProtocolRunRequest
```
JSON.ProtocolRunRequest := {
  "TYPE": "REQUEST",
  "ACTION": "RUN", 
  "ATTESTATION_SESSION": JSON.AttestationSession,
  "REQ_PLC": string,
  "TERM": JSON.Term,
  "RAWEV": JSON.RawEv
} 
```
#### JSON.ProtocolRunResponse
Response:
```
JSON.ProtocolRunResponse := {
  "TYPE": "RESPONSE",
  "ACTION": "RUN",
  "SUCCESS": bool,
  "PAYLOAD": JSON.RawEv
}
```

### Protocol Negotiate

It is worth nothing that while this endpoint exists in the Attestation Managers API, it is not supported as of 1.0 and responses will not be generated.

#### JSON.ProtocolNegotiateRequest
```
JSON.ProtocolNegotiateRequest := {
  "TYPE": "REQUEST",
  "ACTION": "NEGOTIATE", 
  "TERM": JSON.Term,
} 
```
#### JSON.ProtocolNegotiateResponse
Response:
```
JSON.ProtocolNegotiateResponse := {
  "TYPE": "RESPONSE",
  "ACTION": "NEGOTIATE", 
  "SUCCESS": bool,
  "PAYLOAD": JSON.Term
}
```
### Protocol Appraise

#### JSON.ProtocolAppraiseRequest
```
JSON.ProtocolAppraiseRequest := {
  "TYPE": "REQUEST",
  "ACTION": "APPRAISE", 
  "ATTESTATION_SESSION": JSON.AttestationSession,
  "TERM": JSON.Term,
  "REQ_PLC": string,
  "EVIDENCE": JSON.Evidence,
  "RAWEV": JSON.RawEv
} 
```
#### JSON.ProtocolAppraiseResponse
Response:
```
JSON.ProtocolAppraiseResponse := {
  "TYPE": "RESPONSE",
  "ACTION": "APPRAISE", 
  "SUCCESS": bool,
  "PAYLOAD": JSON.AppResultC
}
```


---------------------------

## ASP Information and Invocation Interface

In order to make the Attestation Manager more modular, we provide the ability to call external ASPs via a JSON interface. 
The basic schema that this interface will take is shown below

### ASP Invocation
#### JSON.ASPRunRequest
```
{
  "TYPE": "REQUEST",
  "ACTION": "ASP_RUN",
  "ASP_ID": string,
  "ASP_ARGS": JSON.Map string string,
  "ASP_PLC": string,
  "ASP_TARG_ID": string,
  "RAWEV": JSON.RawEv
}
```
#### JSON.ASPRunResponse
```
{
  "TYPE": "RESPONSE",
  "ACTION": "ASP_RUN",
  "SUCCESS": bool,
  "PAYLOAD": JSON.RawEv
}
```
----------------

<!-- ## Private Key Acquisition and Utilization Process Interface

It is important that a securely generated and protected private key can be acquired and utilized by an AM. This is a fundamental assumption of a great deal of the Copland literature is that a strong identity can be established and verified via private keys and cryptographical methods.

To help with the modularity of the AM, the acquisition and utilization of such a private key should be abstracted away behind an interface, so that the AM Core is dependency free, so long as a PKAUP (Private Key Acquisition and Utilization Process) exists. 
In this document, we will outline the interface that such a PKAUP must satisfy in order for the AM Core to run correctly.

### AM Core <-> PKAUP Interface
#### PK Acquisition 
Request: 
```
{
  type: "REQUEST",
  component: "PRIVATE_KEY",
  action: "ACQUIRE"
}
```
Response: 
```
{ 
  type: "RESPONSE", 
  component: "PRIVATE_KEY", 
  success: bool, 
  payload: *if success then* ASP_UUID *else* string
}
```

### PK Utilization

Utilization of a PK is only allowed after successful acquisition has occurred. Critically, a method for checking this must be developed and is being tracked by [this issue](https://github.com/ku-sldg/attestation-testbed/issues/43)

As can be seen by the Response for Acquisition. A successful acquisition will return an ASP_UUID. The ASP pointed to by this ASP UUID will follow the [standard ASP JSON interface](./ASP-JSON-Interface)

------------ -->