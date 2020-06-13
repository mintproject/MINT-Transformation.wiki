Desktop Application for Model Execution (DAME) is a command line interface for executing environmental models. Our MINT Transformation service is being used as a component in their workflow.

Integration
-----------

Predefined pipelines in MINT Transformation are published as YAML configuration files with some specific conventions designed for the integration.

**DAME Convention**
- Replace values in `inputs` sections by `{PARAMS_}`, `{INPUTS_}` and `{OUTPUTS_}`
- 