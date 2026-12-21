# RawContractsApi

All URIs are relative to *http://api-gateway.default.svc.cluster.local*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createRawContract**](RawContractsApi.md#createrawcontract) | **POST** /api/v1/raw_contracts |  |
| [**getRawContractBuyoutInputRevision**](RawContractsApi.md#getrawcontractbuyoutinputrevision) | **GET** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs/revisions/{revisionId} |  |
| [**getRawContractBuyoutInputs**](RawContractsApi.md#getrawcontractbuyoutinputs) | **GET** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs |  |
| [**getRawContractContractTerms**](RawContractsApi.md#getrawcontractcontractterms) | **GET** /api/v1/raw_contracts/{raw_contractId}/contract_terms |  |
| [**listRawContractBuyoutInputRevisions**](RawContractsApi.md#listrawcontractbuyoutinputrevisions) | **GET** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs/revisions |  |
| [**regenerateRawContractOcrText**](RawContractsApi.md#regeneraterawcontractocrtext) | **POST** /api/v1/raw_contracts/{raw_contractId}/ocr_text/regenerate |  |
| [**replaceRawContractFile**](RawContractsApi.md#replacerawcontractfile) | **PUT** /api/v1/raw_contracts/{raw_contractId}/file |  |
| [**updateRawContractBuyoutInputs**](RawContractsApi.md#updaterawcontractbuyoutinputs) | **PATCH** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs |  |
| [**updateRawContractContractTerms**](RawContractsApi.md#updaterawcontractcontractterms) | **PATCH** /api/v1/raw_contracts/{raw_contractId}/contract_terms |  |
| [**updateRawContractSchool**](RawContractsApi.md#updaterawcontractschooloperation) | **PATCH** /api/v1/raw_contracts/{raw_contractId} |  |



## createRawContract

> RawContractUploaded createRawContract(file, coachId, schoolId, startOn, endOn, changeNote)



File a PDF as a coach\&#39;s RawContract (WINAD-10702), for example an outside-income form a school emailed, so that it can be attached to the coach\&#39;s income report: take the returned &#x60;id&#x60; and send it as &#x60;raw_contract_id&#x60; to PATCH /income_reports/{incomeReportId} (or POST /income_reports). Send multipart/form-data with the PDF as &#x60;file&#x60; and the owner as &#x60;coach_id&#x60;. The file must really be a PDF (its bytes are checked, not its name or declared type) and its name at most 255 characters (counted after Active Storage\&#39;s sanitiser, as for PUT /raw_contracts/{raw_contractId}/file). There is no size limit of our own: the API gateway\&#39;s request limit applies.  This creates a RawContract only, not a pending contract: unlike POST /contracts it adds nothing to the contract-entry queue and no Contract exists for the document. A RawContract has no coach column; the income report that takes the document over carries the coach. &#x60;coach_id&#x60; must be a coach the caller may see. The document\&#39;s school is &#x60;school_id&#x60; when it is sent, else the coach\&#39;s current school. A coach with no position this season has no current school, so &#x60;school_id&#x60; is then required and an upload without it is refused (WINAD-10751). The document is a COACH one, so exactly one Mistral OCR job is queued, as for an upload in the admin UI; read the text from GET /raw_contracts/{raw_contractId}/ocr_text once it finishes. The file is served by GET /raw_contracts/{raw_contractId}/view_file and /download.  &#x60;start_on&#x60; and &#x60;end_on&#x60; are the dates of a Contract, which a RawContract cannot hold. Send both (YYYY-MM-DD, the end not before the start) to file a dated, published Coach contract on the coach in the same transaction, as the admin\&#39;s contract upload does (&#x60;contract_id&#x60; is then set); send neither to create no Contract. One of them alone is refused. Use POST /contracts and its publish call for an undated pending contract or an at-will one.  Until the document is attached, a document sent without dates has no owner record, so the hidden-coach protection (which follows a Contract, income report or termination agreement) does not yet apply to it, even for a coach with visible&#x3D;false: it is readable like any other RawContract by every caller who may read RawContracts. Attach it to the income report promptly; once attached, or when &#x60;start_on&#x60; and &#x60;end_on&#x60; are sent, it is withheld from callers who cannot see the coach.  Everything is created in one transaction after the checks pass, and the stored file is removed again if it fails: a refusal leaves no blob, RawContract or Contract. The creation is recorded in the RawContract\&#39;s audit history with the acting user (none for a client-credentials token), the API client and the optional change_note. Requires the winad_write scope and a user who may create RawContracts. 

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { CreateRawContractRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // Blob | The PDF
    file: BINARY_DATA_HERE,
    // number | The coach the document is filed for
    coachId: 56,
    // number | The school the document is filed under. Optional when the coach has a position this season (the coach\\\'s current school is used); required otherwise (WINAD-10751), else the upload is refused with 422 (errors.school_id). An unknown school is refused with 422 (errors.school_id, \\\"was not found\\\"). (optional)
    schoolId: 56,
    // Date | Optional, YYYY-MM-DD. Together with end_on it also files a dated Coach contract (see above). (optional)
    startOn: 2013-10-20,
    // Date | Optional, YYYY-MM-DD, not before start_on. Required with start_on and refused without it. (optional)
    endOn: 2013-10-20,
    // string | Optional. Why this change is being made, for the internal audit history. It is stored on every audit version this write creates. At most 500 characters after trimming; blank is the same as omitted; a value that is not text (a NUL character included) or is longer is refused with 422 (errors.change_note) before anything is written. Never returned by the write. (optional)
    changeNote: changeNote_example,
  } satisfies CreateRawContractRequest;

  try {
    const data = await api.createRawContract(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **file** | `Blob` | The PDF | [Defaults to `undefined`] |
| **coachId** | `number` | The coach the document is filed for | [Defaults to `undefined`] |
| **schoolId** | `number` | The school the document is filed under. Optional when the coach has a position this season (the coach\\\&#39;s current school is used); required otherwise (WINAD-10751), else the upload is refused with 422 (errors.school_id). An unknown school is refused with 422 (errors.school_id, \\\&quot;was not found\\\&quot;). | [Optional] [Defaults to `undefined`] |
| **startOn** | `Date` | Optional, YYYY-MM-DD. Together with end_on it also files a dated Coach contract (see above). | [Optional] [Defaults to `undefined`] |
| **endOn** | `Date` | Optional, YYYY-MM-DD, not before start_on. Required with start_on and refused without it. | [Optional] [Defaults to `undefined`] |
| **changeNote** | `string` | Optional. Why this change is being made, for the internal audit history. It is stored on every audit version this write creates. At most 500 characters after trimming; blank is the same as omitted; a value that is not text (a NUL character included) or is longer is refused with 422 (errors.change_note) before anything is written. Never returned by the write. | [Optional] [Defaults to `undefined`] |

### Return type

[**RawContractUploaded**](RawContractUploaded.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The RawContract was created and its text extraction queued |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (missing winad_write scope or not permitted to create RawContracts) |  -  |
| **422** | The upload was refused (errors.file for a missing or non-PDF file, a file name longer than 255 characters or with a NUL character or bytes that are not UTF-8; errors.coach_id for a missing or unknown coach; errors.school_id for an unknown school, or for no school_id when the coach has no current school; errors.start_on or errors.end_on for a malformed date, an end before the start or only one of the two; errors.change_note). Nothing was created. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getRawContractBuyoutInputRevision

> RawContractBuyoutInputRevision getRawContractBuyoutInputRevision(rawContractId, revisionId)



Return one revision of the RawContract\&#39;s buyout inputs (WINAD-10717), exactly as it was written. Revisions are never changed.

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { GetRawContractBuyoutInputRevisionRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
    // number | ID of the revision (from the revisions list)
    revisionId: 56,
  } satisfies GetRawContractBuyoutInputRevisionRequest;

  try {
    const data = await api.getRawContractBuyoutInputRevision(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |
| **revisionId** | `number` | ID of the revision (from the revisions list) | [Defaults to `undefined`] |

### Return type

[**RawContractBuyoutInputRevision**](RawContractBuyoutInputRevision.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The revision |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found (no such RawContract, or the revision belongs to another one) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getRawContractBuyoutInputs

> RawContractBuyoutInputs getRawContractBuyoutInputs(rawContractId)



Return the checked buyout inputs (schema buyout-inputs-v1) stored on a RawContract (WINAD-10717), when they were stored, and whether they are stale. Stale means that after the newest revision the contract\&#39;s OCR text was redone (&#x60;ocr_text_changed&#x60;) and/or its contract_terms changed (&#x60;contract_terms_changed&#x60;); the document is kept, only flagged.

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { GetRawContractBuyoutInputsRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
  } satisfies GetRawContractBuyoutInputsRequest;

  try {
    const data = await api.getRawContractBuyoutInputs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |

### Return type

[**RawContractBuyoutInputs**](RawContractBuyoutInputs.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The stored inputs (buyout_inputs is null when none have been stored) |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (insufficient scope, or a document the user cannot read) |  -  |
| **404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getRawContractContractTerms

> RawContractTerms getRawContractContractTerms(rawContractId)



Return the structured contract terms stored on a RawContract (WINAD-10633), and whether the contract\&#39;s OCR text has changed since they were read (contract_terms_stale).

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { GetRawContractContractTermsRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
  } satisfies GetRawContractContractTermsRequest;

  try {
    const data = await api.getRawContractContractTerms(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |

### Return type

[**RawContractTerms**](RawContractTerms.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The stored terms (contract_terms is null when none have been stored) |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (insufficient scope, or a document the user cannot read) |  -  |
| **404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listRawContractBuyoutInputRevisions

> ListRawContractBuyoutInputRevisions200Response listRawContractBuyoutInputRevisions(rawContractId)



List every revision of the RawContract\&#39;s buyout inputs, newest first (WINAD-10717). Requires permission to update the RawContract, because revisions name the person who made each write.

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { ListRawContractBuyoutInputRevisionsRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
  } satisfies ListRawContractBuyoutInputRevisionsRequest;

  try {
    const data = await api.listRawContractBuyoutInputRevisions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |

### Return type

[**ListRawContractBuyoutInputRevisions200Response**](ListRawContractBuyoutInputRevisions200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The revisions |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## regenerateRawContractOcrText

> RegenerateRawContractOcrText200Response regenerateRawContractOcrText(rawContractId)



Re-run Mistral OCR on a raw contract\&#39;s PDF (WINAD-10683). Queues RawContractOcrJob, which replaces the stored OCR &#x60;text&#x60; with page-separated Mistral text (pages joined by \&quot;\\n\\f\\n\&quot;); the contract\&#39;s text state reads &#x60;processing&#x60; until the job finishes. Poll GET /raw_contracts/{raw_contractId}/ocr_text for the result. Use it to refresh text stored before the page separator existed. Admin (manage) users only; a token with any scope is accepted, and the endpoint does not take &#x60;change_note&#x60;. &#x60;POST /raw_contracts/{raw_contractId}/unstract_pdf_text&#x60; is the deprecated alias of this endpoint. 

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { RegenerateRawContractOcrTextRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
  } satisfies RegenerateRawContractOcrTextRequest;

  try {
    const data = await api.regenerateRawContractOcrText(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |

### Return type

[**RegenerateRawContractOcrText200Response**](RegenerateRawContractOcrText200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Text extraction queued |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (the user may not manage raw contracts) |  -  |
| **404** | Not Found |  -  |
| **422** | No file attached to the raw contract |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## replaceRawContractFile

> RawContract replaceRawContractFile(rawContractId, file, changeNote, fileSignedId)



Replace the PDF of a vendor deal\&#39;s RawContract (WINAD-10684). Send multipart/form-data with the new PDF by EXACTLY ONE of &#x60;file&#x60; or &#x60;file_signed_id&#x60;, and an optional &#x60;change_note&#x60;. The RawContract keeps its id and its &#x60;deal_id&#x60; link. The old file (and its OCR copy) is replaced, not kept as an attachment; the stored text is cleared and Mistral OCR is queued once, the way the admin\&#39;s Re-extract does, so &#x60;text&#x60; (and GET /raw_contracts/{id}/ocr_text) reflect the new file once the extraction finishes. The structured &#x60;contract_terms&#x60; are not touched (they read as stale against the new text). &#x60;asset_file_name&#x60;, &#x60;asset_file_size&#x60; and &#x60;asset_content_type&#x60; are set from the new file and &#x60;updated_at&#x60; moves, so the response shows the new file name, size and time.  1. &#x60;file&#x60;: a multipart upload of the PDF. Larger bodies than the API gateway\&#39;s request limit (1 MiB by default) cannot take this route (413). 2. &#x60;file_signed_id&#x60; (WINAD-10820): the signed id returned by POST /contracts/direct_uploads, after the PDF bytes (up to 100 MiB) were PUT to the returned URL. The stored bytes are read back, checked against the declared size and checksum and as a PDF, and that stored file becomes the RawContract\&#39;s file. The signed id expires after 2 hours and works once.  A request with neither or with both is refused with 422 (errors.file and errors.file_signed_id, code invalid_input). A signed id that is unknown, expired, already in use or whose bytes were never uploaded is refused with 422 (errors.file_signed_id, code invalid_input); stored bytes that differ from what was declared are code checksum_mismatch, and bytes that are not a PDF or an invalid file name are code invalid_pdf. A refusal for the number of inputs or for change_note happens before the signed id is looked at, so the same signed id can be sent again. A request refused after the signed id was accepted (its bytes, its file name or the RawContract) removes the uploaded file, so ask for a new signed id before trying again. The server tolerates an empty field as \&quot;not sent\&quot;.  Vendor RawContracts only: a RawContract with no deal, one that belongs to a coach contract (use PUT /contracts/{contractId}/file) or one that a game contract, income report, termination agreement, subscription or system setting also uses is refused with 422 (errors.base) and nothing changes. The file must really be a PDF (its bytes are checked, not its name).  The replacement is recorded as exactly one PaperTrail version of the RawContract (no empty touch versions) with a &#x60;file&#x60; change (filename, byte_size, checksum and content_type, old and new) together with the legacy file columns, the acting user, the API client and the change_note. It is not linked to a contract, so GET /contract_history does not list it. Requires winad_write and a user-backed OAuth token (client-credentials tokens are refused) with permission to update the RawContract. 

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { ReplaceRawContractFileRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the vendor deal\'s RawContract whose PDF is replaced
    rawContractId: 56,
    // Blob | The new contract PDF as a multipart upload. Exactly one of file and file_signed_id is required. (optional)
    file: BINARY_DATA_HERE,
    // string | Optional. Why this change is being made, for the internal audit history. It is stored on every audit version this write creates. At most 500 characters after trimming; blank is the same as omitted; a value that is not text or is longer is refused with 422 (errors.change_note) before anything is written. Never returned by the write. (optional)
    changeNote: changeNote_example,
    // string | Signed id returned by POST /contracts/direct_uploads after the PDF bytes were PUT to the returned URL. Exactly one of file and file_signed_id is required. (optional)
    fileSignedId: fileSignedId_example,
  } satisfies ReplaceRawContractFileRequest;

  try {
    const data = await api.replaceRawContractFile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the vendor deal\&#39;s RawContract whose PDF is replaced | [Defaults to `undefined`] |
| **file** | `Blob` | The new contract PDF as a multipart upload. Exactly one of file and file_signed_id is required. | [Optional] [Defaults to `undefined`] |
| **changeNote** | `string` | Optional. Why this change is being made, for the internal audit history. It is stored on every audit version this write creates. At most 500 characters after trimming; blank is the same as omitted; a value that is not text or is longer is refused with 422 (errors.change_note) before anything is written. Never returned by the write. | [Optional] [Defaults to `undefined`] |
| **fileSignedId** | `string` | Signed id returned by POST /contracts/direct_uploads after the PDF bytes were PUT to the returned URL. Exactly one of file and file_signed_id is required. | [Optional] [Defaults to `undefined`] |

### Return type

[**RawContract**](RawContract.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The file was replaced and OCR queued. The RawContract is returned as by GET /raw_contracts/{raw_contractId}. |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (missing winad_write scope, a client-credentials token with no user, or not permitted to update the RawContract) |  -  |
| **404** | Not Found (no such RawContract, or a coach contract\&#39;s document the caller may not see, or the RawContract was deleted while the request ran). The body is a short &#x60;error&#x60; message naming the model and id; it never repeats the caller\&#39;s visibility rule. |  -  |
| **422** | Neither or both of file and file_signed_id, a refused file_signed_id (errors.file_signed_id, with a code), a non-PDF file, a file name longer than 255 characters (counted after Active Storage\&#39;s sanitiser; the legacy &#x60;asset_file_name&#x60; column holds 255) or with a NUL character or bytes that are not UTF-8 (all errors.file, or errors.file_signed_id for a direct upload), a RawContract that is not a vendor deal\&#39;s (errors.base), or an invalid change_note (errors.change_note). The old file is untouched and nothing is attached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateRawContractBuyoutInputs

> RawContractBuyoutInputs updateRawContractBuyoutInputs(rawContractId, buyoutInputs, changeNote)



Replace the whole buyout_inputs document on a RawContract (WINAD-10717) and add an immutable revision (who, when, change_note, document; see GET .../buyout_inputs/revisions). The body is the document itself: a JSON object with &#x60;schema&#x60; equal to \&quot;buyout-inputs-v1\&quot;, &#x60;rc&#x60; equal to the RawContract id in the path, and &#x60;as_of&#x60; (YYYY-MM-DD). Nothing deeper is checked here (the JSON Schema lives in the data-quality repo); every other key is stored as sent.  Requires the winad_write scope and a user-backed token (client-credentials tokens are refused) with permission to update the RawContract. 

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { UpdateRawContractBuyoutInputsRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
    // BuyoutInputs
    buyoutInputs: ...,
    // string | Optional. Why the inputs are being written; stored on the revision and on the audit version this write creates. It is a query parameter because the request body is the document: a `change_note` key in the body is stored as part of the document and never used as the note. At most 500 characters after trimming; blank is the same as omitted; a value that is not text or is longer is refused with 422 (errors.change_note) before anything is written. Never returned. (optional)
    changeNote: changeNote_example,
  } satisfies UpdateRawContractBuyoutInputsRequest;

  try {
    const data = await api.updateRawContractBuyoutInputs(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |
| **buyoutInputs** | [BuyoutInputs](BuyoutInputs.md) |  | |
| **changeNote** | `string` | Optional. Why the inputs are being written; stored on the revision and on the audit version this write creates. It is a query parameter because the request body is the document: a &#x60;change_note&#x60; key in the body is stored as part of the document and never used as the note. At most 500 characters after trimming; blank is the same as omitted; a value that is not text or is longer is refused with 422 (errors.change_note) before anything is written. Never returned. | [Optional] [Defaults to `undefined`] |

### Return type

[**RawContractBuyoutInputs**](RawContractBuyoutInputs.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The inputs were stored and a revision was added |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (missing winad_write scope, client-credentials token, or not permitted to update the RawContract) |  -  |
| **404** | Not Found |  -  |
| **422** | The body is not a JSON object, &#x60;schema&#x60; is not \&quot;buyout-inputs-v1\&quot;, &#x60;rc&#x60; is missing or not the RawContract id, &#x60;as_of&#x60; is missing or not a date, or the change_note query parameter is not text or is longer than 500 characters (errors.change_note). Nothing was changed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateRawContractContractTerms

> RawContractTerms updateRawContractContractTerms(rawContractId, contractTerms, changeNote)



Replace the whole contract_terms document on a RawContract (WINAD-10633). The body is the document itself: a JSON object with a &#x60;schema&#x60; string (for example \&quot;ticketing-terms-v1\&quot; or \&quot;coach-terms-v1\&quot;) and a &#x60;source&#x60; object (&#x60;rendition_sha256&#x60;, &#x60;run_id&#x60;, &#x60;extracted_at&#x60;, &#x60;method&#x60;). Every other key is a term and is stored as sent; terms are not validated beyond the envelope. &#x60;source.rendition_sha256&#x60; is the SHA-256 (hex) of the OCR text the terms were read from (the &#x60;text&#x60; returned by GET /raw_contracts/{id}/ocr_text); when that text later changes, &#x60;contract_terms_stale&#x60; is true.  Every change is recorded in the audit trail (who, old and new value, when, and the optional change_note query parameter as the reason), so this requires the winad_write scope and a user-backed token (client-credentials tokens are refused) with permission to update the RawContract. 

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { UpdateRawContractContractTermsRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
    // ContractTerms
    contractTerms: ...,
    // string | Optional. Why the terms are being written, for the internal audit history; stored on the audit version this write creates (GET /contract_history does not list RawContract versions, so it is not shown there). It is a query parameter because the request body is the terms document: a `change_note` key in the body is stored as a term and never used as the note. At most 500 characters after trimming; blank is the same as omitted; a value that is not text (change_note[]=a, change_note[k]=v, or containing a NUL character) or is longer is refused with 422 (errors.change_note) before anything is written. Never returned. (optional)
    changeNote: changeNote_example,
  } satisfies UpdateRawContractContractTermsRequest;

  try {
    const data = await api.updateRawContractContractTerms(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |
| **contractTerms** | [ContractTerms](ContractTerms.md) |  | |
| **changeNote** | `string` | Optional. Why the terms are being written, for the internal audit history; stored on the audit version this write creates (GET /contract_history does not list RawContract versions, so it is not shown there). It is a query parameter because the request body is the terms document: a &#x60;change_note&#x60; key in the body is stored as a term and never used as the note. At most 500 characters after trimming; blank is the same as omitted; a value that is not text (change_note[]&#x3D;a, change_note[k]&#x3D;v, or containing a NUL character) or is longer is refused with 422 (errors.change_note) before anything is written. Never returned. | [Optional] [Defaults to `undefined`] |

### Return type

[**RawContractTerms**](RawContractTerms.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The terms were stored |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (missing winad_write scope, client-credentials token, or not permitted to update the RawContract) |  -  |
| **404** | Not Found |  -  |
| **422** | The body is not a JSON object, &#x60;schema&#x60; or &#x60;source&#x60; is missing or invalid, or the change_note query parameter is not text or is longer than 500 characters (errors.change_note). Nothing was changed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateRawContractSchool

> RawContract updateRawContractSchool(rawContractId, updateRawContractSchoolRequest)



Set the school of a RawContract (WINAD-10719). A contract relink is refused with \&quot;Destination Contract employer is unknown\&quot; when the destination RawContract has no school; this sets it. Only &#x60;school_id&#x60; (and an optional &#x60;change_note&#x60;) is read; no other attribute is changed. An unknown, malformed or missing &#x60;school_id&#x60; is refused with 422 (errors.school_id) and nothing changes. The response is the RawContract as by GET /raw_contracts/{raw_contractId}, with the new &#x60;school_id&#x60; and &#x60;school_name&#x60;.  The change is recorded as a PaperTrail version of the RawContract (&#x60;school_id&#x60; old and new, the acting user, the API client and the change_note). When the RawContract belongs to a contract, the version is linked to it and GET /contract_history lists it. Requires winad_write and a user-backed OAuth token (client-credentials tokens are refused) with permission to update the RawContract. 

### Example

```ts
import {
  Configuration,
  RawContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { UpdateRawContractSchoolOperationRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new RawContractsApi(config);

  const body = {
    // number | ID of the RawContract
    rawContractId: 56,
    // UpdateRawContractSchoolRequest
    updateRawContractSchoolRequest: ...,
  } satisfies UpdateRawContractSchoolOperationRequest;

  try {
    const data = await api.updateRawContractSchool(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rawContractId** | `number` | ID of the RawContract | [Defaults to `undefined`] |
| **updateRawContractSchoolRequest** | [UpdateRawContractSchoolRequest](UpdateRawContractSchoolRequest.md) |  | |

### Return type

[**RawContract**](RawContract.md)

### Authorization

[ApiKey](../README.md#ApiKey), [Oauth2 application](../README.md#Oauth2-application)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The school was set. The RawContract is returned as by GET /raw_contracts/{raw_contractId}. |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden (missing winad_write scope, a client-credentials token with no user, or not permitted to update the RawContract) |  -  |
| **404** | Not Found |  -  |
| **422** | Unknown, malformed or missing school_id (errors.school_id), or an invalid change_note (errors.change_note). Nothing is changed. |  -  |
| **409** | The contracts using the document kept changing while it was being locked (errors.raw_contract names the document). Nothing is changed; reload and try again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

