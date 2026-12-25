# UpdateOfferStocksResultDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RejectedOffers** | Pointer to [**[]RejectedOfferStockUpdateDTO**](RejectedOfferStockUpdateDTO.md) | Элементы запроса с ошибками. Поле отсутствует, если все элементы приняты. | [optional] 

## Methods

### NewUpdateOfferStocksResultDTO

`func NewUpdateOfferStocksResultDTO() *UpdateOfferStocksResultDTO`

NewUpdateOfferStocksResultDTO instantiates a new UpdateOfferStocksResultDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateOfferStocksResultDTOWithDefaults

`func NewUpdateOfferStocksResultDTOWithDefaults() *UpdateOfferStocksResultDTO`

NewUpdateOfferStocksResultDTOWithDefaults instantiates a new UpdateOfferStocksResultDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRejectedOffers

`func (o *UpdateOfferStocksResultDTO) GetRejectedOffers() []RejectedOfferStockUpdateDTO`

GetRejectedOffers returns the RejectedOffers field if non-nil, zero value otherwise.

### GetRejectedOffersOk

`func (o *UpdateOfferStocksResultDTO) GetRejectedOffersOk() (*[]RejectedOfferStockUpdateDTO, bool)`

GetRejectedOffersOk returns a tuple with the RejectedOffers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRejectedOffers

`func (o *UpdateOfferStocksResultDTO) SetRejectedOffers(v []RejectedOfferStockUpdateDTO)`

SetRejectedOffers sets RejectedOffers field to given value.

### HasRejectedOffers

`func (o *UpdateOfferStocksResultDTO) HasRejectedOffers() bool`

HasRejectedOffers returns a boolean if a field has been set.

### SetRejectedOffersNil

`func (o *UpdateOfferStocksResultDTO) SetRejectedOffersNil(b bool)`

 SetRejectedOffersNil sets the value for RejectedOffers to be an explicit nil

### UnsetRejectedOffers
`func (o *UpdateOfferStocksResultDTO) UnsetRejectedOffers()`

UnsetRejectedOffers ensures that no value is present for RejectedOffers, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


