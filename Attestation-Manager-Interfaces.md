# Attestation Manager Interfaces

On this page, the interfaces between what is defined as the Attestation Manager Core, and its external dependencies will be defined.

## Top Level AM Interface

At the highest level, the Attestation Manager accepts a few types of requests: Running an ASP, Negotiating a protocol to run, and (TODO ...)

Request:
```
{
  type: "REQUEST",
  component: "PROTOCOL",
  action: "RUN" | "NEGOTIATE" | "APPRAISE",
  payload?: CopPhrase | CopPhrase | (Term, Plc, Evidence, RawEv),
}
```
Response:
```
{
  type: "RESPONSE",
  component: "PROTOCOL",
  success: bool,
  payload: Evidence | CopPhrase | AppraisalResult
}
```

---------------------------

## ASP Information and Invocation Interface

In order to make the Attestation Manager more modular, we provide the ability to call external ASPs via a JSON interface. 
The basic schema that this interface will take is shown below

### AM Core <-> ASP Interface
#### ASP Invocation
Request:
```
{
  type: "REQUEST",
  component: "ASP",
  action: "RUN" | "INFO",
  payload: ASP_ID,
  args?: JSON.ASP_ARGS
}
```
Response:
```
{
  type: "RESPONSE",
  component: "ASP",
  success: bool,
  payload: Evidence | ASP_INFO
}
```
----------------

## Private Key Acquisition and Utilization Process Interface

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

------------