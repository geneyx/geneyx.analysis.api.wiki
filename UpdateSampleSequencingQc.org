*** UpdateSampleSequencingQc
This script is used to update the sample sequencing qc data. 

*** URL:
https://analysis.geneyx.com/api/UpdateSampleSequencingQc

*** China Domain:
https://fa.shanyint.com/api/UpdateSampleSequencingQc

*** Action:
POST

*** Payload:
JSON Structure

*** Table

|Category  | Parameter      |      		Description     	|	Required
|Auth      | ApiUserId      |      		The API user Id     |	Yes
|          | ApiUserKey     |      		The API user key    |	Yes
|Sample		|sampleSn		|			The vcf serial ID	|	Yes

*** Example
#+BEGIN_Example
{
    "ApiUserKey": "enter api key",
    "ApiUserId": "enter api ID",
    "sampleSn": "Sample3b"
    "PassedReadsNum": 13,
    "FailedReadsNum": 123,
    "MappedReadsNum": 2243,
    "PairedReadsNum": 44,
    "MeanCoverage": 23.11,
    "Percent5x": 13.44,
    "Percent20x": 5.14,
    "Percent50x": 3.5
}

#+END_Example
*** Response 
#+BEGIN_Example
{
    "Code": "success",
}
#+END_Example