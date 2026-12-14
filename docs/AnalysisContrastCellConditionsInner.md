# AnalysisContrastCellConditionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**kind** | **str** |  | [optional] 
**atoms** | **List[str]** | The condition&#39;s &#x60;condition_atom&#x60; entries, &#x60;&lt;axis&gt;:&lt;value&gt;&#x60;. | [optional] 

## Example

```python
from neurostore_sdk.models.analysis_contrast_cell_conditions_inner import AnalysisContrastCellConditionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of AnalysisContrastCellConditionsInner from a JSON string
analysis_contrast_cell_conditions_inner_instance = AnalysisContrastCellConditionsInner.from_json(json)
# print the JSON string representation of the object
print(AnalysisContrastCellConditionsInner.to_json())

# convert the object into a dict
analysis_contrast_cell_conditions_inner_dict = analysis_contrast_cell_conditions_inner_instance.to_dict()
# create an instance of AnalysisContrastCellConditionsInner from a dict
analysis_contrast_cell_conditions_inner_from_dict = AnalysisContrastCellConditionsInner.from_dict(analysis_contrast_cell_conditions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


