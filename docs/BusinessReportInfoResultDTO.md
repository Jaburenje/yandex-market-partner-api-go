# BusinessReportInfoResultDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReportId** | **string** | Идентификатор отчета или документа, полученный после запуска генерации. | 
**Report** | Pointer to [**ReportInfoDTO**](ReportInfoDTO.md) |  | [optional] 
**Error** | Pointer to [**ApiTypedErrorDTO**](ApiTypedErrorDTO.md) |  | [optional] 

## Methods

### NewBusinessReportInfoResultDTO

`func NewBusinessReportInfoResultDTO(reportId string, ) *BusinessReportInfoResultDTO`

NewBusinessReportInfoResultDTO instantiates a new BusinessReportInfoResultDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBusinessReportInfoResultDTOWithDefaults

`func NewBusinessReportInfoResultDTOWithDefaults() *BusinessReportInfoResultDTO`

NewBusinessReportInfoResultDTOWithDefaults instantiates a new BusinessReportInfoResultDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReportId

`func (o *BusinessReportInfoResultDTO) GetReportId() string`

GetReportId returns the ReportId field if non-nil, zero value otherwise.

### GetReportIdOk

`func (o *BusinessReportInfoResultDTO) GetReportIdOk() (*string, bool)`

GetReportIdOk returns a tuple with the ReportId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReportId

`func (o *BusinessReportInfoResultDTO) SetReportId(v string)`

SetReportId sets ReportId field to given value.


### GetReport

`func (o *BusinessReportInfoResultDTO) GetReport() ReportInfoDTO`

GetReport returns the Report field if non-nil, zero value otherwise.

### GetReportOk

`func (o *BusinessReportInfoResultDTO) GetReportOk() (*ReportInfoDTO, bool)`

GetReportOk returns a tuple with the Report field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReport

`func (o *BusinessReportInfoResultDTO) SetReport(v ReportInfoDTO)`

SetReport sets Report field to given value.

### HasReport

`func (o *BusinessReportInfoResultDTO) HasReport() bool`

HasReport returns a boolean if a field has been set.

### GetError

`func (o *BusinessReportInfoResultDTO) GetError() ApiTypedErrorDTO`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *BusinessReportInfoResultDTO) GetErrorOk() (*ApiTypedErrorDTO, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *BusinessReportInfoResultDTO) SetError(v ApiTypedErrorDTO)`

SetError sets Error field to given value.

### HasError

`func (o *BusinessReportInfoResultDTO) HasError() bool`

HasError returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


