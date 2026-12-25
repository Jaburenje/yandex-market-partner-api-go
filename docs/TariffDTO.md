# TariffDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | [**TariffType**](TariffType.md) |  | 
**Amount** | **float64** | Значение тарифа. | 
**Currency** | [**CurrencyType**](CurrencyType.md) |  | 
**Parameters** | [**[]TariffParameterDTO**](TariffParameterDTO.md) | Параметры расчета тарифа. | 

## Methods

### NewTariffDTO

`func NewTariffDTO(type_ TariffType, amount float64, currency CurrencyType, parameters []TariffParameterDTO, ) *TariffDTO`

NewTariffDTO instantiates a new TariffDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTariffDTOWithDefaults

`func NewTariffDTOWithDefaults() *TariffDTO`

NewTariffDTOWithDefaults instantiates a new TariffDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *TariffDTO) GetType() TariffType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *TariffDTO) GetTypeOk() (*TariffType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *TariffDTO) SetType(v TariffType)`

SetType sets Type field to given value.


### GetAmount

`func (o *TariffDTO) GetAmount() float64`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *TariffDTO) GetAmountOk() (*float64, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *TariffDTO) SetAmount(v float64)`

SetAmount sets Amount field to given value.


### GetCurrency

`func (o *TariffDTO) GetCurrency() CurrencyType`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *TariffDTO) GetCurrencyOk() (*CurrencyType, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *TariffDTO) SetCurrency(v CurrencyType)`

SetCurrency sets Currency field to given value.


### GetParameters

`func (o *TariffDTO) GetParameters() []TariffParameterDTO`

GetParameters returns the Parameters field if non-nil, zero value otherwise.

### GetParametersOk

`func (o *TariffDTO) GetParametersOk() (*[]TariffParameterDTO, bool)`

GetParametersOk returns a tuple with the Parameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParameters

`func (o *TariffDTO) SetParameters(v []TariffParameterDTO)`

SetParameters sets Parameters field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


