# OfferPriceUpdatePriceDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **float64** | Цена товара. | 
**CurrencyId** | [**CurrencyType**](CurrencyType.md) |  | 
**DiscountBase** | Pointer to **float64** | Зачеркнутая цена.  Число должно быть целым. Вы можете указать цену со скидкой от 5 до 99%.  Передавайте этот параметр при каждом обновлении цены, если предоставляете скидку на товар.  | [optional] 
**MinimumForBestseller** | Pointer to **float64** | Минимальная цена товара для попадания в акцию «Бестселлеры Маркета». Подробнее об этом способе участия читайте [в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/ru/marketing/promos/market/bestsellers#minimum).  При передаче цены ориентируйтесь на значение параметра &#x60;maxPromoPrice&#x60; (максимально возможная цена для участия в акции) в методе [POST v2/businesses/{businessId}/promos/offers](../../reference/promos/getPromoOffers.md).  Товар не попадет в акцию с помощью этого способа, если:  * Не передать этот параметр. Удалится значение, которое вы указали ранее. * В методе [POST v2/businesses/{businessId}/offer-prices](../../reference/prices/getDefaultPrices.md) для этого товара возвращается параметр &#x60;excludedFromBestsellers&#x60; со значением &#x60;true&#x60;.    Но товар по-прежнему сможет попасть в акцию через [автоматическое участие](*auto) или [ручное добавление](*updatePromoOffers).  | [optional] 
**Vat** | Pointer to **int32** | Идентификатор НДС, применяемый для товара:  * &#x60;2&#x60; — НДС 10%. Например, используется при реализации отдельных продовольственных и медицинских товаров. * &#x60;5&#x60; — НДС 0%. Например, используется при продаже товаров, вывезенных в таможенной процедуре экспорта, или при оказании услуг по международной перевозке товаров. * &#x60;6&#x60; — НДС не облагается, используется только для отдельных видов услуг. * &#x60;7&#x60; — НДС 20%. Основной НДС с 2019 года до 1 января 2026 года. При передаче автоматически заменяется на НДС 22% (14). С 1 июля 2026 года значение будет больше недоступно для передачи. * &#x60;10&#x60; — НДС 5%. НДС для упрощенной системы налогообложения (УСН). * &#x60;11&#x60; — НДС 7%. НДС для упрощенной системы налогообложения (УСН). * &#x60;14&#x60; — НДС 22%. Основной НДС с 1 января 2026 года.  Если параметр не указан, используется НДС, установленный в кабинете.  **Для продавцов :no-translate[Market Yandex Go]** недоступна передача и получение НДС.  | [optional] 

## Methods

### NewOfferPriceUpdatePriceDTO

`func NewOfferPriceUpdatePriceDTO(value float64, currencyId CurrencyType, ) *OfferPriceUpdatePriceDTO`

NewOfferPriceUpdatePriceDTO instantiates a new OfferPriceUpdatePriceDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOfferPriceUpdatePriceDTOWithDefaults

`func NewOfferPriceUpdatePriceDTOWithDefaults() *OfferPriceUpdatePriceDTO`

NewOfferPriceUpdatePriceDTOWithDefaults instantiates a new OfferPriceUpdatePriceDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *OfferPriceUpdatePriceDTO) GetValue() float64`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *OfferPriceUpdatePriceDTO) GetValueOk() (*float64, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *OfferPriceUpdatePriceDTO) SetValue(v float64)`

SetValue sets Value field to given value.


### GetCurrencyId

`func (o *OfferPriceUpdatePriceDTO) GetCurrencyId() CurrencyType`

GetCurrencyId returns the CurrencyId field if non-nil, zero value otherwise.

### GetCurrencyIdOk

`func (o *OfferPriceUpdatePriceDTO) GetCurrencyIdOk() (*CurrencyType, bool)`

GetCurrencyIdOk returns a tuple with the CurrencyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrencyId

`func (o *OfferPriceUpdatePriceDTO) SetCurrencyId(v CurrencyType)`

SetCurrencyId sets CurrencyId field to given value.


### GetDiscountBase

`func (o *OfferPriceUpdatePriceDTO) GetDiscountBase() float64`

GetDiscountBase returns the DiscountBase field if non-nil, zero value otherwise.

### GetDiscountBaseOk

`func (o *OfferPriceUpdatePriceDTO) GetDiscountBaseOk() (*float64, bool)`

GetDiscountBaseOk returns a tuple with the DiscountBase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscountBase

`func (o *OfferPriceUpdatePriceDTO) SetDiscountBase(v float64)`

SetDiscountBase sets DiscountBase field to given value.

### HasDiscountBase

`func (o *OfferPriceUpdatePriceDTO) HasDiscountBase() bool`

HasDiscountBase returns a boolean if a field has been set.

### GetMinimumForBestseller

`func (o *OfferPriceUpdatePriceDTO) GetMinimumForBestseller() float64`

GetMinimumForBestseller returns the MinimumForBestseller field if non-nil, zero value otherwise.

### GetMinimumForBestsellerOk

`func (o *OfferPriceUpdatePriceDTO) GetMinimumForBestsellerOk() (*float64, bool)`

GetMinimumForBestsellerOk returns a tuple with the MinimumForBestseller field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumForBestseller

`func (o *OfferPriceUpdatePriceDTO) SetMinimumForBestseller(v float64)`

SetMinimumForBestseller sets MinimumForBestseller field to given value.

### HasMinimumForBestseller

`func (o *OfferPriceUpdatePriceDTO) HasMinimumForBestseller() bool`

HasMinimumForBestseller returns a boolean if a field has been set.

### GetVat

`func (o *OfferPriceUpdatePriceDTO) GetVat() int32`

GetVat returns the Vat field if non-nil, zero value otherwise.

### GetVatOk

`func (o *OfferPriceUpdatePriceDTO) GetVatOk() (*int32, bool)`

GetVatOk returns a tuple with the Vat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVat

`func (o *OfferPriceUpdatePriceDTO) SetVat(v int32)`

SetVat sets Vat field to given value.

### HasVat

`func (o *OfferPriceUpdatePriceDTO) HasVat() bool`

HasVat returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


