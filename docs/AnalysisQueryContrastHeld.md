# AnalysisQueryContrastHeld

Criteria on what the contrast holds fixed: `facet` is a condition atom (never a kind) that both sides' cells carry, that a cell held fixed for both sides carries, or that is true of every condition of the analysis's tasks, and that is not a difference between the sides. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**facet** | [**AnalysisQueryValue**](AnalysisQueryValue.md) |  | [optional] 

## Example

```python
from neurostore_sdk.models.analysis_query_contrast_held import AnalysisQueryContrastHeld

# TODO update the JSON string below
json = "{}"
# create an instance of AnalysisQueryContrastHeld from a JSON string
analysis_query_contrast_held_instance = AnalysisQueryContrastHeld.from_json(json)
# print the JSON string representation of the object
print(AnalysisQueryContrastHeld.to_json())

# convert the object into a dict
analysis_query_contrast_held_dict = analysis_query_contrast_held_instance.to_dict()
# create an instance of AnalysisQueryContrastHeld from a dict
analysis_query_contrast_held_from_dict = AnalysisQueryContrastHeld.from_dict(analysis_query_contrast_held_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


