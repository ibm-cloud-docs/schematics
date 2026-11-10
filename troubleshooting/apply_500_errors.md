---

copyright:
  years: 2017, 2026
lastupdated: "2026-11-10"

keywords: schematics 500 errors, schematics 5xx errors, schematics server error, ibm cloud schematics, 5xx http errors, apply action fails

subcollection: schematics
content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why am I receiving 5xx HTTP errors in {{site.data.keyword.bpshort}}?
{: #server-errors}

Troubleshoot 5xx HTTP errors, such as 500 server errors, that cause a {{site.data.keyword.bplong_notm}} apply action to fail when a backend service is unavailable.
{: shortdesc}

When you run a {{site.data.keyword.bpshort}} apply action, the action fails with 5xx HTTP errors such as in the following example: 
{: tsSymptoms}

```text
Error: Request failed with status code: 500, ServerErrorResponse: {"incidentID":"11aa11aaaa11-IAD","code":"A0002","description":"Could not connect to a backend service. Try again later.","type":"Authentication"}

```
{: screen}

5xx HTTP errors indicate an issue with the {{site.data.keyword.cloud_notm}} service that you try to create, update, or delete, and usually cannot be resolved by the user. These issues can include networking errors, timeouts, or the service temporarily unavailable.
{: tsCauses}

Because this error does not originate within {{site.data.keyword.bpshort}}, wait a few minutes to rerun the {{site.data.keyword.bpshort}} apply action again. If the apply action continues to fail, note the incident ID and find more detailed logs for this incident ID in your {{site.data.keyword.loganalysislong_notm}} service instance. If you cannot resolve this issue, contact support by opening a support case for the service that you want to work with. Make sure to include the incident ID. For more information, see [Using the Support Center](/docs/support?topic=support-using-avatar).
{: tsResolve}
