# UpdateOfferPricesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | [**ApiResponseStatusType**](ApiResponseStatusType.md) |  | 
**Result** | [**UpdateOfferPricesResultDTO**](UpdateOfferPricesResultDTO.md) |  | 

## Methods

### NewUpdateOfferPricesResponse

`func NewUpdateOfferPricesResponse(status ApiResponseStatusType, result UpdateOfferPricesResultDTO, ) *UpdateOfferPricesResponse`

NewUpdateOfferPricesResponse instantiates a new UpdateOfferPricesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateOfferPricesResponseWithDefaults

`func NewUpdateOfferPricesResponseWithDefaults() *UpdateOfferPricesResponse`

NewUpdateOfferPricesResponseWithDefaults instantiates a new UpdateOfferPricesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *UpdateOfferPricesResponse) GetStatus() ApiResponseStatusType`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *UpdateOfferPricesResponse) GetStatusOk() (*ApiResponseStatusType, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *UpdateOfferPricesResponse) SetStatus(v ApiResponseStatusType)`

SetStatus sets Status field to given value.


### GetResult

`func (o *UpdateOfferPricesResponse) GetResult() UpdateOfferPricesResultDTO`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *UpdateOfferPricesResponse) GetResultOk() (*UpdateOfferPricesResultDTO, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *UpdateOfferPricesResponse) SetResult(v UpdateOfferPricesResultDTO)`

SetResult sets Result field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


