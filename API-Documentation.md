# PDF.co Web API (Application Programming Interface)

## Benefits:
* Security: API runs on the secure Amazon AWS infrastructure. All data transfers are encrypted by SSL/TLS encryption;
* You may also use this API via Zapier plugin or as offline on-premise SDK on your own server 
* API uses so called credits from your account which are reduced for every call and for every page. For example, converting PDF with 2 pages requires 3 credits (1 for transformation, 2 for pages)

## How to use with input URL:

* Call any method with url param set to your input URL
* The method returns JSON with URL to the generated file. Use inline for methods like pdf/to/text if you want to get generated content as a response.

## How to use with files:

* Call any method and set file param to your file
* The method returns JSON with URL to the generated file. Use inline for methods like pdf/to/text if you want to get generated content as a response.

## How to use async mode with large files or urls:

* Request a temporary URL using /file/upload/get-presigned-url. 
* Upload your file using POST to this URL
* Call method to transform using the URL from previous steps. Set async param to true so the transformation will run in async mode and will return output URL and the jobId immediately.
* Check the status of the jobId and once it returns success status, you may use the output URL to download the result.

## Need help? 

Explore Source Code Samples on Github or click here to contact our dedicated API support team. Or send email to pdfco@bytescout.zendesk.com and we will be in touch.

