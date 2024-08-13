# Copland JSON Interfaces

In this page we will describe the basic (and canonical) JSON structures that will be utilized to represent Copland entities.

The schemas laid out on this page represent the 1.0 release of the MAESTRO JSON Interface.

## JSON.Map String String

The conversion of a Map String String to and from JSON is relatively straightforward.

Let $m$ represent a Map and $j$ represent JSON. $m \sim j$ represents that the map $m$ is an accurate representation of the JSON $j$ and vice versa.

Given a map $\forall m : Map\ String\ String, j : JSON,\ m \sim j \iff (\forall k : String, v : String, m[k] = v \iff j[k] = v)$
Utilizing this specification, one can easily convert Map String String to and from JSON.

## JSON.FWD
```
JSON.FWD := {
  "FWD_CONSTRUCTOR": "COMP"
} | { 
  "FWD_CONSTRUCTOR": "ENCR"
} | { 
  "FWD_CONSTRUCTOR": "EXTD",
  "FWD_BODY": string # Meant to represent a natural number n
} | {
  "FWD_CONSTRUCTOR": "KILL"
} | { 
  "FWD_CONSTRUCTOR": "KEEP"
}
```

## JSON.ASP_PARAMS
```
JSON.ASP_PARAMS := {
  "ASP_ID": string,
  "ASP_ARGS": JSON.Map String String,
  "ASP_PLC": string,
  "ASP_TARG_ID": string,
}
```

## JSON.ASP
```
JSON.ASP := {
  "ASP_CONSTRUCTOR": "NULL",
} | { 
  "ASP_CONSTRUCTOR": "CPY",
} | {
  "ASP_CONSTRUCTOR": "ASPC",
  "ASP_BODY":  [
    string,          # "ASP_SP"
    JSON.FWD,        # "ASP_FWD"
    JSON.ASP_PARAMS  # "ASP_PARAMS"
} | { 
  "ASP_CONSTRUCTOR": "SIG",
} | { 
  "ASP_CONSTRUCTOR": "HSH",
} | { 
  "ASP_CONSTRUCTOR": "ENC",
  "ASP_BODY": string  #  "ENC_PLC"
}
``` 

## JSON.Split
```
JSON.Split := {
  "split1": "ALL" | "NONE"
  "split2": "ALL" | "NONE"
}
```

## JSON.Term
```
JSON.Term := {
  "TERM_CONSTRUCTOR": "asp"
  "TERM_BODY": JSON.ASP
} | {
  "TERM_CONSTRUCTOR": "att"
  "TERM_BODY": [ 
    string,     # Representing the remote Plc
    JSON.Term   # Representing the remote Term being dispatched
  ]
} | {
  "TERM_CONSTRUCTOR": "lseq"
  "TERM_BODY": [ 
    JSON.Term,  # Representing the first term to be executed
    JSON.Term   # Representing the second term to be executed
  ]
} | {
  "TERM_CONSTRUCTOR": "bseq"
  "TERM_BODY": [
    JSON.Split, # Representing how evidence is passed to the first and second terms
    JSON.Term,  # Representing the first term
    JSON.Term   # Representing the second term
  ]
} | {
  "TERM_CONSTRUCTOR": "bpar"
  "TERM_BODY": [
    JSON.Split, # Representing how evidence is passed to the first and second terms
    JSON.Term,  # Representing the first term
    JSON.Term   # Representing the second term
  ]
}
```

## JSON.RawEv
```
JSON.RawEv := {
  "RawEv": string[] # This array represents a list of BS string values
}
```

## JSON.Evidence
```
JSON.Evidence := {
  "EVIDENCE_CONSTRUCTOR": "mt",
} | { 
  "EVIDENCE_CONSTRUCTOR": "nn",
  "EVIDENCE_BODY":  string  # String representation of nat "N_ID"
} | { 
  "EVIDENCE_CONSTRUCTOR": "uu",
  "EVIDENCE_BODY":  [
    string,           # "PLC"
    JSON.FWD,         # "FWD"
    JSON.ASP_PARAMS,  # "ASP_PARAMS"
    JSON.Evidence.    # "EVIDENCE"
  ]
} | { 
  "EVIDENCE_CONSTRUCTOR": "ss",
  "EVIDENCE_BODY":  [
    JSON.Evidence, # "EVIDENCE1"
    JSON.Evidence  # "EVIDENCE2"
  ]
}
```

## JSON.AppResultC
```
JSON.AppResultC := {
  "AppResultC_CONSTRUCTOR": "mtc_app"
} | { 
  "AppResultC_CONSTRUCTOR": "nnc_app",
  "AppResultC_BODY": [
     string,     # String representation of natural number (N_ID)
     string       # String representation of a BS
   ]
} | { 
  "AppResultC_CONSTRUCTOR": "ggc_app",
  "AppResultC_BODY": [
    string,  # Plc
    JSON.ASP_PARAMS,
    JSON.RawEv,
    JSON.AppResultC
   ]
} | { 
  "AppResultC_CONSTRUCTOR": "hhc_app",
  "AppResultC_BODY": [
    string,  # Plc
    JSON.ASP_PARAMS,
    JSON.RawEv,
    JSON.AppResultC
   ]
} | { 
  "AppResultC_CONSTRUCTOR": "eec_app",
  "AppResultC_BODY": [
    string, # Plc
    JSON.ASP_PARAMS,
    JSON.RawEv,
    JSON.AppResultC
   ]
} | {
  "AppResultC_CONSTRUCTOR": "ssc_app",
  "AppResultC_BODY": [
    JSON.AppResultC,
    JSON.AppResultC
   ]
}
```