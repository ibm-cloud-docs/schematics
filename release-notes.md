---

copyright:
  years: 2017, 2026
lastupdated: "2026-11-10"

keywords: schematics whats new?, schematics features and enhancements, schematics releases, ibm cloud schematics, release notes, whats new, documentation updates

subcollection: schematics

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}

# Release notes and updates for {{site.data.keyword.bplong_notm}}
{: #schematics-relnotes}

Review the monthly release notes to learn about the latest {{site.data.keyword.bplong_notm}} features, enhancements, and documentation changes for the service.
{: shortdesc}

{{site.data.keyword.bplong_notm}} is deprecating older versions of Terraform and introducing support for newer Terraform version. For more information, see the [Schematics Terraform deprecation lifecycle](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-phase) and the [Deprecation Schedule](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-timeline).
{: deprecated}

## August 2026
{: #August-2026}

Review the release notes for August 2026.
{: shortdesc}

### 26 August 2026
{: #schematics-aug2626}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.9.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) release includes the following enhancements:
    - **Added support for Terraform v1.12, v1.13, and v1.14**: Agent v1.9.0 now supports Terraform versions `1.12`, `1.13`, and `1.14`.
    - **AgentKPI** feature flag is disabled by default in this agent version. 

## July 2026
{: #July-2026}

Review the release notes for July 2026.
{: shortdesc}

### 24 July 2026
{: #schematics-jul2426}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.8.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) release includes the following enhancements:
    - **Added support for Terraform v1.13 and v1.14**: Agent v1.8.0 now supports Terraform versions `1.13` and `1.14`.

## March 2026
{: #March-2026}

Review the release notes for March 2026.
{: shortdesc}

### 20 March 2026
{: #schematics-mar2026}
{: release-note}

Hyper Protect Crypto Services (HPCS) integration deprecated
:  Support for Hyper Protect Crypto Services (HPCS) as a key management service for {{site.data.keyword.bpshort}} is now deprecated. Existing HPCS integrations will continue to function, but new integrations with HPCS are no longer supported.

Migration to Key Protect recommended
:  Customers currently using HPCS are encouraged to migrate to {{site.data.keyword.keymanagementservicelong_notm}}. Key Protect is available in two deployment options to meet your security and compliance requirements:
   - **Key Protect Multi-Tenant (BYOK):** A shared key management service with FIPS 140-2 Level 3 certified HSMs that provides Bring Your Own Key (BYOK) capability
   - **Key Protect Dedicated (KYOK):** A single-tenant service with dedicated FIPS 140-2 Level 3 certified HSMs that provides Keep Your Own Key (KYOK) capability for enhanced security and exclusive control

   Both Key Protect deployment options provide suitable alternatives to HPCS. For more information about integrating with Key Protect, see [KMS integration for BYOK or KYOK](/docs/schematics?topic=schematics-kms-integration) and [Data security](/docs/schematics?topic=schematics-secure-data#data-storage).

### 05 March 2026
{: #schematics-mar0526}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.7.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) release includes the following enhancements:
    - **Added support for Virtual Private Endpoints (VPE) way of deployments**: Enabled agent deployment using Virtual Private Endpoints (VPE).

## December 2025
{: #December-2025}

Review the release notes for December 2025.
{: shortdesc}

### 15 December 2025
{: #schematics-dec1525}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.6.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) release includes the following enhancements:
    - **Platform alignment (Replatforming)**: Updated to support the replatformed {{site.data.keyword.bpshort}} environment. Announced IP address changes as part of the migration. Users must update COS `endpoint_type` from `private` to `direct` in their Terraform code. For more information about the public and private IP addresses, refer to [Firewall access - allowed IP addresses](/docs/schematics?topic=schematics-allowed-ipaddresses).
    - **Security fixes**: Resolved vulnerabilities in agent components (log-collector and operator).
    - **Log collection fix**: Fixed an issue where the log collector failed to gather logs from microservices.
    - **Multi-credential support**: Agents now support multiple credentials across multiple hosts.


## November 2025
{: #November-2025}

Review the release notes for November 2025.
{: shortdesc}




### 05 November 2025
{: #schematics-nov0525}
{: release-note}

Upcoming Terraform version updates in {{site.data.keyword.bpshort}}
:   The updated plan outlines the [deprecation timeline for the current Terraform versions](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-timeline), guiding you towards the next supported version. An announcement to [support Terraform v1.13.4 and set Terraform v1.12 as the default](https://cloud.ibm.com/status/announcement?component=schematics){: external} starting  December 8, 2025.

## October 2025
{: #October-2025}

Review the release notes for October 2025.
{: shortdesc}

### 27 October 2025
{: #schematics-oct2725}
{: release-note}

Enhanced Ansible management in {{site.data.keyword.bpshort}} Action
:   The enhancement introduces enabling seamless automation through GitHub and GitLab repositories by [create](/docs/schematics?topic=schematics-action-working), [update](/docs/schematics?topic=schematics-action-working-update), and [delete](/docs/schematics?topic=schematics-delete-ansible-actions) {{site.data.keyword.bpshort}} Action. Enhanced monitoring features provide detailed [action states](/docs/schematics?topic=schematics-action-state-diagram) and [job histories](/docs/schematics?topic=schematics-action-jobs), improving visibility and control over Ansible workflows.

Secure credential and variable management
:   You can now securely [manage credentials](/docs/schematics?topic=schematics-sch-multihost-setup#sch-multihost-credentials), [variables](/docs/schematics?topic=schematics-sch-multihost-setup#sch-multihost-variable), and [inventories](/docs/schematics?topic=schematics-inventories-setup), ensuring robust configuration and streamlined execution of automation tasks.

Inventory management
:   Define target hosts by using [resource inventories](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-create-inv), supporting both [static](/docs/schematics?topic=schematics-inventories-setup#static-inv) and [dynamic](/docs/schematics?topic=schematics-inventories-setup#dynamic-inv) inventory creation methods.

Release {{site.data.keyword.bpshort}} CLI plug-in to manage multihost credentials and variables during the creation and update of inventories.
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.29](/docs/schematics?topic=schematics-schematics-cli-reference&interface=ui#cli_version-releases).

## September 2025
{: #September-2025}

Review the release notes for September 2025.
{: shortdesc}

### 23 September 2025
{: #schematics-sept2325}
{: release-note}

Additional IP addresses for {{site.data.keyword.bpshort}} Dallas (us-south) region from 23 October 2025
:   Additional IP addresses for allowlisting {{site.data.keyword.bpshort}} endpoints in the Dallas (us-south) region. For more information about the public and private IP addresses, refer to [Firewall access - allowed IP addresses](/docs/schematics?topic=schematics-allowed-ipaddresses).

Agent deployment in `ca-mon` cluster
:   When upgrading an Agent in the `ca-mon` cluster, both the `private` and `public` service endpoints must be enabled. These endpoints are required only during installation or upgrade. For more information, refer to [Preparing for agent deployment](/docs/schematics?topic=schematics-plan-agent-overview&interface=ui), [prerequisites](/docs/schematics?topic=schematics-agent-infrastructure-overview&interface=ui#agents-setup-prereq), [deploying agents](/docs/schematics?topic=schematics-deploy-agent-overview&interface=ui#agent-create-note), and [updating agents](/docs/schematics?topic=schematics-update-agent-overview&interface=ui).

### 17 September 2025
{: #schematics-sept1725}
{: release-note}

Integrating {{site.data.keyword.secrets-manager_short}} in {{site.data.keyword.bpshort}}
:   {{site.data.keyword.bpshort}} supports [integration with {{site.data.keyword.secrets-manager_short}}](/docs/schematics?topic=schematics-sm-integration&interface=ui) that allows you to securely manage sensitive information without displaying actual secret values in {{site.data.keyword.bpshort}} automation stacks.

### 12 September 2025
{: #schematics-sept1225}
{: release-note}

Additional IP addresses for {{site.data.keyword.bpshort}} Washington DC (us-east) region from 9th October 2025
:   Additional IP addresses for allowlisting {{site.data.keyword.bpshort}} endpoints in the Washington DC (us-east) region. For more information about the public and private IP addresses, refer to [Firewall access - allowed IP addresses](/docs/schematics?topic=schematics-allowed-ipaddresses). 

## August 2025
{: #August-2025}

Review the release notes for August 2025.
{: shortdesc}

### 25 August 2025
{: #schematics-aug2525}
{: release-note}

Additional IP addresses for {{site.data.keyword.bpshort}} London (`eu-gb`) and Frankfurt (`eu-de`) region
:   Addition of IP addresses for allowlisting {{site.data.keyword.bpshort}} endpoints in the `London (eu-gb)` and `Frankfurt (eu-de)` region endpoints. For more information, refer [Firewall access - allowed IP addresses](/docs/schematics?topic=schematics-allowed-ipaddresses).

### 4 August 2025
{: #schematics-aug0425}
{: release-note}

New {{site.data.keyword.bpshort}} locations
:   You can create {{site.data.keyword.bpshort}} service instances in the Montreal (`ca-mon`) region by using the {{site.data.keyword.bpshort}} console location selector or by targeting the region through [CLI](/docs/schematics?topic=schematics-schematics-cli-reference), or [API](https://cloud.ibm.com/apis/schematics#api-endpoints){:external}. For more information, see [Locations and service endpoints](/docs/schematics?topic=schematics-locations) and [Where is your data stored?](/docs/schematics?topic=schematics-secure-data#pi-location).

Logging and monitoring in Montreal region
:   {{site.data.keyword.bpshort}} now supports [Activity Tracker events](/docs/schematics?topic=schematics-at_events), [logging](/docs/schematics?topic=schematics-logging), and [monitoring](/docs/schematics?topic=schematics-monitoring) metrics in the Montreal region.

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.5.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) supports on Montreal (`ca-mon`) region and supports Terraform version `1.10`, `1.11`, `1.12`.

### 1 August 2025
{: #schematics-aug0125}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in to update the metadata for subnamespaces and subcommands.
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.28](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## July 2025
{: #July-2025}

Review the release notes for July 2025.
{: shortdesc}

### 31 July 2025
{: #schematics-jul3125}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in to support Montreal endpoints
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.27](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases) to support Montreal endpoints through `ca-mon` region.



### 29 July 2025
{: #schematics-jul2925}
{: release-note}

{{site.data.keyword.bpshort}} support `Terraform_v1.11.2` and `Terraform_v1.12.4`
:   The {{site.data.keyword.bpshort}} Workspace supports `Terraform_v1.11`. `Terraform_v1.12`. For more information, see [Announcement](https://cloud.ibm.com/status/announcement?component=schematics){: external}.



## June 2025
{: #June-2025}

Review the release notes for June 2025.
{: shortdesc}

### 12 June 2025
{: #schematics-june1225}
{: release-note}

Added an endpoint FAQ
:   Added the [{{site.data.keyword.bpshort}} endpoint support FAQ](/docs/schematics?topic=schematics-general-faq#sch-endpoint-faq).

## April 2025
{: #April-2025}

Review the release notes for April 2025.
{: shortdesc}

### 25 April 2025
{: #schematics-apr2525}
{: release-note}

`Terraform_v1.10.5` support in {{site.data.keyword.bpshort}}
:   {{site.data.keyword.bpshort}} Workspace now supports `Terraform_v1.10.5`. `Terraform_v1.9.2` is maintained as default version till further announcement.

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.4.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) supports on `ca-tor` region.

### 08 April 2025
{: #schematics-apr0825}
{: release-note}

New {{site.data.keyword.bpshort}} locations
:   You can now create {{site.data.keyword.bpshort}} service instances in Toronto (`ca-tor`) using the {{site.data.keyword.bpshort}} console location selector or by targeting the matching {{site.data.keyword.cloud_notm}} region through [CLI](/docs/schematics?topic=schematics-schematics-cli-reference) and [API](/apis/schematics#api-endpoints). For more information, see [Locations and service endpoints](/docs/schematics?topic=schematics-locations) and [Where is your data stored?](/docs/schematics?topic=schematics-secure-data#pi-location)

Logging and monitoring in Toronto region
:   {{site.data.keyword.bpshort}} now supports [Activity Tracking events](/docs/schematics?topic=schematics-at_events), [logging](/docs/schematics?topic=schematics-logging), and [monitoring](/docs/schematics?topic=schematics-monitoring) metrics in the Toronto region.

### 07 April 2025
{: #schematics-apr0725}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.26](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## February 2025
{: #February-2025}

Review the release notes for February 2025.
{: shortdesc}

### 28 February 2025
{: #schematics-feb2025}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.3.1](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) release fixes the Ansible inventory generation in the UI for Windows system.

## January 2025
{: #January-2025}

Review the release notes for January 2025.
{: shortdesc}

### 20 January 2025
{: #schematics-jan2025}
{: release-note}

{{site.data.keyword.bpshort}} releases Open reference picker in Git repository URL
:    To securely validate and clone the template from your Git repository URL, you can use the `Open reference picker` to select your {{site.data.keyword.secrets-manager_short}} key reference in the [create](/docs/schematics?topic=schematics-sch-create-wks&interface=ui#create-wks-ui) workspace, [update](/docs/schematics?topic=schematics-sch-update-wks&interface=ui#update-wks-ui) workspace, [create](/docs/schematics?topic=schematics-action-working&interface=ui) action, and [update](/docs/schematics?topic=schematics-action-working-update&interface=ui) action.

### 10 January 2025
{: #schematics-jan1025}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.25](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 08 January 2025
{: #schematics-jan0825}
{: release-note}

Update workspace feature upgrade
:   The {{site.data.keyword.bplong_notm}} supports [workspace update variables](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-update-variables) CLI command to update only the needed input variables for an existing workspace.

{{site.data.keyword.bpshort}} enhances the destory feature
:   The {{site.data.keyword.bplong_notm}} enhances the [ibmcloud schematics destroy](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-destroy) command with the preview to list all the job resources that are going to be destroyed before prompting for a confirmation.

{{site.data.keyword.bpshort}} get command supports encryption status
:   The {{site.data.keyword.bplong_notm}} [workspace](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-get), [an action](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-get-action), and [an agent](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-get) get commands is enhanced to fetch the `Encryption CRN` and `Encryption Status` such as `IBM Default` or `BYOK` or `KYOK` details.

## December 2024
{: #December-2024}

Review the release notes for December 2024.
{: shortdesc}

### 18 December 2024
{: #schematics-dec1424}
{: release-note}

{{site.data.keyword.bpshort}} supports region-based access
:    {{site.data.keyword.bpshort}} supports [Region-based access](/docs/schematics?topic=schematics-access#rba-role) feature. For more information about configuration, see the steps [to set up region-based access to invite a user](/docs/schematics?topic=schematics-access#rba-access-setup).

## November 2024
{: #November-2024}

Review the release notes for November 2024.
{: shortdesc}

### 14 November 2024
{: #schematics-nov1424}
{: release-note}

{{site.data.keyword.bpshort}} in Platform automation UI
:   Platform automation includes Terraform, Ansible, and Extensions. For more details about exploring Terraform, Ansible, and Extension, see [Working with Terraform](/docs/schematics?topic=schematics-sch-create-wks&interface=ui#create-wks-ui), [Working with Ansible](/docs/schematics?topic=schematics-action-working&interface=ui), and [Working with Extensions](/docs/schematics?topic=schematics-agent-infrastructure-overview&interface=ui#agents-infra-workspace).

## October 2024
{: #October-2024}

Review the release notes for October 2024.
{: shortdesc}

### 30 October 2024
{: #schematics-oct3024}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.3.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) supports `schematics-agent-ansible-job` image instead of an existing `schematics-ansible-job` and `Terraform version 1.9`.

### 24 October 2024
{: #schematics-oct2424}
{: release-note}

New {{site.data.keyword.cloudaccesstrailshort}} topic
:   See [{{site.data.keyword.cloudaccesstrailshort}} events for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-at_events).

Added logging topic
:   See [Logging events for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-logging).

New {{site.data.keyword.monitoringshort}} metrics topic
:   See [{{site.data.keyword.monitoringshort}} events for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-monitoring).

## September 2024
{: #September-2024}

Review the release notes for September 2024.
{: shortdesc}

### 23 September 2024
{: #schematics-sept2324}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.2.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) release supports Terraform `version 1.5` and `version 1.6`.

## August 2024
{: #August-2024}

Review the release notes for August 2024.
{: shortdesc}

### 21 August 2024
{: #schematics-aug2124}
{: release-note}

`Terraform_v1.7.5`, `Terraform_v1.8.5`, and `Terraform_v1.9.2` support in {{site.data.keyword.bpshort}}
:   {{site.data.keyword.bpshort}} Workspace now supports `Terraform_v1.7.5`, `Terraform_v1.8.5`, and `Terraform_v1.9.2` versions. `Terraform_v1.6.6` is maintained as default version till further announcement.

:   [Announcement of {{site.data.keyword.bpshort}} supporting of Terraform versions](https://cloud.ibm.com/status/announcement?component=schematics){: external}.

## July 2024
{: #July-2024}

Review the release notes for July 2024.
{: shortdesc}

### 23 July 2024
{: #schematics-july2324}
{: release-note}

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.1.1](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) released.

### 8 July 2024
{: #schematics-july0824}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.24](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 3 July 2024
{: #schematics-july0324}
{: release-note}

Update the {{site.data.keyword.bpshort}} Terraform version release plan
:   The {{site.data.keyword.bpshort}} [Terraform version release plan](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-timeline).

## June 2024
{: #June-2024}

Review the release notes for June 2024.
{: shortdesc}

### 11 June 2024
{: #schematics-june1124}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.23](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 05 June 2024
{: #schematics-june0524}
{: release-note}

Terraform_v1.6.6 support in {{site.data.keyword.bpshort}}
:   {{site.data.keyword.bpshort}} service supports `Terraform_v1.6.6` from 5 June 2024. `Terraform_v1.5.7` is maintained as default version till 10 July 2024.

:   [Announcement of {{site.data.keyword.bpshort}} supporting of Terraform v1.6.6](https://cloud.ibm.com/status/announcement?component=schematics){: external}.

## May 2024
{: #May-2024}

Review the release notes for May 2024.
{: shortdesc}

### 31 May 2024
{: #schematics-may3124}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.22](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).



### 16 May 2024
{: #schematics-may1624}
{: release-note}

Enhanced FAQ documentation
:   Added an FAQ to retrieve the [{{site.data.keyword.bpshort}} Workspace ID environment variable](/docs/schematics?topic=schematics-workspaces-faq#retrieve-wks-id-env-var-faq).

## April 2024
{: #April-2024}

Review the release notes for April 2024.
{: shortdesc}

### 19 April 2024
{: #schematics-apr1924}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.21](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).


### 17 April 2024
{: #schematics-apr1724}
{: release-note}

Announcement of {{site.data.keyword.bpshort}} deprecation of Terraform version
:   [Announcement of {{site.data.keyword.bpshort}} deprecation of Terraform version 0.13 through 1.3.6](https://cloud.ibm.com/status/announcement?component=schematics){: external} from 18 April 2024. For more information, see [Deprecation schedule](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-timeline).


## March 2024
{: #March-2024}

Review the release notes for March 2024.
{: shortdesc}

### 25 March 2024
{: #schematics-mar2524}
{: release-note}

{{site.data.keyword.bpshort}} Agents support {{site.data.keyword.redhat_openshift_notm}} {{site.data.keyword.containershort_notm}}
:   The {{site.data.keyword.bpshort}} Agents support [{{site.data.keyword.redhat_openshift_notm}} {{site.data.keyword.containershort_notm}}](/docs/schematics?topic=schematics-plan-agent-overview) cluster.

Release {{site.data.keyword.bpshort}} Agents version
:   The {{site.data.keyword.bpshort}} [agent version v1.1.0](/docs/schematics?topic=schematics-update-agent-overview#agent_version-releases) released.

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.20](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).



### 08 March 2024
{: #schematics-mar0824}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.18](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## February 2024
{: #February-2024}

Review the release notes for February 2024.
{: shortdesc}



### 28 February 2024
{: #schematics-feb2824}
{: release-note}

Deprecate creation of workspace by using the {{site.data.keyword.terraform-provider_full_notm}} `v1.2` and `v1.3`
:   {{site.data.keyword.bplong_notm}} deprecates creation of workspace by using the {{site.data.keyword.terraform-provider_full_notm}} `v1.2`, and `v1.3`template from 2nd week of April 2024.

### 14 February 2024
{: #schematics-feb1424}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.17](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 07 February 2024
{: #schematics-feb0724}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.16](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## January 2024
{: #January-2024}

Review the release notes for January 2024.
{: shortdesc}

### 24 January 2024
{: #schematics-jan2424}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.15](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 18 January 2024
{: #schematics-jan1824}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.14](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).



### 10 January 2024
{: #schematics-jan1024}
{: release-note}

{{site.data.keyword.bpshort}} support for agent is generally available (GA) with full production support.
:   {{site.data.keyword.bpshort}} Agent extends the ability to use {{site.data.keyword.bpshort}} workspace and action jobs to provision, configure, and securely access your infrastructure. See the following content to learn about {{site.data.keyword.bpshort}} Agent releases.
    - [Landing page](/docs/schematics) to start your {{site.data.keyword.bpshort}} Agent engagement
    - [About {{site.data.keyword.bpshort}} Agent](/docs/schematics?topic=schematics-agent-about-intro) and its usage
    - To plan and manage an agent:
      - [Planning for an agent](/docs/schematics?topic=schematics-plan-agent-overview)
      - [Prerequisites for an agent deployment](/docs/schematics?topic=schematics-agent-infrastructure-overview)
      - [Deploying an agent](/docs/schematics?topic=schematics-deploy-agent-overview)
      - [Displaying an agent](/docs/schematics?topic=schematics-display-agentb1-overview)
      - [Deleting an agent](/docs/schematics?topic=schematics-delete-agent-overview)
    - To use an agent by:
      - [Creating policies](/docs/schematics?topic=schematics-policy-manage)
      - [Monitoring health](/docs/schematics?topic=schematics-agentb1-health)
      - [Configuration in Kubernetes](/docs/schematics?topic=schematics-configure-k8s-cluster)
      - [Private registry configuration](/docs/schematics?topic=schematics-agent-registry-overview)
    - For any challenges or questions, see {{site.data.keyword.bpshort}} Agent:
      - [FAQs](/docs/schematics?topic=schematics-faqs-agent)
      - [Troubleshooting guide](/docs/schematics?topic=schematics-agent-crn-not-found)





## October 2023
{: #October-2023}

Review the release notes for October 2023.
{: shortdesc}

### 05 October 2023
{: #schematics-oct0523}
{: release-note}

The {{site.data.keyword.bpshort}} Agent supports private catalog
:   The {{site.data.keyword.bpshort}} Agent `1.0.0-beta2` version supports for [private catalog](/docs/schematics?topic=schematics-agent-about-intro#agentb1-usage).
    - [Agent FAQ](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-min-cluster-conf) about the minimum cluster configuration to run 30 jobs on {{site.data.keyword.bpshort}} agent.

### 04 October 2023
{: #schematics-oct0423}
{: release-note}

Release {{site.data.keyword.bpshort}} infrastructure cost estimator
:   The {{site.data.keyword.bpshort}} [infrastructure cost estimator](/docs/schematics?topic=schematics-cost-estimation) is released. You can now [verify your workspace plan](/docs/schematics?topic=schematics-sch-plan-wks&interface=ui) to view the results of the workspace apply job.

## September 2023
{: #September-2023}

Review the release notes for September 2023.
{: shortdesc}



### 12 September 2023
{: #schematics-sept1723}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.12](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

Release {{site.data.keyword.bpshort}} Agent migration page
:   The {{site.data.keyword.bpshort}} Agent supports agent version migration through tagging mechanism. For more information, see [Updating agent](/docs/schematics?topic=schematics-update-agent-overview#update-agent-ui).

## August 2023
{: #August-2023}

Review the release notes for August 2023.
{: shortdesc}

### 28 August 2023
{: #schematics-aug2823}
{: release-note}

Release {{site.data.keyword.bpshort}} Agent migration page
:   The {{site.data.keyword.bpshort}} Agent supports agent version migration through tagging mechanism. For more information, see [Upgrading agent](/docs/schematics?topic=schematics-update-agent-overview#update-agent-ui).

:   [Announcement of {{site.data.keyword.bpshort}} supporting of Terraform v1.5](https://cloud.ibm.com/status/announcement?component=schematics){: external} from the end of September 2023.

### 23 August 2023
{: #schematics-aug2323}
{: release-note}

:   [Announcement of {{site.data.keyword.bpshort}} deprecation of Terraform v0.x](https://cloud.ibm.com/status/announcement?component=schematics){: external} from the end of September 2023.

## May 2023
{: #may-2023}

Review the release notes for May 2023.
{: shortdesc}

### 22 May 2023
{: #schematics-may222023}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.10](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## April 2023
{: #schematics-apr23}

Review the release notes for April 2023.
{: shortdesc}

### 18 April 2023
{: #schematics-apr1723}
{: release-note}

{{site.data.keyword.bpshort}} documentation realigns the workspace documentation
:   The {{site.data.keyword.bpshort}} documentation realigns and upgrades the workspace documentation pages such as [{{site.data.keyword.bpshort}} workspace](/docs/schematics?topic=schematics-sch-create-wks), and [Managing {{site.data.keyword.bpshort}} resources](/docs/schematics?topic=schematics-multi-region-deployment).

### 13 April 2023
{: #schematics-apr1323}
{: release-note}

{{site.data.keyword.bpshort}} updates the deprecation of Terraform versions
:   The {{site.data.keyword.bpshort}} announces the timeline for the [deprecation of Terraform versions](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-timeline).


### 6 April 2023
{: #schematics-apr623}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.9](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## March 2023
{: #schematics-mar23}

Review the release notes for March 2023.
{: shortdesc}

### 30 March 2023
{: #schematics-mar3023}
{: release-note}

Release configuring Kubernetes cluster for an agent.
:   The {{site.data.keyword.bpshort}} releases documentation on [configuring Kubernetes cluster for an agent](/docs/schematics?topic=schematics-configure-k8s-cluster) on network policies, workspace and action runtime-job, agent sandbox allowlist, agent job-runner configuration, agent runtime configuration for Ansible, and agent runtime configuration for Terraform.

Enhancement of {{site.data.keyword.bpshort}} worker runtime.
:   The {{site.data.keyword.bpshort}} releases documentation on [{{site.data.keyword.bpshort}} worker runtime](/docs/schematics?topic=schematics-sch-utilities) for `runtime-terraform-job`, and `runtime-ansible-job` images.

IAM allowed IP addresses replaced with context-based restrictions.
:   Access to {{site.data.keyword.bpshort}} by using IAM allowed IP addresses are replaced with [context-based restrictions](/docs/schematics?topic=schematics-access-control-cbr).

The `terraform.tfstate` state file with maximum limit is less than 2 MB.
:   The {{site.data.keyword.bpshort}} workspace creation by using `terraform.tfstate` file fails due to the limitation in state file. Documentation includes an [FAQ](/docs/schematics?topic=schematics-workspaces-faq#wks-statefile-limit), [troubleshooting guide](/docs/schematics?topic=schematics-wks-failure#wks-new-fails1), and a note in [schematics workspace new](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-new) --state argument.

### 22 March 2023
{: #schematics-mar2223}
{: release-note}

{{site.data.keyword.bpshort}} Agent beta-1 release.
:   {{site.data.keyword.bpshort}} Agent extends the ability to use {{site.data.keyword.bpshort}} workspace and action jobs to provision, configure, and securely access your infrastructure. See the following content to learn about {{site.data.keyword.bpshort}} Agent beta-1 releases.
    - [Landing page](/docs/schematics) to start your {{site.data.keyword.bpshort}} Agent engagement.
    - [About {{site.data.keyword.bpshort}} Agent](/docs/schematics?topic=schematics-agent-about-intro).
    - {{site.data.keyword.bpshort}} Agent beta-1 is supported through [CLI](/docs/schematics?topic=schematics-schematics-cli-reference&interface=cli#agents-cmd), and [API](/apis/schematics/schematics#create-agent-data).
    - You can manage {{site.data.keyword.bpshort}} Agent beta-1 by
      - [preparing for agent deployment](/docs/schematics?topic=schematics-plan-agent-overview)
      - [deploying](/docs/schematics?topic=schematics-deploy-agent-overview&interface=cli)
      - [displaying](/docs/schematics?topic=schematics-display-agentb1-overview&interface=cli)
      - [deleting](/docs/schematics?topic=schematics-delete-agent-overview&interface=cli)
    - You can also [use an agent assignment policy](/docs/schematics?topic=schematics-policy-manage), and [manage an agent health](/docs/schematics?topic=schematics-agentb1-health&interface=cli).
    - [FAQs](/docs/schematics?topic=schematics-faqs-agent) and [troubleshooting guide](/docs/schematics?topic=schematics-agent-crn-not-found) for any challenges and questions on the agent.

Release {{site.data.keyword.bpshort}} CLI plug-in.
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.8](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).



## February 2023
{: #schematics-feb23}

Review the release notes for February 2023.
{: shortdesc}



### 16 February 2023
{: #schematics-feb2023}
{: release-note}

{{site.data.keyword.bpshort}} allowed IP address for `US`, `EU Central`, and `UK South` region are updated
:   {{site.data.keyword.bpshort}} lists the [`US`, `EU Central`, and `UK South` region](/docs/schematics?topic=schematics-allowed-ipaddresses) allowed IP addresses to support `US`, `EU Central`, and `UK South` region endpoints.

### 7 February 2023
{: #schematics-feb0723}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in.
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.7](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 3 February 2023
{: #schematics-feb0323}
{: release-note}

Enhancement in {{site.data.keyword.bpshort}} to protect its services with context-based restrictions
:   {{site.data.keyword.bpshort}} protects its services with context-based restrictions through network zones and network rules. For more information, see [Protecting {{site.data.keyword.bpshort}} services with context-based restrictions](/docs/schematics?topic=schematics-access-control-cbr).

## January 2023
{: #schematics-jan23}

Review the release notes for January 2023.
{: shortdesc}

### 30 January 2023
{: #schematics-jan3023}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in.
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.6](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).



## December 2022
{: #schematics-dec22}

Review the release notes for December 2022.
{: shortdesc}

### 13 December 2022
{: #schematics-dec1322}
{: release-note}

Release {{site.data.keyword.bpshort}} agents GitHub repository.
:   The agent beta releases [{{site.data.keyword.bpshort}} agents](https://github.com/Cloud-Schematics/schematics-agents/releases){: external} Cloud {{site.data.keyword.bpshort}} GitHub repository.


Release {{site.data.keyword.bpshort}} CLI plug-in.
:   The {{site.data.keyword.bpshort}} [command-line released plug-in v1.12.5](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## November 2022
{: #schematics-nov22}

Review the release notes for November 2022.
{: shortdesc}

### 29 November 2022
{: #schematics-nov2922}
{: release-note}

Enhance {{site.data.keyword.bpshort}} documentation
:   {{site.data.keyword.bpshort}} enhances its documentation with
    - [What is Infrastructure as Code (IaC) regarding {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-infrastructure-as-code)?
    - [Relationship between {{site.data.keyword.bpshort}} offerings](/docs/schematics?topic=schematics-learn-about-schematics#sc-offerings).


### 18 November 2022
{: #schematics-nov1822}
{: release-note}



Release {{site.data.keyword.bpshort}} CLI plug-in.
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.5](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 15 November 2022
{: #schematics-nov1522}
{: release-note}

Release {{site.data.keyword.bpshort}} agents GitHub repository.
:   The agent beta releases [{{site.data.keyword.bpshort}} agents](https://github.com/Cloud-Schematics/schematics-agents/releases){: external} Cloud {{site.data.keyword.bpshort}} GitHub repository with the following fixes:
    - Unknown certificate issues during repository cloning.
    - Display the complete log information, log enhancements.
    - Job status, and other minor bug fixes.

### 03 November 2022
{: #schematics-nov0322}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in.
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.3](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## September 2022
{: #schematics-sept22}

{{site.data.keyword.bpshort}} deprecates `Python v3.6` and upgrades the {{site.data.keyword.bpshort}} Job image to use `Python v3.8` by mid of September 2022. For more information, see [{{site.data.keyword.bpshort}} announcement](https://cloud.ibm.com/status/announcement?component=schematics){: external} tools.
{: deprecated}

Review the release notes for September 2022.
{: shortdesc}

### 21 September 2022
{: #schematics-sept2222}
{: release-note}

The {{site.data.keyword.bpshort}} Job image supports `Python v3.8`
:   The {{site.data.keyword.bpshort}} Job image supports `Python v3.8` from 21 September 2022. For more information, see [{{site.data.keyword.bpshort}} announcement](https://cloud.ibm.com/status/announcement?component=schematics){: external} tools.

## August 2022
{: #schematics-aug22}

Review the release notes for August 2022.
{: shortdesc}

### 16 August 2022
{: #schematics-aug1622}
{: release-note}

{{site.data.keyword.bpshort}} runtime now supports Ansible v2.9.27
:   [{{site.data.keyword.bpshort}} runtime](/docs/schematics?topic=schematics-sch-utilities) supports Ansible v2.9.27 to run your Ansible automation.

### 11 August 2022
{: #schematics-aug1122}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.2](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 04 August 2022
{: #schematics-aug2022}
{: release-note}

{{site.data.keyword.bpshort}} allowed IP address for `US`, `EU Central`, and `UK South` region are updated
:   {{site.data.keyword.bpshort}} lists the [`US`, `EU Central`, and `UK South` region](/docs/schematics?topic=schematics-allowed-ipaddresses) allowed IP addresses to support `US`, `EU Central`, and `UK South` region endpoints.

## July 2022
{: #schematics-july22}

Review the release notes for July 2022.
{: shortdesc}

### 26 July 2022
{: #schematics-jul2622}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.1](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 20 July 2022
{: #schematics-july2022}
{: release-note}

{{site.data.keyword.bpshort}} allowed IP address for `US` region is updated
:   {{site.data.keyword.bpshort}} lists the [`US` region](/docs/schematics?topic=schematics-allowed-ipaddresses) allowed IP addresses to support `us-east` and `us-south` region endpoints.

### 11 July 2022
{: #schematics-july1122}
{: release-note}

{{site.data.keyword.bpshort}} agents beta release in production.
:   {{site.data.keyword.bpshort}} Agent extends the ability to use {{site.data.keyword.bpshort}} workspace and action jobs to provision, configure, and securely access your infrastructure. See the following content to learn about {{site.data.keyword.bpshort}} Agent releases.
    - [Landing page](/docs/schematics) to start your {{site.data.keyword.bpshort}} agents engagement.
    - [About {{site.data.keyword.bpshort}} agents](/docs/schematics?topic=schematics-agent-about-intro).
    - Agents are supported through [CLI](/docs/schematics?topic=schematics-schematics-cli-reference#agents-cmd), [UI](/docs/schematics?topic=schematics-deploy-agent-overview&interface=ui), `APIs` related to [agents](/apis/schematics/schematics#list-agent-data), and [Policy](/apis/schematics/schematics#list-policy).
    - Install [{{site.data.keyword.bpshort}} agents](/docs/schematics?topic=schematics-plan-agent-overview) through UI.
    - [FAQs](/docs/schematics?topic=schematics-faqs-agent) and [troubleshooting guide](/docs/schematics?topic=schematics-agent-crn-not-found) for any challenges and questions on agents.

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.0](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 8 July 2022
{: #schematics-july0822}
{: release-note}



Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.12.3](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).


## June 2022
{: #schematics-june22}

Review the release notes for June 2022.
{: shortdesc}





### 23 June 2022
{: #schematics-june2322}
{: release-note}

Enhanced FAQ documentation
:   {{site.data.keyword.bpshort}} FAQ documentation content is now enhanced by grouping the FAQs based on the {{site.data.keyword.bpshort}} objects, such as,
    - [Actions FAQ](/docs/schematics?topic=schematics-actions-faq)
    - [General FAQ](/docs/schematics?topic=schematics-general-faq)
    - [Workspaces FAQ](/docs/schematics?topic=schematics-workspaces-faq)

### 15 June 2022
{: #schematics-june1522}
{: release-note}

Enhance {{site.data.keyword.bpshort}} getting started section
:   Enhanced {{site.data.keyword.bpshort}} documentation to explain about the [Using open source](/docs/schematics?topic=schematics-schematics-open-projects) tools, and [{{site.data.keyword.bpshort}} use cases](/docs/schematics?topic=schematics-how-it-works)





## May 2022
{: #schematics-may22}

Review the release notes for May 2022.
{: shortdesc}

### 12 May 2022
{: #schematics-may1222}
{: release-note}

Enhance documentation with the security and compliance section
:   Enhanced {{site.data.keyword.bpshort}} documentation with the security and compliance such as [security](/docs/schematics?topic=schematics-security), [compliance](/docs/schematics?topic=schematics-compliance), [Data privacy and governance](/docs/schematics?topic=schematics-data-privacy-and-governance), and [General Data Protection Regulation (GDPR)](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr).

Documentation enhancement
:   Enhanced {{site.data.keyword.bpshort}} documentation to be followed in using {{site.data.keyword.bpshort}} objects [Best practices for securing the {{site.data.keyword.bpshort}} objects](/docs/schematics?topic=schematics-bp-secure-objects).

### 5 May 2022
{: #schematics-may0522}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.10.0](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## April 2022
{: #schematics-apr22}

Review the release notes for April 2022.
{: shortdesc}

### 30 April 2022
{: #schematics-apr3022}
{: release-note}

Support detecting drift
:   The {{site.data.keyword.bpshort}} supports [drift capabilities](/docs/schematics?topic=schematics-drift-note) for {{site.data.keyword.bpshort}} workspace. For more information, see viewing detecting drift through {{site.data.keyword.bpshort}} [UI](/docs/schematics?topic=schematics-drift-note#drift-ui), [CLI](/docs/schematics?topic=schematics-drift-note&interface=cli#drift-ui), or [API](/docs/schematics?topic=schematics-drift-note&interface=api#drift-ui).

Support stopping or terminating the running job
:   The {{site.data.keyword.bpshort}} supports [stopping or terminating the running job](/docs/schematics?topic=schematics-interrupt-job) for {{site.data.keyword.bpshort}} workspace. For more information, see stopping a running job through [UI](/docs/schematics?topic=schematics-interrupt-job#stop-job-ui), [CLI](/docs/schematics?topic=schematics-interrupt-job&interface=cli#stop-job-cli), or [API](/docs/schematics?topic=schematics-interrupt-job&interface=api#stop-job-api).

Support more frequently asked questions (FAQs)
:  The {{site.data.keyword.bpshort}} supports FAQs related to [`drift detection`](/docs/schematics?topic=schematics-workspaces-faq#drift-automatic-faq).

Support enhanced {{site.data.keyword.bpshort}} resource view
:   The {{site.data.keyword.bpshort}} supports the enhanced [{{site.data.keyword.bpshort}} resource view in UI](/docs/schematics?topic=schematics-manage-lifecycle) page.

### 26 April 2022
{: #schematics-apr2622}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.9.0](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 17 April 2022
{: #schematics-apr2722}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.8.1](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 18 April 2022
{: #schematics-apr1822}
{: release-note}

Support array of injectable Terraform blocks in create workspace API
:   The {{site.data.keyword.bpshort}} supports array of injectable Terraform block to inject the parameters with the values to an existing Terraform template to provision through [{{site.data.keyword.bpshort}} create workspace API](/apis/schematics/schematics#create-workspace).

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.9.1](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

### 12 April 2022
{: #schematics-apr3122}
{: release-note}

{{site.data.keyword.bpshort}} command-line supports private {{site.data.keyword.bpshort}} endpoint
:   The {{site.data.keyword.bpshort}} command line [supports a private {{site.data.keyword.bpshort}} endpoint](/docs/schematics?topic=schematics-private-endpoints#private-cse).

Support `.JSON` and `.tfvars` file extension for {{site.data.keyword.bpshort}} plan and apply commands
:   The {{site.data.keyword.bpshort}} command line supports `.JSON` and `.tfvars` file extension in {{site.data.keyword.bpshort}} plan and apply commands.

Enhance resources tabular data view for resources.
:   The {{site.data.keyword.bpshort}} command line lists the provisioned resources from your workspace in a tabular data view output with **Resource**, **Type**, **State**, **Resource group**, **URL**, and **Tags** fields. For example, use [`ibmcloud schematics state list`](/docs/schematics?topic=schematics-schematics-cli-reference#state-list) command to list the resources provisioned in your workspace.

Deprecate and warning message when using `ibmcloud terraform` command.
:   The {{site.data.keyword.bpshort}} `ibmcloud terraform` command usage displays a warning and deprecation message as **`Alias 'terraform' are deprecated. Use schematics or sch in your commands`**.

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.8.0](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases) on 9 April 2022.

## March 2022
{: #schematics-mar22}

Review the release notes for March 2022.
{: shortdesc}


### 31 March 2022
{: #schematics-mar3122}
{: release-note}

Support deleting {{site.data.keyword.bpshort}} data objects
:   The {{site.data.keyword.bpshort}} supports [deleting {{site.data.keyword.bpshort}} data from UI, CLI, and API](/docs/schematics?topic=schematics-delete-schematics-data-intro) for workspace, action, and inventories objects.

Fixes related to {{site.data.keyword.bpshort}} actions and workspace
:   - Now, you can create actions with an [empty resource group](/apis/schematics/schematics#create-action). The empty resource group automatically points to the `Default` resource group.
:   - [List workspace API](/apis/schematics/schematics#list-workspaces) supports `summary` profile type.
:   - [Get an inventory definition](/apis/schematics/schematics#get-inventory) supports `detailed` profile type.

Get job files API supports `plan_json` file type
:   The {{site.data.keyword.bpshort}} supports `plan_json` file type in the [Get job output API](/apis/schematics/schematics#get-job-files).
:   PATCH inventory definition in the inventories API is removed from the documentation.


### 15 March 2022
{: #schematics-mar1522}
{: release-note}

Support `__netrc__` environment values in private Git repository
:   The {{site.data.keyword.bpshort}} supports the latest `__netrc__` environment values to support download the Terraform module templates for private Git repository in [command line](/docs/schematics?topic=schematics-download-modules-pvt-git) and [`APIs`](/apis/schematics/schematics#create-workspace).


### 4 March 2022
{: #schematics-mar422}
{: release-note}

Support `Terraform v1.1` in {{site.data.keyword.bpshort}}
:   The {{site.data.keyword.bpshort}} supports the latest `Terraform version 1.1` in [UI](/docs/schematics?topic=schematics-sch-create-wks&interface=ui#create-wks-ui), [command-line, and [`APIs`](/apis/schematics/schematics#create-workspace).

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.7.3](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases) on 4 March 2022.

## February 2022
{: #schematics-feb22}

Review the release notes for February 2022.
{: shortdesc}

### 16 February 2022
{: #schematics-feb1622}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.7.2](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases) on 16 February 2022.

Supports installer for Linux&trade; arm64 and Mac OS arm64 libraries
:   The {{site.data.keyword.bpshort}} supports command-line installer for [Linux&trade; arm64 and Mac OS arm64 libraries](/docs/schematics?topic=schematics-setup-cli) Operating System.

### 11 February 2022
{: #schematics-feb1122}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.7.1](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases) on 11 February 2022.


## January 2022
{: #schematics-jan22}

Review the release notes for January 2022.
{: shortdesc}

### 31 January 2022
{: #schematics-jan3122}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} [CLI plug-in v1.7.0](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases) released on 18 January 2022.

Supports installer for PowerLinux&trade; and `S/390` Linux&trade;
:   The {{site.data.keyword.bpshort}} supports command-line installer for [PowerLinux&trade; 64-bit and System/390 Linux&trade; 64-bit](/docs/schematics?topic=schematics-setup-cli) Operating System.

## December 2021
{: #schematics-dec21}

Review the release notes for December 2021.
{: shortdesc}

### 30 December 2021
{: #schematics-dec3021}
{: release-note}

Release {{site.data.keyword.bpshort}} CLI plug-in
:   The {{site.data.keyword.bpshort}} releases [CLI plug-in v1.6.2](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases) on 2 December 2021.

## November 2021
{: #schematics-nov21}

Review the release notes for November 2021.
{: shortdesc}

### 30 November 2021
{: #schematics-nov3021}
{: release-note}

Centrally manage access tags for {{site.data.keyword.bpshort}} workspaces in your account
:   To create and associate access tags for the {{site.data.keyword.bpshort}} workspaces in your account, see [Manage access tag in your account](/docs/schematics?topic=schematics-access#access-tag).

Support `WinRM` in user interface
:   {{site.data.keyword.bpshort}} supports [Windows Remote Management (`WinRM`)](/docs/schematics?topic=schematics-action-working&interface=ui) for {{site.data.keyword.bpshort}} actions.

Global catalog settings for {{site.data.keyword.bpshort}} workspaces location
: You can now manage the catalog settings for {{site.data.keyword.bpshort}} resources based on the location. For more information, see [Manage location settings in the catalog](/docs/schematics?topic=schematics-access-ibm-cloud-catalog).

About `compact` download
:   You can download the relevant files from the Git repository for your workspaces. For more information, see [Compact download for {{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-compact-download).

About {{site.data.keyword.bpshort}} Job files
:   You can now download the state-file at every job level, with the current state-file of a workspace by using the existing [Get Job API](/apis/schematics/schematics#get-job-files). For more information, see [Download {{site.data.keyword.bpshort}} Job files](/docs/schematics?topic=schematics-job-download).

ResourceQuery attribute deprecated
:   The ResourceQuery attribute is replaced as [`resource_queries`](/apis/schematics/schematics#list-resource-query) in the API.

## October 2021
{: #schematics-oct21}

Review the release notes for October 2021.
{: shortdesc}

### 22 October 2021
{: #schematics-oct2221}
{: release-note}

Onboarding Terraform templates to private catalog
:   For onboarding multiple Terraform templates into {{site.data.keyword.cloud_notm}} private catalog, see [Onboard bulk Terraform templates to private catalog](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-provider-template#provider-onboard).

Sample templates to deploy into {{site.data.keyword.cloud_notm}}
:   Install [Terraform sample Terraform templates](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-provider-template#sample-templates) to provision different {{site.data.keyword.cloud_notm}} services by using {{site.data.keyword.bpshort}} workspaces.

Support `WinRM` in command line
:   The {{site.data.keyword.bpshort}} supports [Windows Remote Management (`WinRM`)](https://www.ibm.com/docs/en/license-metric-tool/9.2.0) for {{site.data.keyword.bpshort}} actions. Added the `--inventory-connection-type`, `--bastion-credential-json`, and `--credential-json` option value to the [**create**](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-create-action), and [**update**](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-update-action) commands.

The documentation lists the Command-line version change log history
:   The {{site.data.keyword.bpshort}} documentation supports the list of [command-line features, enhancements, and fixes note](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases).

## September 2021
{: #sept30-2021}

Review the release notes for September 2021.
{: shortdesc}

### 30 September 2021
{: #schematics-sept3021}
{: release-note}

Inventory target feature support in {{site.data.keyword.bpshort}} actions API
:   The {{site.data.keyword.bpshort}} supports [Windows Remote Management (`WinRM`)](https://www.ibm.com/docs/en/license-metric-tool/9.2.0) port as `inventory_connection_type` parameter in the [create](/apis/schematics/schematics#create-action) and [update](/apis/schematics/schematics#update-action) action `APIs`.

Bastion host enhancement in {{site.data.keyword.bpshort}} actions API
:   The {{site.data.keyword.bpshort}} enhances the bastion host configuration as an optional parameter in the [create](/apis/schematics/schematics#create-action) and [update](/apis/schematics/schematics#update-action) action `APIs` if the `inventory connection type` is set to `WinRM`.

{{site.data.keyword.bpshort}} actions API enhancement to support bastion host connection with non-root user
:   The {{site.data.keyword.bpshort}} actions API now supports bastion host connection with non-root user and the `ssh` in the [create](/apis/schematics/schematics#create-action) and [update](/apis/schematics/schematics#update-action) action `APIs`.

{{site.data.keyword.bplong_notm}} job queue process
:   For more information about job queue process, see the [running process of the {{site.data.keyword.bpshort}} job queue](/docs/schematics?topic=schematics-job-queue-process) and [FAQ](/docs/schematics?topic=schematics-general-faq#job-queue-faq).

{{site.data.keyword.bpshort}} actions `APIs` enhances the credentials parameter
:   You can now access the inventory username through the credentials parameter in the [create](/apis/schematics/schematics#create-action) and [update](/apis/schematics/schematics#update-action) action `APIs`.

{{site.data.keyword.bpshort}} introduces a compact flag in the workspace create and update API
:   You can now download the `sub directory` from the Git repositories through {{site.data.keyword.bpshort}}. For more information, see [How to download `sub directory` from the Git repositories through {{site.data.keyword.bpshort}}?

Importance of location and URL endpoint in workspace creation
:   [Why do {{site.data.keyword.bpshort}} workspaces create through API fails?

## August 2021
{: #aug-2021}

Review the release notes for August 2021.
{: shortdesc}

### 27 August 2021
{: #schematics-aug2721}
{: release-note}

Workspace update command enhancement
:   The {{site.data.keyword.bplong_notm}} supports pull request flag in the [{{site.data.keyword.bpshort}} workspaces update](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-update) command.

Terraform v1.0 support
:   {{site.data.keyword.bplong_notm}} now supports Terraform v1.0 now. You can now select to run your infrastructure code with Terraform version `0.12` or `0.13` or `0.14`, `0.15`, or `1.0`. Make sure that you use the syntax that is compatible with the Terraform version that you want to use. You can experience a unified console experience across all support platforms, and provides a provider-based sensitivity and sensitive functions. For more information about Terraform v1.0 availability from HashiCorp Language, see [Terraform v1.0 general availability](https://developer.hashicorp.com/terraform/language/v1.1.x/upgrade-guides/1-0).

{{site.data.keyword.bplong_notm}} support job queue logs enhancement
:   For more information about viewing job queue logs, see [Reviewing the {{site.data.keyword.bpshort}} job details](/docs/schematics?topic=schematics-interrupt-job#sch-job-logs).

### 11 August 2021
{: #schematics-aug1121}
{: release-note}

{{site.data.keyword.bplong_notm}} deprecates older version of Terraform
:   The `end of marketing` and `end of support` of deprecating older version of Terraform provider in {{site.data.keyword.bplong_notm}}, see [Deprecating older version of Terraform process in {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-deprecate-tf-version).

## July 2021
{: #july-2021}

Review the release notes for July 2021.
{: shortdesc}

### 30 July 2021
{: #schematics-jul3021}
{: release-note}

{{site.data.keyword.bplong_notm}} deprecates Terraform v0.11
:   {{site.data.keyword.bplong_notm}} deprecates the support of Terraform v0.11 from July 2021. As HashiCorp Configuration Language deprecated Terraform v0.11 in Terraform providers.
Terraform v0.15 support
:   {{site.data.keyword.bplong_notm}} now supports Terraform v0.15 now. You can now select to run your infrastructure code with Terraform version `0.12` or `0.13` or `0.14` or `0.15`. Make sure that you use the syntax that is compatible with the Terraform version that you want to use. Note Terraform v0.15 provides you to access the remote state data sources, cross-compatible between the `Terraform v0.14.x`, and higher version to move between Terraform versions. Also, you can experience a unified console experience across all support platforms, and provides provider-based sensitivity and sensitive functions. For more information about Terraform v0.15 availability from HashiCorp Language, see [Terraform v0.15 general availability](https://www.hashicorp.com/blog/announcing-hashicorp-terraform-0-15-general-availability).
Ansible v2.9.23 API and command-line support
:   Ansible v2.9.23 and Ansible provisioner v2.3.3 are supported in the {{site.data.keyword.bplong_notm}} action.

### 19 July 2021
{: #schematics-jul1921}
{: release-note}

Support parallelism and other environment variables in {{site.data.keyword.bplong_notm}}
:   {{site.data.keyword.bplong_notm}} supports setting a custom value for parallelism. For more information, see [Supporting parallelism and other Terraform environment variables in {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-set-parallelism).

## June 2021
{: #june-2021}

Review the release notes for June 2021.
{: shortdesc}

### 30 June 2021
{: #schematics-jun3021}
{: release-note}

Support `taint` and `untaint` feature enhancement in {{site.data.keyword.bplong_notm}}
:   You can run `ibmcloud schematics state list` command to view the tainted status of your resources. For more information, see [about taint and `untaint` command](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-taint) and see [Time out errors with {{site.data.keyword.bplong_notm}} blog](https://www.ibm.com/think){: external}.

Documentation support to deploy resources in a specific region or across multiple regions
:   For more information, see [Deploying Cloud resources in a specific region or across multiple regions Cloud resources](/docs/schematics?topic=schematics-multi-region-deployment).

Documentation support to create workspace by using {{site.data.keyword.bplong_notm}} resources
:   For more information, see [Setting up Terraform for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-terraform-setup).

One-page view to create workspace by using `UI`, `CLI`, `API`, and `Terraform` switcher documentation
:   For more information about {{site.data.keyword.bplong_notm}} workspaces creation, see [Setting up workspaces](/docs/schematics?topic=schematics-sch-create-wks&interface=ui).

Temporarily {{site.data.keyword.bplong_notm}} workspaces stop activity API is deactivated
:   For more information, see [Stop an apply job](/apis/schematics/schematics#delete-workspace-activity) API.

## May 2021
{: #may-2021}

Review the release notes for May 2021.
{: shortdesc}

### 26 May 2021
{: #schematics-may2621}
{: release-note}

Version constraints support in {{site.data.keyword.bplong_notm}}
:   Specifying version constraints for Terraform and Ansible. For more information, see [specifying version constraints in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-version-constraints).

Troubleshooting guide support
:   For more information about the debugging {{site.data.keyword.bpshort}} apply errors, see [Why do timeout failures result in tainted Cloud resources>](/docs/schematics?topic=schematics-server-errors) [Why am I getting 5xx HTTP errors?]/docs/schematics?topic=schematics-server-errors), [Why can't {{site.data.keyword.bpshort}} find the resource group?](/docs/schematics?topic=schematics-rg-not-found), and [How to find the root cause of why {{site.data.keyword.bpshort}} apply is failing?](/docs/schematics?topic=schematics-nullresource-errors)

{{site.data.keyword.bpshort}} supports sample solutions
:   Sample solutions by using Terraform templates and modules to set up the infrastructure. For more information, see [Sample solutions for {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-create-tf-config#sol-overview).

## April 2021
{: #april-2021}

Review the release notes for April 2021.
{: shortdesc}

### 14 April 2021
{: #schematics-apri1421}
{: release-note}

Ansible support in {{site.data.keyword.bplong_notm}} is now generally available
:   Use {{site.data.keyword.bpshort}} actions to run your `Ansible playbooks` in {{site.data.keyword.cloud_notm}}, and automate the configuration, operation, and management of cloud resources, or deploy multitiered app workloads. To get started, see the [{{site.data.keyword.bpshort}} landing page](/docs/schematics?topic=schematics-getting-started), try out one of the [IBM-provided `Ansible playbooks`](/docs/schematics?topic=schematics-sample_actiontemplates) or learn more about how {{site.data.keyword.bpshort}} integrates Ansible in [About {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-how-it-works#how-to-actions).

## March 2021
{: #march-2021}

Review the release notes for March 2021.
{: shortdesc}

### 29 March 2021
{: #schematics-mar1421}
{: release-note}

Terraform v0.14 support
:   {{site.data.keyword.bplong_notm}} now supports Terraform v0.14 now. You can now select to run your infrastructure code with Terraform version `0.11` or `0.12` or `0.13` or `0.14`. Make sure that you use the syntax that is compatible with the Terraform version that you want to use. `Terraform v0.14` introduced new sensitive attribute in the variable metadata configuration. {{site.data.keyword.bpshort}} do not detect this sensitive attribute. Users must continue to use the sensitive checkbox in the {{site.data.keyword.bplong_notm}} console, and use secure flag in the API payload. {{site.data.keyword.bpshort}} already supports masking the sensitive updated values. `Terraform v0.14` introduced a lock file for versions with the name `.terraform.lock.hcl`. This file is created during `terraform init`. If you use `.terraform.lock.hcl` file in the Terraform commands, the versions that are stored in `.terraform.lock.hcl` file are used. {{site.data.keyword.bpshort}} doesn't support this feature. {{site.data.keyword.bpshort}} do not store this file for subsequent actions.

## February 2021
{: #feb-2021}

Review the release notes for February 2021.
{: shortdesc}

### 25 February 2021
{: #schematics-feb2521}
{: release-note}

{{site.data.keyword.bpshort}} supports the ability to store the user-defined file
:   {{site.data.keyword.bplong_notm}} supports the ability to store the user-defined file for running the subsequent Terraform commands. For more information, see [store user-defined files in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-general-faq#persist-file).

Allowed file extensions in {{site.data.keyword.bpshort}}
:   Allowed and blocked file extensions support during cloning. For more information, see [allowed and blocked file extensions](/docs/schematics?topic=schematics-general-faq#clone-file-extension).

{{site.data.keyword.bpshort}} CLI plug-in and commands support in CLI documentation
:   {{site.data.keyword.bplong_notm}} [CLI plug-in to install](/docs/cli?topic=cli-install-ibmcloud-cli#ibmcloud-cli-installer), and [list the command-line commands](/docs/cli?topic=cli-ibmcloud_commands_settings#ibmcloud_plugin_list) in the CLI documentation.

### 12 February 2021
{: #schematics-feb1221}
{: release-note}

Ansible open beta release
:   {{site.data.keyword.bplong_notm}} supports and releases Ansible open beta version for the IBMers and clients. For more information, see [about Ansible](/docs/schematics?topic=schematics-getting-started-ansible), watch a [video about Ansible](https://www.youtube.com/watch?v=fHO1X93e4WA), and see [{{site.data.keyword.cloud_notm}} Terraform provider updates and Ansible actions in {{site.data.keyword.bpshort}}](https://www.ibm.com/new) blog.

## January 2021
{: #jan-2021}

Review the release notes for January 2021.
{: shortdesc}

### 29 January 2021
{: #schematics-jan2921}
{: release-note}

Virtual Private Endpoint Gateways support
:   {{site.data.keyword.bplong_notm}} supports Virtual Private Endpoint Gateways for secure connection. For more information, see [Virtual private endpoint gateways for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-private-endpoints#endpoint-setup).

### 20 January 2021
{: #schematics-jan2021}
{: release-note}

Terraform commands API support
:   {{site.data.keyword.bplong_notm}} supports Terraform commands API. For more information, see [Commands API](/apis/schematics/schematics).

Terraform commands command-line support
:   {{site.data.keyword.bplong_notm}} supports Terraform command-line commands. For more information, see [Terraform command-line commands](/docs/schematics?topic=schematics-schematics-cli-reference#tf-cmds).

Command-line commands
:   {{site.data.keyword.bplong_notm}} supports command-line workspace and state commands such as [import](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-import), [show](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-show), [state move](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-wks_statemv), [state remove](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-wks_staterm), [taint](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-taint), and [`untaint`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-untaint).

### 7 January 2021
{: #schematics-jan0721}
{: release-note}

Multiple SDK support
:   {{site.data.keyword.bplong_notm}} supports `Java`, `Node`, `Python`, and `Go` SDK for the `APIs`. For more information, see [{{site.data.keyword.bpshort}} API documentation](/apis/schematics/schematics?code=go).

## December 2020
{: #dec-2020}

Review the release notes for December 2020.
{: shortdesc}

### 9 December 2020
{: #schematics-dec92020}
{: release-note}

Ansible beta release
:   {{site.data.keyword.bplong_notm}} supports and releases Ansible beta version for the IBMers. For more information, see [about Ansible](/docs/schematics?topic=schematics-getting-started-ansible) and watch a [video about Ansible](https://www.youtube.com/watch?v=fHO1X93e4WA).

Beta
:   The open beta release of Ansible support is now available in {{site.data.keyword.bplong_notm}} to IBM users. Contact your {{site.data.keyword.bplong_notm}} Technical Offering Manager [`Carl Swanson`](mailto:swansoca@us.ibm.com), if you are interested in getting early access to this beta offering.

## November 2020
{: #nov-2020}

Review the release notes for November 2020.
{: shortdesc}

### 25 November 2020
{: #schematics-dec252020}
{: release-note}

Terraform v0.13 support
:   {{site.data.keyword.bplong_notm}} now supports Terraform v0.13. You can now choose to run your infrastructure code with Terraform version `0.11` or `0.12` or `0.13`. With Terraform version 0.13, the syntax for configuration files changed. Make sure that you use the syntax that is compatible with the Terraform version that you want to use.

## October 2020
{: #oct-2020}

Review the release notes for October 2020.
{: shortdesc}

### 16 October 2020
{: #schematics-oct162020}
{: release-note}

Monitoring
:   {{site.data.keyword.bplong_notm}} now supports monitoring {{site.data.keyword.bpshort}} services by using {{site.data.keyword.cloud_notm}} Monitoring. For more information about the monitoring {{site.data.keyword.bpshort}} workspaces, see [Monitoring {{site.data.keyword.bpshort}} instances](/docs/schematics?topic=schematics-monitoring).

Files and resources for your workspace actions
:   {{site.data.keyword.bplong_notm}} now performs the vulnerability check of the files and resources that are added for the first time to your repository.

Creating a deployment to {{site.data.keyword.bplong_notm}} link
:   {{site.data.keyword.bplong_notm}} now supports an efficient way to share your Git repository so that other people can experiment to create workspace by using {{site.data.keyword.bpshort}} without affecting your original code. For more information about deployment to {{site.data.keyword.cloud_notm}}, see [create deploy to {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-wks-state&interface=ui#sch-create-deploy-to-schematics).

## September 2020
{: #sept-2020}

Review the release notes for September 2020.
{: shortdesc}

### 11 September 2020
{: #schematics-sept112020}
{: release-note}

`Bitbucket` supports private repository
:   {{site.data.keyword.bplong_notm}} supports a private bit bucket repository as a template repository source. All that you need to use the URL in this format `https://bitbucket.org/<your_user_name>/<repo_name>/src/<branch_name>/<folder_name>` and for the URL with branch you need to use in this format `https://bitbucket.org/<your_user_name>/<repo_name>/src/<branch_name>`. If the workspace name is different from your username, then you need to provide the workspace name in this format. `https://<username>@bitbucket.org/<workspace_name>/tf_cloudless_sleepy/src/master`.

Support to override the default variable
:   {{site.data.keyword.bplong_notm}} now supports to override the Terraform default variable store value. For more information about configuring to override the variable, see [workspace update](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-update).

## August 2020
{: #aug-2020}

Review the release notes for August 2020.
{: shortdesc}

### 14 August 2020
{: #schematics-aug142020}
{: release-note}

Support for multiple Terraform providers
:   {{site.data.keyword.bplong_notm}} now supports multiple Terraform provider versions. You need to add the the Terraform provider block with the provider version. By default the provider runs current version `1.21.0`, and previous four versions such as `1.20.1`, `1.20.0`, `1.19.0`, `1.18.0` are supported. For more information about the provider configuration, see [Multiple Terraform Provider](/docs/schematics?topic=schematics-workspaces-faq#provider-versions).

Time out set for local-exec and remote-exec users
:   If you run local-exec or remote-exec users, make sure that the execution completes within 30 minutes. Otherwise, execution times out automatically.

`Bitbucket` is used as a template repository source
:   {{site.data.keyword.bplong_notm}} supports a public bit bucket repository as a template repository source. Private bit bucket repository needs a workaround. Download the files from the repository then you need to `tar` the files and upload in the {{site.data.keyword.bplong_notm}} workspace.

## July 2020
{: #jul-2020}

Review the release notes for July 2020.
{: shortdesc}

### 9 July 2020
{: #schematics-jul92020}
{: release-note}

Stop apply support
:   {{site.data.keyword.bplong_notm}} now supports stopping a {{site.data.keyword.bpshort}} apply action that currently runs against your workspace from the console and the API. For more information, see [Managing resource lifecycles](/docs/schematics?topic=schematics-manage-lifecycle) or use the [DELETE /v1/workspaces/{id}/actions/{action_id}](/apis/schematics/schematics#delete-action) API.

New {{site.data.keyword.bpshort}} locations
:   You can now create {{site.data.keyword.bpshort}} workspaces in the Frankfurt or London location by using the location selector from the {{site.data.keyword.bpshort}} console or targeting the matching {{site.data.keyword.cloud_notm}} region through CLI. For more information, see [Locations and service endpoints](/docs/schematics?topic=schematics-locations) and [Where is your data stored?](/docs/schematics?topic=schematics-secure-data#pi-location)

## June 2020
{: #jun-2020}

Review the release notes for June 2020.
{: shortdesc}

### 26 June 2020
{: #schematics-jun262020}
{: release-note}

Ansible provisioner support
:   You can now use the Ansible provisioner with {{site.data.keyword.bplong_notm}} to deploy software on Cloud resources or perform actions against your resources, such as shutting down a virtual server instance. For more information about how to use the Ansible provisioner, see [Discover the VPC configuration for application deployment](https://developer.ibm.com/articles/secure-vpc-access-with-a-bastion-host-and-terraform/).

### 25 June 2020
{: #schematics-jun252020}
{: release-note}

Version 1.8.0 of the {{site.data.keyword.cloud_notm}} Provider plug-in available
:   The {{site.data.keyword.terraform-provider_full_notm}} version 1.8.0 is now enabled in {{site.data.keyword.bplong_notm}}. For more information about the version, see the [release notes](https://github.com/IBM-Cloud/terraform-provider-ibm/releases/tag/v1.8.0){: external}. For an overview of supported Cloud resources and data sources, see the [{{site.data.keyword.cloud_notm}} Provider plug-in reference](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-getting-started#provider-resources-datasource-list).

### 22 June 2020
{: #schematics-jun222020}
{: release-note}

Upload Terraform templates as `TAR` files
:   You can now provide your Terraform template by uploading a tap archive file from your local system. This feature is supported from the command-line or API. For more information, see the [`ibmcloud schematics workspace upload`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-upload) command or [`PUT /v1/workspaces/{id}/templates/{template_id}/template_repo_upload`](/apis/schematics/schematics#template-repo-upload) API.

## May 2020
{: #may-2020}

Review the release notes for May 2020.
{: shortdesc}

### 8 May 2020
{: #schematics-may82020}
{: release-note}

New EU API endpoint
:   You can now choose to create your {{site.data.keyword.bpshort}} workspaces in the US or Europe. Depending on the location that you choose, your {{site.data.keyword.bpshort}} actions run in either the US (`us-south` or `us-east`) or in Europe (`eu-de` or `eu-gb`). The location that you choose for your workspace is independent from the location where you want to provision your resources. For more information, see [Locations and service endpoints](/docs/schematics?topic=schematics-locations).

## April 2020
{: #april-2020}

Review the release notes for April 2020.
{: shortdesc}

### 17 April 2020
{: #schematics-apr172020}
{: release-note}

Terraform v0.12 support
:   You can now choose to run your infrastructure code with Terraform version 0.11 or 0.12. With Terraform version 0.12, the syntax for configuration files changed. Make sure that you use the syntax that is compatible with the Terraform version that you want to use. To migrate your Terraform configuration files from version 0.11 to version 0.12, see [Migrating your Terraform configuration files from version 0.11 to version 0.12](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-migration-versioncontrol).

New workspace creation flow
:   The workspace creation flow is now [a two-step process](/docs/schematics?topic=schematics-sch-create-wks&interface=ui#create-wks-ui). First, you create the workspace without connecting it to a GitHub or GitLab repository. Then, you add the details of your GitHub or GitLab repository, retrieve input variables, and allow {{site.data.keyword.bpshort}} scan your Terraform configuration files for syntax errors. With the change of the workspace creation flow, [new workspace states](/docs/schematics?topic=schematics-wks-state#states-overview) are introduced as well.
