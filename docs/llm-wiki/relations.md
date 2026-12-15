# Repository relations
Repository: DeepSpeedExamples

## deepspeedai/DeepSpeed
- Status: confirmed
- Relationship: consumer/provider — the examples in this repository consume the DeepSpeed library
- Responsibility: this repository owns runnable example scripts and their docs; deepspeedai/DeepSpeed owns the library API and runtime
- Canonical sources: DeepSpeedExamples:README.md; https://github.com/deepspeedai/DeepSpeed
- Change rule: when DeepSpeed ships breaking API changes, inspect affected example scripts here and run each example's documented check (imports/syntax first; GPU suites only when explicitly requested)
- Evidence: DeepSpeedExamples:README.md sha256:831b66688b5e4c912085eabd60051d0b52087a0266dc8f796b0f8a7aeed55ca5
- Evidence: DeepSpeedExamples:inference/huggingface/text-generation/requirements.txt sha256:33887813296aae0ba46d61c4cb7c5f4d2f1b917ee9687b914be201e8e3058b87
- Observation: README.md line 1 links the DeepSpeed library; requirements.txt pins `deepspeed` as a dependency.
