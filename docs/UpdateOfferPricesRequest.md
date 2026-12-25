# UpdateOfferPricesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Offers** | [**[]OfferPriceUpdateDTO**](OfferPriceUpdateDTO.md) | Список изменений цен. Один элемент изменяет общую цену товара или его собственную цену в одном магазине.  Для одного &#x60;offerId&#x60; можно передать разные &#x60;campaignId&#x60; и общую цену без &#x60;campaignId&#x60;. Если одна пара «товар и цель обновления» повторяется, все ее вхождения отклоняются с кодом &#x60;DUPLICATE_OFFER&#x60;. Элементы с другими целями обрабатываются независимо.  | 

## Methods

### NewUpdateOfferPricesRequest

`func NewUpdateOfferPricesRequest(offers []OfferPriceUpdateDTO, ) *UpdateOfferPricesRequest`

NewUpdateOfferPricesRequest instantiates a new UpdateOfferPricesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateOfferPricesRequestWithDefaults

`func NewUpdateOfferPricesRequestWithDefaults() *UpdateOfferPricesRequest`

NewUpdateOfferPricesRequestWithDefaults instantiates a new UpdateOfferPricesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOffers

`func (o *UpdateOfferPricesRequest) GetOffers() []OfferPriceUpdateDTO`

GetOffers returns the Offers field if non-nil, zero value otherwise.

### GetOffersOk

`func (o *UpdateOfferPricesRequest) GetOffersOk() (*[]OfferPriceUpdateDTO, bool)`

GetOffersOk returns a tuple with the Offers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffers

`func (o *UpdateOfferPricesRequest) SetOffers(v []OfferPriceUpdateDTO)`

SetOffers sets Offers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


