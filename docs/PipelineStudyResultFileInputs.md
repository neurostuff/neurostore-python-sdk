# PipelineStudyResultFileInputs

The pipeline's inputs; a study_schema record lists the parse and parsed paper it read.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from neurostore_sdk.models.pipeline_study_result_file_inputs import PipelineStudyResultFileInputs

# TODO update the JSON string below
json = "{}"
# create an instance of PipelineStudyResultFileInputs from a JSON string
pipeline_study_result_file_inputs_instance = PipelineStudyResultFileInputs.from_json(json)
# print the JSON string representation of the object
print(PipelineStudyResultFileInputs.to_json())

# convert the object into a dict
pipeline_study_result_file_inputs_dict = pipeline_study_result_file_inputs_instance.to_dict()
# create an instance of PipelineStudyResultFileInputs from a dict
pipeline_study_result_file_inputs_from_dict = PipelineStudyResultFileInputs.from_dict(pipeline_study_result_file_inputs_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


