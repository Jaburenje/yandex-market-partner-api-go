# OfferPriceUpdateDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OfferId** | **string** | Ваш SKU — идентификатор товара в вашей системе.  Правила использования SKU:  * У каждого товара SKU должен быть свой.  * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге.  SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).  {% note warning %}  Пробельные символы в начале и конце значения автоматически удаляются. Например, &#x60;\&quot;  SKU123  \&quot;&#x60; и &#x60;\&quot;SKU123\&quot;&#x60; будут обработаны как одинаковые значения.  {% endnote %}  [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)  | 
**CampaignId** | Pointer to **int64** | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.  Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:  * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.  ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями.  | [optional] 
**Price** | Pointer to [**OfferPriceUpdatePriceDTO**](OfferPriceUpdatePriceDTO.md) | Новая цена. Для заполненной цены укажите &#x60;value&#x60; и &#x60;currencyId&#x60;.  Если &#x60;discountBase&#x60; не передан, ранее установленная зачеркнутая цена удаляется. Для общей цены отсутствие &#x60;minimumForBestseller&#x60; удаляет прежнюю минимальную цену. Для магазина отсутствие &#x60;vat&#x60; сбрасывает индивидуальный НДС: используется настройка магазина.  Для магазина отсутствие &#x60;price&#x60; или значение &#x60;null&#x60; удаляет собственную текущую и зачеркнутую цену и сбрасывает индивидуальный НДС. Если общая цена есть, магазин переходит на нее.  Для общей цены отсутствие &#x60;price&#x60; или значение &#x60;null&#x60; является ошибкой элемента: удалить общую цену этим методом нельзя.  Пустой объект и нулевое &#x60;value&#x60; являются ошибкой элемента, а не командой удаления цены.  | [optional] 

## Methods

### NewOfferPriceUpdateDTO

`func NewOfferPriceUpdateDTO(offerId string, ) *OfferPriceUpdateDTO`

NewOfferPriceUpdateDTO instantiates a new OfferPriceUpdateDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOfferPriceUpdateDTOWithDefaults

`func NewOfferPriceUpdateDTOWithDefaults() *OfferPriceUpdateDTO`

NewOfferPriceUpdateDTOWithDefaults instantiates a new OfferPriceUpdateDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOfferId

`func (o *OfferPriceUpdateDTO) GetOfferId() string`

GetOfferId returns the OfferId field if non-nil, zero value otherwise.

### GetOfferIdOk

`func (o *OfferPriceUpdateDTO) GetOfferIdOk() (*string, bool)`

GetOfferIdOk returns a tuple with the OfferId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOfferId

`func (o *OfferPriceUpdateDTO) SetOfferId(v string)`

SetOfferId sets OfferId field to given value.


### GetCampaignId

`func (o *OfferPriceUpdateDTO) GetCampaignId() int64`

GetCampaignId returns the CampaignId field if non-nil, zero value otherwise.

### GetCampaignIdOk

`func (o *OfferPriceUpdateDTO) GetCampaignIdOk() (*int64, bool)`

GetCampaignIdOk returns a tuple with the CampaignId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignId

`func (o *OfferPriceUpdateDTO) SetCampaignId(v int64)`

SetCampaignId sets CampaignId field to given value.

### HasCampaignId

`func (o *OfferPriceUpdateDTO) HasCampaignId() bool`

HasCampaignId returns a boolean if a field has been set.

### GetPrice

`func (o *OfferPriceUpdateDTO) GetPrice() OfferPriceUpdatePriceDTO`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *OfferPriceUpdateDTO) GetPriceOk() (*OfferPriceUpdatePriceDTO, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *OfferPriceUpdateDTO) SetPrice(v OfferPriceUpdatePriceDTO)`

SetPrice sets Price field to given value.

### HasPrice

`func (o *OfferPriceUpdateDTO) HasPrice() bool`

HasPrice returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


