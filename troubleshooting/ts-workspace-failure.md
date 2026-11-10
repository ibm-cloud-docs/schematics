---

copyright:
  years: 2017, 2026
lastupdated: "2026-11-10"

keywords: workspace create failure, terraform error, terraform fails, workspace fails, ibm cloud schematics, workspace creation fails, request entity too large

subcollection: schematics

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why did my {{site.data.keyword.bpshort}} workspace creation fail?
{: #wks-failure}

Troubleshoot {{site.data.keyword.bplong_notm}} workspace creation failures, such as the Request Entity Too Large error when you create a workspace from a tfstate file.
{: shortdesc}

Review the following sections to help debugging `workspace new` failures. 

## Workspace create fails with message `Request Entity Too Large`
{: #wks-new-fails1}

When you create a workspace from an existing `terraform.tfstate` file, it fails with error code `413` and a message `Required Entiry Too Large`.
{: tsSymptoms}

Your workspace create did not reach the {{site.data.keyword.bpshort}}, due to the limitation of the `terraform.tfstate` file.
{: tsCauses}

Example error message

```text
FAILED
Could not create the workspace. Please verify that your request is correct. If the problem persists, contact IBM Cloud support.


Status Code: 413
Message:

<title>413 Request Entity Too Large</title>
```
{: screen}

The `terraform.tfstate` file must be less than 2 MB. When you create workspace from an existing Terraform state file, the `terraform.tfstate` file must be less than 2 MB. Greater than 2 MB state file is not supported in the {{site.data.keyword.bpshort}}. Rerun the workspace create operation with less than 2 MB state file.
{: tsResolve}
