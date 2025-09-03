## Add Clinical Record API

This endpoint allows you to add a clinical record associated with a specific subject already present in the system. It requires a POST request to the `/AddClinicalRecord` endpoint.

### Request Method

- **POST**
    

### Request URL

- `{{baseURL}}/AddClinicalRecord`
    

### Request Body

The request body should be in JSON format and include the following parameters:

- **SubjectId** (string): The unique identifier for the subject to whom the clinical record pertains.
    
- **RecordDate** (string): The date and time when the record is created, formatted in ISO 8601.
    
- **Description** (string): A brief description of the clinical record.
    
- **PhenotypeCodes** (array of strings): An array containing phenotype codes relevant to the clinical record.
    

#### Example Request Body

``` json
{
  "SubjectId": "5.9testPavel",
  "RecordDate": "2025-08-07T18:36:47.961Z",
  "Description": "string",
  "PhenotypeCodes": ["string new"]
}

 ```

### Response Format

Upon a successful request, the API will return a response with a status code of 200 and a JSON object containing the following fields:

- **Code** (string): A code indicating the status of the request (empty string if no error).
    
- **Data** (object): An object containing the details of the clinical record:
    
    - **ID** (string): The unique identifier for the newly created clinical record.
        
    - **Description** (string): The description provided in the request.
        
    - **PatientId** (string): The identifier of the patient associated with the record.
        
    - **RecordDate** (string): The date of the record as submitted.
        
    - **PhenotypeCodes** (array of strings): The phenotype codes submitted with the record.
        
- **Info** (null or string): Additional information about the request (if applicable).
    
- **MoreInfo** (null or string): Further details if available.
    
- **NeedEval** (boolean): A flag indicating whether further evaluation is needed.

*** URL:
https://analysis.geneyx.com/AddClinicalRecord
*** China Domain:
https://fa.shanyint.com/AddClinicalRecord
*** Action:
POST
*** Payload:
JSON Structure
*** Requirements:
|Category|Parameter|Description|Required|
|-
|Auth|ApiUserId|The API user Id|Yes|
|Auth|ApiUserKey|The API user key|Yes|
|Auth|CustomerAccountKey|Customer account key|No|
|Body|SubjectId|||
|Body|RecordDate|||
|Body|Description|||
|Body|PhenotypeCodes|||

*** Request – Base
#+BEGIN_EXAMPLE
{
  "SubjectId": "string",
  "RecordDate": "2025-08-07T18:36:47.961Z",
  "Description": "string",
  "PhenotypeCodes": [
    "string new"
  ]
}
#+END_EXAMPLE

*** Request – 200-Success (Add Clinical Record)
#+BEGIN_EXAMPLE
{
  "SubjectId": "12345",
  "RecordDate": "2025-08-06",
  "Description": "Patient presented with mild shortness of breath during exercise. Echocardiogram scheduled.",
  "PhenotypeCodes": [
    "HP:0001635",
    "HP:0002099"
  ]
}
#+END_EXAMPLE

*** Response – 200-Success (Add Clinical Record)
#+BEGIN_EXAMPLE
{
  "Code": "success",
  "Data": {
    "ID": "fc9c047c-4d3f-4107-875d-e8d370d8ae54",
    "Description": "Patient presented with mild shortness of breath during exercise. Echocardiogram scheduled.",
    "PatientId": "c3993197-b193-4276-8e41-8c6725aa5dc1",
    "RecordDate": "2025-08-06T00:00:00",
    "PhenotypeCodes": [
      {
        "id": "HP:0001635",
        "name": "Congestive heart failure"
      },
      {
        "id": "HP:0002099",
        "name": "Asthma"
      }
    ]
  },
  "NeedEval": false
}
#+END_EXAMPLE

***  AnnotateSample
### **Endpoint Description**

This endpoint triggers annotation for a sample based on the provided `SampleSn` (sample serial number). It will annotate the sample using the most up-to-date version of the Geneyx platform.

---

### **Request Parameters**

The request body should be formatted as a JSON object with the following parameter:

- **SampleSn** (string, required): The unique serial number of the sample to be annotated.
    

**Example Request:**

```
{
  "SampleSn": "GT_test_001.vcf.gz"
}

 ```

---

### **Expected Response**

Upon successful execution, the server will return a JSON object with the following fields:

- **Code** (string): A status string, typically `"success"` when annotation is initiated successfully.
    
- **Data** (boolean): `true` if the annotation task was successfully queued or initiated.
    
- **Info** (nullable): May include additional information; `null` in standard responses.
    
- **MoreInfo** (nullable): Additional optional context; typically `null`.
    
- **NeedEval** (boolean): Indicates whether further evaluation is needed. Usually `false`.
    

**Example Response:**

```
{
  "Code": "success",
  "Data": true,
  "Info": null,
  "MoreInfo": null,
  "NeedEval": false
}

 ```

---

### **Notes**

- Ensure the `SampleSn` is valid and corresponds to an uploaded sample.
    
- A response with `Data: true` confirms that annotation has been successfully initiated, not that it has completed.
    
- The fields `Info` and `MoreInfo` may contain diagnostic messages or warnings in error cases.