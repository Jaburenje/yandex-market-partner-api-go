# GetBusinessReportInfoResultDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Reports** | [**[]BusinessReportInfoResultDTO**](BusinessReportInfoResultDTO.md) | По одному элементу на каждый уникальный идентификатор из запроса. Порядок произвольный. | 

## Methods

### NewGetBusinessReportInfoResultDTO

`func NewGetBusinessReportInfoResultDTO(reports []BusinessReportInfoResultDTO, ) *GetBusinessReportInfoResultDTO`

NewGetBusinessReportInfoResultDTO instantiates a new GetBusinessReportInfoResultDTO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetBusinessReportInfoResultDTOWithDefaults

`func NewGetBusinessReportInfoResultDTOWithDefaults() *GetBusinessReportInfoResultDTO`

NewGetBusinessReportInfoResultDTOWithDefaults instantiates a new GetBusinessReportInfoResultDTO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReports

`func (o *GetBusinessReportInfoResultDTO) GetReports() []BusinessReportInfoResultDTO`

GetReports returns the Reports field if non-nil, zero value otherwise.

### GetReportsOk

`func (o *GetBusinessReportInfoResultDTO) GetReportsOk() (*[]BusinessReportInfoResultDTO, bool)`

GetReportsOk returns a tuple with the Reports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReports

`func (o *GetBusinessReportInfoResultDTO) SetReports(v []BusinessReportInfoResultDTO)`

SetReports sets Reports field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


