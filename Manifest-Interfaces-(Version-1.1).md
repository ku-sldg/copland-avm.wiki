# Manifest Interfaces

In this page we will describe the basic (and canonical) JSON structures that will be utilized to represent Manifests and Attestation Manager Libraries

The schemas laid out on this page represent the 1.1 release of the MAESTRO JSON Interface.

## JSON.Manifest
```
JSON.Manifest := {
  "ASPS": string[],                          # String array of ASP_IDs
  "ASP_COMPAT_MAP": JSON.Map string string,  # Mapping from attestation ASP_ID to appraisal ASP_ID
  "ASP_FS_MAP": JSON.Map string string,      # Mapping from ASP_ID to local file system path (of ASP executable) 
  "POLICY": [string,string][]                # Array of 2 element string arrays represent the Plc * ASP_ID disallow list that is Policy
}
```