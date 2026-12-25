# UpdateOfferStocksResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | [**ApiResponseStatusType**](ApiResponseStatusType.md) |  | 
**Result** | [**UpdateOfferStocksResultDTO**](UpdateOfferStocksResultDTO.md) |  | 

## Methods

### NewUpdateOfferStocksResponse

`func NewUpdateOfferStocksResponse(status ApiResponseStatusType, result UpdateOfferStocksResultDTO, ) *UpdateOfferStocksResponse`

NewUpdateOfferStocksResponse instantiates a new UpdateOfferStocksResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateOfferStocksResponseWithDefaults

`func NewUpdateOfferStocksResponseWithDefaults() *UpdateOfferStocksResponse`

NewUpdateOfferStocksResponseWithDefaults instantiates a new UpdateOfferStocksResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *UpdateOfferStocksResponse) GetStatus() ApiResponseStatusType`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *UpdateOfferStocksResponse) GetStatusOk() (*ApiResponseStatusType, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *UpdateOfferStocksResponse) SetStatus(v ApiResponseStatusType)`

SetStatus sets Status field to given value.


### GetResult

`func (o *UpdateOfferStocksResponse) GetResult() UpdateOfferStocksResultDTO`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *UpdateOfferStocksResponse) GetResultOk() (*UpdateOfferStocksResultDTO, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *UpdateOfferStocksResponse) SetResult(v UpdateOfferStocksResultDTO)`

SetResult sets Result field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


