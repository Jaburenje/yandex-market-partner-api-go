# GetPromoOffersRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PromoId** | **string** | Идентификатор акции. | 
**Statuses** | Pointer to [**[]PromoOfferParticipationStatusMultiFilterType**](PromoOfferParticipationStatusMultiFilterType.md) | Фильтр для товаров, которые могут участвовать в акции. Можно задать несколько значений. | [optional] 

## Methods

### NewGetPromoOffersRequest

`func NewGetPromoOffersRequest(promoId string, ) *GetPromoOffersRequest`

NewGetPromoOffersRequest instantiates a new GetPromoOffersRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetPromoOffersRequestWithDefaults

`func NewGetPromoOffersRequestWithDefaults() *GetPromoOffersRequest`

NewGetPromoOffersRequestWithDefaults instantiates a new GetPromoOffersRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPromoId

`func (o *GetPromoOffersRequest) GetPromoId() string`

GetPromoId returns the PromoId field if non-nil, zero value otherwise.

### GetPromoIdOk

`func (o *GetPromoOffersRequest) GetPromoIdOk() (*string, bool)`

GetPromoIdOk returns a tuple with the PromoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromoId

`func (o *GetPromoOffersRequest) SetPromoId(v string)`

SetPromoId sets PromoId field to given value.


### GetStatuses

`func (o *GetPromoOffersRequest) GetStatuses() []PromoOfferParticipationStatusMultiFilterType`

GetStatuses returns the Statuses field if non-nil, zero value otherwise.

### GetStatusesOk

`func (o *GetPromoOffersRequest) GetStatusesOk() (*[]PromoOfferParticipationStatusMultiFilterType, bool)`

GetStatusesOk returns a tuple with the Statuses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatuses

`func (o *GetPromoOffersRequest) SetStatuses(v []PromoOfferParticipationStatusMultiFilterType)`

SetStatuses sets Statuses field to given value.

### HasStatuses

`func (o *GetPromoOffersRequest) HasStatuses() bool`

HasStatuses returns a boolean if a field has been set.

### SetStatusesNil

`func (o *GetPromoOffersRequest) SetStatusesNil(b bool)`

 SetStatusesNil sets the value for Statuses to be an explicit nil

### UnsetStatuses
`func (o *GetPromoOffersRequest) UnsetStatuses()`

UnsetStatuses ensures that no value is present for Statuses, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


