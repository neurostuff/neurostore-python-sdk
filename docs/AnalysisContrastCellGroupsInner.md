# AnalysisContrastCellGroupsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**healthy** | **bool** |  | [optional] 
**medical_condition** | **List[str]** |  | [optional] 

## Example

```python
from neurostore_sdk.models.analysis_contrast_cell_groups_inner import AnalysisContrastCellGroupsInner

# TODO update the JSON string below
json = "{}"
# create an instance of AnalysisContrastCellGroupsInner from a JSON string
analysis_contrast_cell_groups_inner_instance = AnalysisContrastCellGroupsInner.from_json(json)
# print the JSON string representation of the object
print(AnalysisContrastCellGroupsInner.to_json())

# convert the object into a dict
analysis_contrast_cell_groups_inner_dict = analysis_contrast_cell_groups_inner_instance.to_dict()
# create an instance of AnalysisContrastCellGroupsInner from a dict
analysis_contrast_cell_groups_inner_from_dict = AnalysisContrastCellGroupsInner.from_dict(analysis_contrast_cell_groups_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


