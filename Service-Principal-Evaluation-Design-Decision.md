The issue of whether BenchPress should support evaluating Service Principal configurations has a couple of vectors:

* Bicep (and the underlying ARM) does not have the capability to create a Service Principal
* Terratest (as a model for testing IAC) does not support evaluating a Service Principal
* Best practices in IAC and CI/CD would suggest that Service Principals should not be created in IAC and CI/CD pipelines.

It is for these reasons that it is not recommended that evaluating Service Principals be added as a feature to BenchPress.