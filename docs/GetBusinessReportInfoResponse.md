# GetBusinessReportInfoResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | [**ApiResponseStatusType**](ApiResponseStatusType.md) |  | 
**Result** | [**GetBusinessReportInfoResultDTO**](GetBusinessReportInfoResultDTO.md) |  | 

## Methods

### NewGetBusinessReportInfoResponse

`func NewGetBusinessReportInfoResponse(status ApiResponseStatusType, result GetBusinessReportInfoResultDTO, ) *GetBusinessReportInfoResponse`

NewGetBusinessReportInfoResponse instantiates a new GetBusinessReportInfoResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetBusinessReportInfoResponseWithDefaults

`func NewGetBusinessReportInfoResponseWithDefaults() *GetBusinessReportInfoResponse`

NewGetBusinessReportInfoResponseWithDefaults instantiates a new GetBusinessReportInfoResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *GetBusinessReportInfoResponse) GetStatus() ApiResponseStatusType`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GetBusinessReportInfoResponse) GetStatusOk() (*ApiResponseStatusType, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GetBusinessReportInfoResponse) SetStatus(v ApiResponseStatusType)`

SetStatus sets Status field to given value.


### GetResult

`func (o *GetBusinessReportInfoResponse) GetResult() GetBusinessReportInfoResultDTO`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *GetBusinessReportInfoResponse) GetResultOk() (*GetBusinessReportInfoResultDTO, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *GetBusinessReportInfoResponse) SetResult(v GetBusinessReportInfoResultDTO)`

SetResult sets Result field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


