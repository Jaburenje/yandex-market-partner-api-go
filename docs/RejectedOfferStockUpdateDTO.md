# RejectedOfferStockUpdateDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OfferId** | **string** | Ваш SKU — идентификатор товара в вашей системе.  Правила использования SKU:  * У каждого товара SKU должен быть свой.  * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге.  SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  {% note warning %}  Пробельные символы в начале и конце значения автоматически удаляются. Например, &#x60;\&quot;  SKU123  \&quot;&#x60; и &#x60;\&quot;SKU123\&quot;&#x60; будут обработаны как одинаковые значения.  {% endnote %}  [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  | 
**CampaignId** | Pointer to **int64** | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.  Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:  * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.  ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями.  | [optional] 
**PartnerWarehouseId** | Pointer to **int64** | Идентификатор склада из отклоненного элемента, если был передан. | [optional] 
**Errors** | [**[]ApiTypedErrorDTO**](ApiTypedErrorDTO.md) | Причины отклонения элемента. | 

## Methods

### NewRejectedOfferStockUpdateDTO

`func NewRejectedOfferStockUpdateDTO(offerId string, errors []ApiTypedErrorDTO, ) *RejectedOfferStockUpdateDTO`

NewRejectedOfferStockUpdateDTO instantiates a new RejectedOfferStockUpdateDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRejectedOfferStockUpdateDTOWithDefaults

`func NewRejectedOfferStockUpdateDTOWithDefaults() *RejectedOfferStockUpdateDTO`

NewRejectedOfferStockUpdateDTOWithDefaults instantiates a new RejectedOfferStockUpdateDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOfferId

`func (o *RejectedOfferStockUpdateDTO) GetOfferId() string`

GetOfferId returns the OfferId field if non-nil, zero value otherwise.

### GetOfferIdOk

`func (o *RejectedOfferStockUpdateDTO) GetOfferIdOk() (*string, bool)`

GetOfferIdOk returns a tuple with the OfferId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfferId

`func (o *RejectedOfferStockUpdateDTO) SetOfferId(v string)`

SetOfferId sets OfferId field to given value.


### GetCampaignId

`func (o *RejectedOfferStockUpdateDTO) GetCampaignId() int64`

GetCampaignId returns the CampaignId field if non-nil, zero value otherwise.

### GetCampaignIdOk

`func (o *RejectedOfferStockUpdateDTO) GetCampaignIdOk() (*int64, bool)`

GetCampaignIdOk returns a tuple with the CampaignId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignId

`func (o *RejectedOfferStockUpdateDTO) SetCampaignId(v int64)`

SetCampaignId sets CampaignId field to given value.

### HasCampaignId

`func (o *RejectedOfferStockUpdateDTO) HasCampaignId() bool`

HasCampaignId returns a boolean if a field has been set.

### GetPartnerWarehouseId

`func (o *RejectedOfferStockUpdateDTO) GetPartnerWarehouseId() int64`

GetPartnerWarehouseId returns the PartnerWarehouseId field if non-nil, zero value otherwise.

### GetPartnerWarehouseIdOk

`func (o *RejectedOfferStockUpdateDTO) GetPartnerWarehouseIdOk() (*int64, bool)`

GetPartnerWarehouseIdOk returns a tuple with the PartnerWarehouseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartnerWarehouseId

`func (o *RejectedOfferStockUpdateDTO) SetPartnerWarehouseId(v int64)`

SetPartnerWarehouseId sets PartnerWarehouseId field to given value.

### HasPartnerWarehouseId

`func (o *RejectedOfferStockUpdateDTO) HasPartnerWarehouseId() bool`

HasPartnerWarehouseId returns a boolean if a field has been set.

### GetErrors

`func (o *RejectedOfferStockUpdateDTO) GetErrors() []ApiTypedErrorDTO`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *RejectedOfferStockUpdateDTO) GetErrorsOk() (*[]ApiTypedErrorDTO, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *RejectedOfferStockUpdateDTO) SetErrors(v []ApiTypedErrorDTO)`

SetErrors sets Errors field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