### Your API key is: 
[GET YOUR FREE API KEY](https://app.pdf.co/signup)

# PDF.co API v.1.0

## Generate Barcodes
#### https://api.pdf.co/v1/barcode/generate

Generates high quality printable and scannable barcodes as images or PDF. All popular types are supported from Code 39, Code 128 to QR Code, Datamatrix and PDF417. `GET` or `POST` request.  

#### Input Parameters

|Param name|	Description|
|-- |--
|`encrypt`|optional.	Enable encryption for output file. Must be one of: `true`, `false`.|
|`name`| optional.	Filename for the generated image. Must be a String|
|`async`| optional.	Runs processing asynchronously. Returns Use JobId that you may use with `/job/check` to check state of the processing (possible states: `working`, `failed`, `aborted` and `success`). Must be one of:  `true`, `false`.|
|`value`| optional. Value to be encoded into barcode. Must be a String|
|`type`| optional. Sets barcode type. Valid values are: `Code128`, `Code39`, `Postnet`, `UPCA`, `EAN8`, `ISBN`, `Codabar`, `I2of5`, `Code93`, `EAN13`, `JAN13`, `Bookland`, `UPCE`, `PDF417`, `PDF417Truncated`, `DataMatrix`, `QRCode`, `Aztec`, `Planet`, `EAN128`, `GS1_128`, `USPSSackLabel`, `USPSTrayLabel`, `DeutschePostIdentcode`, `DeutschePostLeitcode`, `Numly`, `PZN`, `OpticalProduct`, `SwissPostParcel`, `RoyalMail`, `DutchKix`, `SingaporePostalCode`, `EAN2`, `EAN5`, `EAN14`, `MacroPDF417`, `MicroPDF417`, `GS1_DataMatrix`, `Telepen`, `IntelligentMail`, `GS1_DataBar_Omnidirectional`, `GS1_DataBar_Truncated`, `GS1_DataBar_Stacked`, `GS1_DataBar_Stacked_Omnidirectional`, `GS1_DataBar_Limited`, `GS1_DataBar_Expanded`, `GS1_DataBar_Expanded_Stacked`, `MaxiCode`, `Plessey`, `MSI`, `ITF14`, `GTIN12`, `GTIN8`, `GTIN13`, `GTIN14`. Must be a String.|

#### Status Errors
| Code	| Description|
|-- |--
|`200`| all is OK|
|`400`| bad input parameters|
|`401`|	unauthorized|
|`403`|	not enough credits|
|`405`|	Timeout error. To process large documents or files please use asynchronous mode ( set `async` parameter to true) and then check the status using `/job/check` endpoint. If file contains many pages then specify a page range using pages parameter. The number of pages of the document can be obtained using the endpoint `/pdf/info`|


### Read Barcode From URL or file
### https://api.pdf.co/v1/barcode/read/from/url

Read barcodes from images, tiff, pdf documents, scanned documents. All popular types of barcodes are supported from Code 39, Code 128 to QR Code, Datamatrix and PDF417. Supports noisy and damaged barcodes, scans, documents. `GET` or `POST` request.  

#### Input Parameters

|Param name|	Description|
|-- |--
|`encrypt`|optional.	Enable encryption for output file. Must be one of: `true`, `false`.|
|`async`| optional.	Runs processing asynchronously. Returns Use JobId that you may use with `/job/check` to check state of the processing (possible states: `working`, `failed`, `aborted` and `success`). Must be one of:  `true`, `false`.|
|`types`| optional. Comma-separated list of barcode types to decode. Valid types: `AustralianPostCode`, `Aztec`, `CircularI2of5`, `Codabar`, `CodablockF`, `Code128`, `Code16K`, `Code39`, `Code39Extended`, `Code39Mod43`, `Code39Mod43Extended`, `Code93`, `DataMatrix`, `EAN13`, `EAN2`, `EAN5`, `EAN8`, `GS1`, `GS1DataBarExpanded`, `GS1DataBarExpandedStacked`, `GS1DataBarLimited`, `GS1DataBarOmnidirectional`, `GS1DataBarStacked`, `GTIN12`, `GTIN13`, `GTIN14`, `GTIN8`, `IntelligentMail`, `Interleaved2of5`, `ITF14`, `MaxiCode`, `MICR`, `MicroPDF`, `MSI`, `PatchCode`, `PDF417`, `Pharmacode`, `PostNet`, `PZN`, `QRCode`, `RoyalMail`, `RoyalMailKIX`, `Trioptic`, `UPCA`, `UPCE`, `UPU`. Must be a String.|
|`file`|optional. Source barcodes file.|
|`url`|optional. URL of the image or pdf file to decode barcodes from. Must be a String.|
|`pages`|optional. Comma-separated list of page indices (or ranges) to process. IMPORTANT: the very first page starts at `0` (zero). To set a range use the dash `-`, for example: `0,2-5,7-`. To set a range from index to the last page use range like this: `2-` (from page #3 as the index starts at zero and till the of the document). For ALL pages just leave this param empty. Example: `0,2-5,7-` means first page, then 3rd page to 6th page, and then the range from 8th (index = `7`) page till the end of the document. Must be a String.|

#### Status Errors
| Code	| Description|
|-- |--
|`400`| bad input parameters|
|`401`|	unauthorized|
|`403`|	not enough credits|
|`405`|	Timeout error. To process large documents or files please use asynchronous mode ( set `async` parameter to true) and then check the status using `/job/check` endpoint. If file contains many pages then specify a page range using pages parameter. The number of pages of the document can be obtained using the endpoint `/pdf/info`|

## Create PDF and Convert to PDF 

### https://api.pdf.co/v1/xls/convert/to/pdf

Convert XLS, XLSX, CSV spreadsheets into PDF. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/from/csv

Convert CSV, XLS, XLSX to PDF conversion. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/from/doc
Convert DOC, DOCX, RTF, TXT, XPS files into PDF. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/from/html
Convert HTML code snippet into full featured PDF. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/from/image
Create PDF file from one or more JPG, PNG, TIF images. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/from/url
Create a rich PDF copy of a website by passing URL link to the source. `GET` request.

## Document templates 

### https://api.pdf.co/v1/templates
Document templates list for current user. `GET` request.

### https://api.pdf.co/v1/templates/:id
Document template information. `GET` request.

### https://api.pdf.co/v1/templates/:id/use
Creates new document based on the selected template. `GET` request.

## Create and send document from document template

### https://api.pdf.co/v1/documents
Get all current user's documents data. `GET` request.

### https://api.pdf.co/v1/documents/:id
Get document data. `GET` request.

## Upload Files and Documents 

### https://api.pdf.co/v1/file/upload/get-presigned-url

FOR LARGE FILES UPLOADING: Get preassigned URL, upload your file using POST to this url, use this URL with API methods. Temporary files are automatically permanently removed after 1 hour. `GET` request.

### https://api.pdf.co/v1/file/upload/url
Downloads file from a source url and uploads it as a temporary file. Temporary files are automatically permanently removed after 1 hour. `GET` or `POST` request.  

### https://api.pdf.co/v1/file/upload/url
Uploads file as a temporary file. Temporary files are automatically permanently removed after 1 hour. `GET` or `POST` request.  

### https://api.pdf.co/v1/file/upload/base64
Creates temporary file using base64 source data. You may use this temporary file URL with other API methods. Temporary files are automatically permanently removed after 1 hour. `GET` or `POST` request.  

### https://api.pdf.co/v1/file/hash
Calculate and return MD5 hash of file by url. Commonly used to control if source document has been changed or not because every little change will cause hash string to differ as well. `GET` or `POST` request.  

## Asynchronous Jobs Status Check 

### https://api.pdf.co/v1/job/check
Checks and returns status of a job that is running in background. Returns `working`, `failed`, `aborted`, `success`. `GET` or `POST` request.  

## Invoice Parsing and Document Parsing 

### https://api.pdf.co/v1/pdf/documentparser
Parses and gets data from document using previously prepared template. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/invoiceparser
Automatically parses PDF, PNG, JPG invoices, detects a company name and returns date, invoice id, total amount. `GET` or `POST` request.  

## PDF Tools 

### https://api.pdf.co/v1/pdf/merge
Merges two PDF documents. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/optimize
Optimizes existing PDF file to reduce its file size. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/split
Split PDF document. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/info
Gets PDF document information. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/find
Finds text in pdf and returns coordinates. `GET` or `POST` request.  

## Data Extraction From Documents and Scans 

### https://api.pdf.co/v1/pdf/convert/to/csv
Extracts data from PDF, PNG, JPG to CSV. Automatically preserves the original layout of tables, rows, columns. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/html
PDF, PDF, PNG, JPG to HTML conversion. Automatically preserves the original visual layout, vectors, images, formatting. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/json
Extracts data from PDF to JSON. Automatically preserves the original layout of tables, rows, columns. Includes information about coordinates, fonts, font size and styles. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/text
PDF, PNG, JPG to TEXT conversion. Automatically preserves the original text layout. Restores damaged and scanned text. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/xls
PDF, PNG, JPG to XLS conversion. Automatically preserves the original layout of tables, rows, columns, font styles, font size, colors. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/xlsx
PDF, PNG, JPG to XLSX conversion. Automatically preserves the original layout of tables, rows, columns, font styles, font size, colors. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/xml
PDF, PNG, JPG to XML conversion. Automatically preserves the original layout of tables, rows, columns. Includes information about coordinates, fonts, font size and styles. `GET` or `POST` request.  

## Edit and Modify PDF Documents 

### https://api.pdf.co/v1/pdf/makesearchable
Turns scanned pdf file into text searchable pdf file. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/sign
E-sign PDF document with visual signature, text, also adds e-signature certificate. `GET` request.

### https://api.pdf.co/v1/pdf/sign
E-sign PDF document with visual signature, text, also adds e-signature certificate. `POST` request.

### https://api.pdf.co/v1/pdf/edit/add
Adds text and images to existing pdf file

## PDF Rendering and Preview Generation 

### https://api.pdf.co/v1/pdf/convert/to/jpg
PDF to JPEG conversion. High quality rendering. Also works great for thumbnails generation and previews. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/png
PDF to PNG conversion. High quality rendering. Also works great for thumbnails generation and previews. `GET` or `POST` request.  

### https://api.pdf.co/v1/pdf/convert/to/tiff
PDF to high quality TIFF images conversion. High quality rendering. Also works great for thumbnails generation and previews. `GET` or `POST` request.  

## Generate an image preview of a website 

### https://api.pdf.co/v1/url/convert/to/jpg
Create high-quality JPEG screenshot of web page using its URL. `GET` or `POST` request.  

### https://api.pdf.co/v1/url/convert/to/png
Create high-quality PNG screenshot of web page using its URL. `GET` or `POST` request.  

## Actions with Spreadsheets 

### https://api.pdf.co/v1/xls/convert/to/csv
Convert XLS into CSV comma separated values file. `GET` or `POST` request.  

### https://api.pdf.co/v1/xls/convert/to/html
Convert XLS into HTML. `GET` or `POST` request.  

### https://api.pdf.co/v1/xls/convert/to/json
Convert XLS into JSON data file. `GET` or `POST` request.  