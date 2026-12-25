# UpdateOfferPricesResultDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RejectedOffers** | Pointer to [**[]RejectedOfferPriceUpdateDTO**](RejectedOfferPriceUpdateDTO.md) | Отклоненные элементы с причинами. Не возвращается, если все элементы приняты.  Если отклонены все элементы, ответ также возвращается с кодом &#x60;200&#x60; и &#x60;status: OK&#x60;.  | [optional] 

## Methods

### NewUpdateOfferPricesResultDTO

`func NewUpdateOfferPricesResultDTO() *UpdateOfferPricesResultDTO`

NewUpdateOfferPricesResultDTO instantiates a new UpdateOfferPricesResultDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateOfferPricesResultDTOWithDefaults

`func NewUpdateOfferPricesResultDTOWithDefaults() *UpdateOfferPricesResultDTO`

NewUpdateOfferPricesResultDTOWithDefaults instantiates a new UpdateOfferPricesResultDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRejectedOffers

`func (o *UpdateOfferPricesResultDTO) GetRejectedOffers() []RejectedOfferPriceUpdateDTO`

GetRejectedOffers returns the RejectedOffers field if non-nil, zero value otherwise.

### GetRejectedOffersOk

`func (o *UpdateOfferPricesResultDTO) GetRejectedOffersOk() (*[]RejectedOfferPriceUpdateDTO, bool)`

GetRejectedOffersOk returns a tuple with the RejectedOffers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRejectedOffers

`func (o *UpdateOfferPricesResultDTO) SetRejectedOffers(v []RejectedOfferPriceUpdateDTO)`

SetRejectedOffers sets RejectedOffers field to given value.

### HasRejectedOffers

`func (o *UpdateOfferPricesResultDTO) HasRejectedOffers() bool`

HasRejectedOffers returns a boolean if a field has been set.

### SetRejectedOffersNil

`func (o *UpdateOfferPricesResultDTO) SetRejectedOffersNil(b bool)`

 SetRejectedOffersNil sets the value for RejectedOffers to be an explicit nil

### UnsetRejectedOffers
`func (o *UpdateOfferPricesResultDTO) UnsetRejectedOffers()`

UnsetRejectedOffers ensures that no value is present for RejectedOffers, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


