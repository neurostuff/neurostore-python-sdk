# AnalysisQueryContrastShared

Criteria on what both sides of the contrast carry: `facet` is a condition atom or kind that cells on the positive and on the negative side both have. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**facet** | [**AnalysisQueryValue**](AnalysisQueryValue.md) |  | [optional] 

## Example

```python
from neurostore_sdk.models.analysis_query_contrast_shared import AnalysisQueryContrastShared

# TODO update the JSON string below
json = "{}"
# create an instance of AnalysisQueryContrastShared from a JSON string
analysis_query_contrast_shared_instance = AnalysisQueryContrastShared.from_json(json)
# print the JSON string representation of the object
print(AnalysisQueryContrastShared.to_json())

# convert the object into a dict
analysis_query_contrast_shared_dict = analysis_query_contrast_shared_instance.to_dict()
# create an instance of AnalysisQueryContrastShared from a dict
analysis_query_contrast_shared_from_dict = AnalysisQueryContrastShared.from_dict(analysis_query_contrast_shared_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


