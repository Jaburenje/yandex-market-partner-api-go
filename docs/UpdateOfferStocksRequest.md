# UpdateOfferStocksRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Offers** | [**[]OfferStockUpdateDTO**](OfferStockUpdateDTO.md) | Изменения остатков. Каждый элемент задает остаток товара для одного склада или группы. | 

## Methods

### NewUpdateOfferStocksRequest

`func NewUpdateOfferStocksRequest(offers []OfferStockUpdateDTO, ) *UpdateOfferStocksRequest`

NewUpdateOfferStocksRequest instantiates a new UpdateOfferStocksRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateOfferStocksRequestWithDefaults

`func NewUpdateOfferStocksRequestWithDefaults() *UpdateOfferStocksRequest`

NewUpdateOfferStocksRequestWithDefaults instantiates a new UpdateOfferStocksRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOffers

`func (o *UpdateOfferStocksRequest) GetOffers() []OfferStockUpdateDTO`

GetOffers returns the Offers field if non-nil, zero value otherwise.

### GetOffersOk

`func (o *UpdateOfferStocksRequest) GetOffersOk() (*[]OfferStockUpdateDTO, bool)`

GetOffersOk returns a tuple with the Offers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffers

`func (o *UpdateOfferStocksRequest) SetOffers(v []OfferStockUpdateDTO)`

SetOffers sets Offers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


