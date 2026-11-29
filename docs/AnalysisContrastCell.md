# AnalysisContrastCell


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sign** | **str** | positive or negative for the side the cell entered; null for a cell held fixed. | [optional] 
**term** | **str** |  | [optional] 
**term_type** | **str** |  | [optional] 
**level** | **str** |  | [optional] 
**label** | **str** |  | [optional] 
**conditions** | [**List[AnalysisContrastCellConditionsInner]**](AnalysisContrastCellConditionsInner.md) |  | [optional] 
**groups** | [**List[AnalysisContrastCellGroupsInner]**](AnalysisContrastCellGroupsInner.md) |  | [optional] 
**timepoints** | **List[str]** |  | [optional] 
**arms** | **List[str]** |  | [optional] 
**regions** | **List[str]** |  | [optional] 
**covariate** | **str** | For a continuous term, the assessment or term the slope is on. | [optional] 

## Example

```python
from neurostore_sdk.models.analysis_contrast_cell import AnalysisContrastCell

# TODO update the JSON string below
json = "{}"
# create an instance of AnalysisContrastCell from a JSON string
analysis_contrast_cell_instance = AnalysisContrastCell.from_json(json)
# print the JSON string representation of the object
print(AnalysisContrastCell.to_json())

# convert the object into a dict
analysis_contrast_cell_dict = analysis_contrast_cell_instance.to_dict()
# create an instance of AnalysisContrastCell from a dict
analysis_contrast_cell_from_dict = AnalysisContrastCell.from_dict(analysis_contrast_cell_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


