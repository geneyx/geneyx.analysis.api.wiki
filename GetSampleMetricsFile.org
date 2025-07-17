*** GetSampleMetricsFile
Initiates a download of the sample metrics file (a ZIP folder)

*** Request URL:
https://analysis.geneyx.com/api/GetSampleMetricsFile

*** China Domain:
https://fa.shanyint.com/api/GetSampleMetricsFile

*** Action:
POST

*** Payload:
JSON Structure

*** Requirements 

|Category | Parameter          | 		Description     	|Required
|Auth     | ApiUserId          | 		The API user Id     |Yes
|         | ApiUserKey         | 		The API user key    |Yes
|Sample         | SampleSn| 		Sample ID, name given to the VCF file    |Yes

*** Example
#+BEGIN_Example
{
  "ApiUserId": "enter api user id",
  "ApiUserKey": "enter api user key",
  "SampleSn": "string"
}
#+END_Example
*** Response
Download of file