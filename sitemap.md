---

copyright:
  years: 2017, 2026
lastupdated: "2026-11-10"

keywords: schematics, ibm cloud schematics, site map, schematics documentation
subcollection: schematics

---

{{site.data.keyword.attribute-definition-list}}

# Browsing the {{site.data.keyword.bplong_notm}} documentation site map
{: #sitemap}

Browse the site map of the {{site.data.keyword.bplong_notm}} documentation to quickly find topics about workspaces, actions, agents, blueprints, and troubleshooting.
{: shortdesc}





## Getting started with {{site.data.keyword.bplong_notm}}
{: #sitemap_getting_started_with_}


[Getting started with {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-getting-started#getting-started)


## What is {{site.data.keyword.bplong_notm}} and how does it work?
{: #sitemap_what_is_and_how_does_it_work}


[What is {{site.data.keyword.bplong_notm}} and how does it work?](/docs/schematics?topic=schematics-learn-about-schematics#learn-about-schematics)

* [IaC automation as-a-service](/docs/schematics?topic=schematics-learn-about-schematics#sc-IaCaas)

* [{{site.data.keyword.bpshort}} IaC offerings](/docs/schematics?topic=schematics-learn-about-schematics#sc-offerings)

    * [{{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-learn-about-schematics#sch-workspaces)

    * [{{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-learn-about-schematics#sc-about-actions)

    * [{{site.data.keyword.bpshort}} agents](/docs/schematics?topic=schematics-learn-about-schematics#sc-agents)

* [Benefits of using Schematics](/docs/schematics?topic=schematics-learn-about-schematics#sc-benefits)


## What is Infrastructure as Code in {{site.data.keyword.bpshort}}?
{: #sitemap_what_is_infrastructure_as_code_in_}


[What is Infrastructure as Code in {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-infrastructure-as-code#infrastructure-as-code)

* [Benefits of Infrastructure as Code](/docs/schematics?topic=schematics-infrastructure-as-code#iac-benefits)

* [Best Practices](/docs/schematics?topic=schematics-infrastructure-as-code#iac-best-practices)

    * [Codifying everything in IaC](/docs/schematics?topic=schematics-infrastructure-as-code#iac-bp-codify)

    * [Minimize documentation](/docs/schematics?topic=schematics-infrastructure-as-code#iac-bp-docs)

    * [Testing](/docs/schematics?topic=schematics-infrastructure-as-code#iac-bp-testings)

    * [Modular Infrastructure](/docs/schematics?topic=schematics-infrastructure-as-code#iac-bp-modularity)

    * [Leveraging Terraform IBM Modules](/docs/schematics?topic=schematics-infrastructure-as-code#iac-tim-modules)

    * [Declarative versus imperative approaches to IaC](/docs/schematics?topic=schematics-infrastructure-as-code#iac-declarative)

    * [Declarative Terraform and lifecycle management](/docs/schematics?topic=schematics-infrastructure-as-code#iac-declarative-lifecycle)

    * [`Idempotence`](/docs/schematics?topic=schematics-infrastructure-as-code#iac-idempotence)

    * [Immutable](/docs/schematics?topic=schematics-infrastructure-as-code#iac-immutability)

* [Next steps](/docs/schematics?topic=schematics-infrastructure-as-code#iac-nextsteps)


## Choosing an Infrastructure as Code tool in {{site.data.keyword.bpshort}}
{: #sitemap_choosing_an_infrastructure_as_code_tool_in_}


[Choosing an Infrastructure as Code tool in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-schematics-open-projects#schematics-open-projects)

* [What is Provisioning?](/docs/schematics?topic=schematics-schematics-open-projects#sc-iac-provisioning)

* [What is Configuration Management?](/docs/schematics?topic=schematics-schematics-open-projects#sc-iac-cm)

* [How to choose your IaC tool](/docs/schematics?topic=schematics-schematics-open-projects#sc-iac-choosing)

    * [Understanding {{site.data.keyword.bpshort}} features and IaC tools](/docs/schematics?topic=schematics-schematics-open-projects#sc-iac-mapping)

* [Next steps](/docs/schematics?topic=schematics-schematics-open-projects#nextsteps-technologies)


## Understanding {{site.data.keyword.bpshort}} use cases for {{site.data.keyword.cloud_notm}} automation
{: #sitemap_understanding_use_cases_for_automation}


[Understanding {{site.data.keyword.bpshort}} use cases for {{site.data.keyword.cloud_notm}} automation](/docs/schematics?topic=schematics-how-it-works#how-it-works)

* [Infrastructure deployment with {{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-how-it-works#how-to-workspaces)

* [Configuration management with {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-how-it-works#how-to-actions)

* [Software deployments with IBM-provided templates](/docs/schematics?topic=schematics-how-it-works#how-to-software)


## Understanding {{site.data.keyword.bpshort}} architecture and workload isolation
{: #sitemap_understanding_architecture_and_workload_isolation}


[Understanding {{site.data.keyword.bpshort}} architecture and workload isolation](/docs/schematics?topic=schematics-compute-isolation#compute-isolation)

* [Architectural flow](/docs/schematics?topic=schematics-compute-isolation#basic-architecture)

* [Workload isolation](/docs/schematics?topic=schematics-compute-isolation#workload-isolation)

    * [How are API requests to the service isolated from other API requests?](/docs/schematics?topic=schematics-compute-isolation#workload-api-isolation)

    * [How is the information in {{site.data.keyword.cloudant}} and {{site.data.keyword.cos_full_notm}} isolated from other tenant data?](/docs/schematics?topic=schematics-compute-isolation#workload-info-isolation)

    * [How are cloud resources isolated from other tenants?](/docs/schematics?topic=schematics-compute-isolation#workload-tenant-isolation)


## Best practices for securing the {{site.data.keyword.bpshort}} objects
{: #sitemap_best_practices_for_securing_the_objects}


[Best practices for securing the {{site.data.keyword.bpshort}} objects](/docs/schematics?topic=schematics-bp-secure-objects#bp-secure-objects)

* [Best practices for creating Terraform Templates or modules in Git repositories](/docs/schematics?topic=schematics-bp-secure-objects#bp-secure-repo)

    * [What are the best practices that you must follow in developing the Terraform templates and publishing the same in the Git repositories?](/docs/schematics?topic=schematics-bp-secure-objects#bp-template-strategy)

    * [Can you create `tfvars` files with the {{site.data.keyword.cloud}} provider templates?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-tfvars)

    * [How can the Terraform developers ensure that the sensitive data is not leaked in the log files?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-leak)

* [Best practices of managing {{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-bp-secure-objects#bp-workspaces)

    * [What are the best practices that you must follow in creating a workspace for the Terraform template?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-wks)

    * [How can you ensure that the sensitive data used by the Terraform automation do not leak in the logs or outputs?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-leak-log)

    * [How can you protect the access to workspaces and its data?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-wks-data)

    * [How does {{site.data.keyword.bpshort}} protect the workspace data through Terraform state file, or log files?](/docs/schematics?topic=schematics-bp-secure-objects#bp-protect-data)

* [Best practices of managing {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-bp-secure-objects#bp-actions)

    * [What are the best practices that you must follow in creating an action for the Ansible template?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-ansible)

    * [How can you protect the access to actions and its data?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-action-data)

    * [How does {{site.data.keyword.bpshort}} protect the action data through input credentials state file, or log files?](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-protect)

* [Protecting data of {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-bp-secure-objects#bp-protect)

    * [Access protection by using Identity and Access Management](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-iam)

    * [Non-repudiation by using Activity tracker](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-atracker)

    * [Data protection by using KMS](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-data-protection)

* [Next steps](/docs/schematics?topic=schematics-bp-secure-objects#bp-security-next-steps)


## Release notes and updates for {{site.data.keyword.bplong_notm}}
{: #sitemap_release_notes_and_updates_for_}


[Release notes and updates for {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-schematics-relnotes#schematics-relnotes)

* [August 2026](/docs/schematics?topic=schematics-schematics-relnotes#August-2026)

    * Review the release notes for August 2026.

    * [26 August 2026](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug2626)

        * Release {{site.data.keyword.bpshort}} Agents version

* [July 2026](/docs/schematics?topic=schematics-schematics-relnotes#July-2026)

    * Review the release notes for July 2026.

    * [24 July 2026](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jul2426)

        * Release {{site.data.keyword.bpshort}} Agents version

* [March 2026](/docs/schematics?topic=schematics-schematics-relnotes#March-2026)

    * Review the release notes for March 2026.

    * [20 March 2026](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar2026)

        * Hyper Protect Crypto Services (HPCS) integration deprecated

        * Migration to Key Protect recommended

    * [05 March 2026](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar0526)

        * Release {{site.data.keyword.bpshort}} Agents version

* [December 2025](/docs/schematics?topic=schematics-schematics-relnotes#December-2025)

    * Review the release notes for December 2025.

    * [15 December 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec1525)

        * Release {{site.data.keyword.bpshort}} Agents version

* [November 2025](/docs/schematics?topic=schematics-schematics-relnotes#November-2025)

    * Review the release notes for November 2025.

    * [05 November 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov0525)

        * Upcoming Terraform version updates in {{site.data.keyword.bpshort}}

* [October 2025](/docs/schematics?topic=schematics-schematics-relnotes#October-2025)

    * Review the release notes for October 2025.

    * [27 October 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct2725)

        * Enhanced Ansible management in {{site.data.keyword.bpshort}} Action

        * Secure credential and variable management

        * Inventory management

        * Release {{site.data.keyword.bpshort}} CLI plug-in to manage multihost credentials and variables during the creation and update of inventories.

* [September 2025](/docs/schematics?topic=schematics-schematics-relnotes#September-2025)

    * Review the release notes for September 2025.

    * [23 September 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept2325)

        * Additional IP addresses for {{site.data.keyword.bpshort}} Dallas (us-south) region from 23 October 2025

        * Agent deployment in `ca-mon` cluster

    * [17 September 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept1725)

        * Integrating {{site.data.keyword.secrets-manager_short}} in {{site.data.keyword.bpshort}}

    * [12 September 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept1225)

        * Additional IP addresses for {{site.data.keyword.bpshort}} Washington DC (us-east) region from 9th October 2025

* [August 2025](/docs/schematics?topic=schematics-schematics-relnotes#August-2025)

    * Review the release notes for August 2025.

    * [25 August 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug2525)

        * Additional IP addresses for {{site.data.keyword.bpshort}} London (`eu-gb`) and Frankfurt (`eu-de`) region

    * [4 August 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug0425)

        * New {{site.data.keyword.bpshort}} locations

        * Logging and monitoring in Montreal region

        * Release {{site.data.keyword.bpshort}} Agents version

    * [1 August 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug0125)

        * Release {{site.data.keyword.bpshort}} CLI plug-in to update the metadata for subnamespaces and subcommands.

* [July 2025](/docs/schematics?topic=schematics-schematics-relnotes#July-2025)

    * Review the release notes for July 2025.

    * [31 July 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jul3125)

        * Release {{site.data.keyword.bpshort}} CLI plug-in to support Montreal endpoints

    * [29 July 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jul2925)

        * {{site.data.keyword.bpshort}} support `Terraform_v1.11.2` and `Terraform_v1.12.4`

* [June 2025](/docs/schematics?topic=schematics-schematics-relnotes#June-2025)

    * Review the release notes for June 2025.

    * [12 June 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-june1225)

        * Added an endpoint FAQ

* [April 2025](/docs/schematics?topic=schematics-schematics-relnotes#April-2025)

    * Review the release notes for April 2025.

    * [25 April 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr2525)

        * `Terraform_v1.10.5` support in {{site.data.keyword.bpshort}}

        * Release {{site.data.keyword.bpshort}} Agents version

    * [08 April 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr0825)

        * New {{site.data.keyword.bpshort}} locations

        * Logging and monitoring in Toronto region

    * [07 April 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr0725)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [February 2025](/docs/schematics?topic=schematics-schematics-relnotes#February-2025)

    * Review the release notes for February 2025.

    * [28 February 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb2025)

        * Release {{site.data.keyword.bpshort}} Agents version

* [January 2025](/docs/schematics?topic=schematics-schematics-relnotes#January-2025)

    * Review the release notes for January 2025.

    * [20 January 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan2025)

        * {{site.data.keyword.bpshort}} releases Open reference picker in Git repository URL

    * [10 January 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan1025)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [08 January 2025](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan0825)

        * Update workspace feature upgrade

        * {{site.data.keyword.bpshort}} enhances the destory feature

        * {{site.data.keyword.bpshort}} get command supports encryption status

* [December 2024](/docs/schematics?topic=schematics-schematics-relnotes#December-2024)

    * Review the release notes for December 2024.

    * [18 December 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec1424)

        * {{site.data.keyword.bpshort}} supports region-based access

* [November 2024](/docs/schematics?topic=schematics-schematics-relnotes#November-2024)

    * Review the release notes for November 2024.

    * [14 November 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov1424)

        * {{site.data.keyword.bpshort}} in Platform automation UI

* [October 2024](/docs/schematics?topic=schematics-schematics-relnotes#October-2024)

    * Review the release notes for October 2024.

    * [30 October 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct3024)

        * Release {{site.data.keyword.bpshort}} Agents version

    * [24 October 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct2424)

        * New {{site.data.keyword.cloudaccesstrailshort}} topic

        * Added logging topic

        * New {{site.data.keyword.monitoringshort}} metrics topic

* [September 2024](/docs/schematics?topic=schematics-schematics-relnotes#September-2024)

    * Review the release notes for September 2024.

    * [23 September 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept2324)

        * Release {{site.data.keyword.bpshort}} Agents version

* [August 2024](/docs/schematics?topic=schematics-schematics-relnotes#August-2024)

    * Review the release notes for August 2024.

    * [21 August 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug2124)

        * `Terraform_v1.7.5`, `Terraform_v1.8.5`, and `Terraform_v1.9.2` support in {{site.data.keyword.bpshort}}

* [July 2024](/docs/schematics?topic=schematics-schematics-relnotes#July-2024)

    * Review the release notes for July 2024.

    * [23 July 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-july2324)

        * Release {{site.data.keyword.bpshort}} Agents version

    * [8 July 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-july0824)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [3 July 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-july0324)

        * Update the {{site.data.keyword.bpshort}} Terraform version release plan

* [June 2024](/docs/schematics?topic=schematics-schematics-relnotes#June-2024)

    * Review the release notes for June 2024.

    * [11 June 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-june1124)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [05 June 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-june0524)

        * Terraform_v1.6.6 support in {{site.data.keyword.bpshort}}

* [May 2024](/docs/schematics?topic=schematics-schematics-relnotes#May-2024)

    * Review the release notes for May 2024.

    * [31 May 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may3124)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [16 May 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may1624)

        * Enhanced FAQ documentation

* [April 2024](/docs/schematics?topic=schematics-schematics-relnotes#April-2024)

    * Review the release notes for April 2024.

    * [19 April 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr1924)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [17 April 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr1724)

        * Announcement of {{site.data.keyword.bpshort}} deprecation of Terraform version

* [March 2024](/docs/schematics?topic=schematics-schematics-relnotes#March-2024)

    * Review the release notes for March 2024.

    * [25 March 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar2524)

        * {{site.data.keyword.bpshort}} Agents support {{site.data.keyword.redhat_openshift_notm}} {{site.data.keyword.containershort_notm}}

        * Release {{site.data.keyword.bpshort}} Agents version

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [08 March 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar0824)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [February 2024](/docs/schematics?topic=schematics-schematics-relnotes#February-2024)

    * Review the release notes for February 2024.

    * [28 February 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb2824)

        * Deprecate creation of workspace by using the {{site.data.keyword.terraform-provider_full_notm}} `v1.2` and `v1.3`

    * [14 February 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb1424)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [07 February 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb0724)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [January 2024](/docs/schematics?topic=schematics-schematics-relnotes#January-2024)

    * Review the release notes for January 2024.

    * [24 January 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan2424)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [18 January 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan1824)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [10 January 2024](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan1024)

        * {{site.data.keyword.bpshort}} support for agent is generally available (GA) with full production support.

* [October 2023](/docs/schematics?topic=schematics-schematics-relnotes#October-2023)

    * Review the release notes for October 2023.

    * [05 October 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct0523)

        * The {{site.data.keyword.bpshort}} Agent supports private catalog

    * [04 October 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct0423)

        * Release {{site.data.keyword.bpshort}} infrastructure cost estimator

* [September 2023](/docs/schematics?topic=schematics-schematics-relnotes#September-2023)

    * Review the release notes for September 2023.

    * [12 September 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept1723)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

        * Release {{site.data.keyword.bpshort}} Agent migration page

* [August 2023](/docs/schematics?topic=schematics-schematics-relnotes#August-2023)

    * Review the release notes for August 2023.

    * [28 August 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug2823)

        * Release {{site.data.keyword.bpshort}} Agent migration page

    * [23 August 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug2323)

* [May 2023](/docs/schematics?topic=schematics-schematics-relnotes#may-2023)

    * Review the release notes for May 2023.

    * [22 May 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may222023)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [April 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr23)

    * Review the release notes for April 2023.

    * [18 April 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr1723)

        * {{site.data.keyword.bpshort}} documentation realigns the workspace documentation

    * [13 April 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr1323)

        * {{site.data.keyword.bpshort}} updates the deprecation of Terraform versions

    * [6 April 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr623)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [March 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar23)

    * Review the release notes for March 2023.

    * [30 March 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar3023)

        * Release configuring Kubernetes cluster for an agent.

        * Enhancement of {{site.data.keyword.bpshort}} worker runtime.

        * IAM allowed IP addresses replaced with context-based restrictions.

        * The `terraform.tfstate` state file with maximum limit is less than 2 MB.

    * [22 March 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar2223)

        * {{site.data.keyword.bpshort}} Agent beta-1 release.

        * Release {{site.data.keyword.bpshort}} CLI plug-in.

* [February 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb23)

    * Review the release notes for February 2023.

    * [16 February 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb2023)

        * {{site.data.keyword.bpshort}} allowed IP address for `US`, `EU Central`, and `UK South` region are updated

    * [7 February 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb0723)

        * Release {{site.data.keyword.bpshort}} CLI plug-in.

    * [3 February 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb0323)

        * Enhancement in {{site.data.keyword.bpshort}} to protect its services with context-based restrictions

* [January 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan23)

    * Review the release notes for January 2023.

    * [30 January 2023](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan3023)

        * Release {{site.data.keyword.bpshort}} CLI plug-in.

* [December 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec22)

    * Review the release notes for December 2022.

    * [13 December 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec1322)

        * Release {{site.data.keyword.bpshort}} agents GitHub repository.

        * Release {{site.data.keyword.bpshort}} CLI plug-in.

* [November 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov22)

    * Review the release notes for November 2022.

    * [29 November 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov2922)

        * Enhance {{site.data.keyword.bpshort}} documentation

    * [18 November 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov1822)

        * Release {{site.data.keyword.bpshort}} CLI plug-in.

    * [15 November 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov1522)

        * Release {{site.data.keyword.bpshort}} agents GitHub repository.

    * [03 November 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov0322)

        * Release {{site.data.keyword.bpshort}} CLI plug-in.

* [September 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept22)

    * {{site.data.keyword.bpshort}} deprecates `Python v3.6` and upgrades the {{site.data.keyword.bpshort}} Job image to use `Python v3.8` by mid of September 2022. For more information, see [{{site.data.keyword.bpshort}} announcement](https://cloud.ibm.com/status/announcement?component=schematics){: external} tools.

    * Review the release notes for September 2022.

    * [21 September 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept2222)

        * The {{site.data.keyword.bpshort}} Job image supports `Python v3.8`

* [August 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug22)

    * Review the release notes for August 2022.

    * [16 August 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug1622)

        * {{site.data.keyword.bpshort}} runtime now supports Ansible v2.9.27

    * [11 August 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug1122)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [04 August 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug2022)

        * {{site.data.keyword.bpshort}} allowed IP address for `US`, `EU Central`, and `UK South` region are updated

* [July 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-july22)

    * Review the release notes for July 2022.

    * [26 July 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jul2622)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [20 July 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-july2022)

        * {{site.data.keyword.bpshort}} allowed IP address for `US` region is updated

    * [11 July 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-july1122)

        * {{site.data.keyword.bpshort}} agents beta release in production.

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [8 July 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-july0822)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [June 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-june22)

    * Review the release notes for June 2022.

    * [23 June 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-june2322)

        * Enhanced FAQ documentation

    * [15 June 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-june1522)

        * Enhance {{site.data.keyword.bpshort}} getting started section

* [May 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may22)

    * Review the release notes for May 2022.

    * [12 May 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may1222)

        * Enhance documentation with the security and compliance section

        * Documentation enhancement

    * [5 May 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may0522)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [April 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr22)

    * Review the release notes for April 2022.

    * [30 April 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr3022)

        * Support detecting drift

        * Support stopping or terminating the running job

        * Support more frequently asked questions (FAQs)

        * Support enhanced {{site.data.keyword.bpshort}} resource view

    * [26 April 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr2622)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [17 April 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr2722)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [18 April 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr1822)

        * Support array of injectable Terraform blocks in create workspace API

        * Release {{site.data.keyword.bpshort}} CLI plug-in

    * [12 April 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr3122)

        * {{site.data.keyword.bpshort}} command-line supports private {{site.data.keyword.bpshort}} endpoint

        * Support `.JSON` and `.tfvars` file extension for {{site.data.keyword.bpshort}} plan and apply commands

        * Enhance resources tabular data view for resources.

        * Deprecate and warning message when using `ibmcloud terraform` command.

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [March 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar22)

    * Review the release notes for March 2022.

    * [31 March 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar3122)

        * Support deleting {{site.data.keyword.bpshort}} data objects

        * Fixes related to {{site.data.keyword.bpshort}} actions and workspace

        * Get job files API supports `plan_json` file type

    * [15 March 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar1522)

        * Support `__netrc__` environment values in private Git repository

    * [4 March 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar422)

        * Support `Terraform v1.1` in {{site.data.keyword.bpshort}}

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [February 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb22)

    * Review the release notes for February 2022.

    * [16 February 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb1622)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

        * Supports installer for Linux&trade; arm64 and Mac OS arm64 libraries

    * [11 February 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb1122)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [January 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan22)

    * Review the release notes for January 2022.

    * [31 January 2022](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan3122)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

        * Supports installer for PowerLinux&trade; and `S/390` Linux&trade;

* [December 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec21)

    * Review the release notes for December 2021.

    * [30 December 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec3021)

        * Release {{site.data.keyword.bpshort}} CLI plug-in

* [November 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov21)

    * Review the release notes for November 2021.

    * [30 November 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-nov3021)

        * Centrally manage access tags for {{site.data.keyword.bpshort}} workspaces in your account

        * Support `WinRM` in user interface

        * Global catalog settings for {{site.data.keyword.bpshort}} workspaces location

        * About `compact` download

        * About {{site.data.keyword.bpshort}} Job files

        * ResourceQuery attribute deprecated

* [October 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct21)

    * Review the release notes for October 2021.

    * [22 October 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct2221)

        * Onboarding Terraform templates to private catalog

        * Sample templates to deploy into {{site.data.keyword.cloud_notm}}

        * Support `WinRM` in command line

        * The documentation lists the Command-line version change log history

* [September 2021](/docs/schematics?topic=schematics-schematics-relnotes#sept30-2021)

    * Review the release notes for September 2021.

    * [30 September 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept3021)

        * Inventory target feature support in {{site.data.keyword.bpshort}} actions API

        * Bastion host enhancement in {{site.data.keyword.bpshort}} actions API

        * {{site.data.keyword.bpshort}} actions API enhancement to support bastion host connection with non-root user

        * {{site.data.keyword.bplong_notm}} job queue process

        * {{site.data.keyword.bpshort}} actions `APIs` enhances the credentials parameter

        * {{site.data.keyword.bpshort}} introduces a compact flag in the workspace create and update API

        * Importance of location and URL endpoint in workspace creation

* [August 2021](/docs/schematics?topic=schematics-schematics-relnotes#aug-2021)

    * Review the release notes for August 2021.

    * [27 August 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug2721)

        * Workspace update command enhancement

        * Terraform v1.0 support

        * {{site.data.keyword.bplong_notm}} support job queue logs enhancement

    * [11 August 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug1121)

        * {{site.data.keyword.bplong_notm}} deprecates older version of Terraform

* [July 2021](/docs/schematics?topic=schematics-schematics-relnotes#july-2021)

    * Review the release notes for July 2021.

    * [30 July 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jul3021)

        * {{site.data.keyword.bplong_notm}} deprecates Terraform v0.11

        * Terraform v0.15 support

        * Ansible v2.9.23 API and command-line support

    * [19 July 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jul1921)

        * Support parallelism and other environment variables in {{site.data.keyword.bplong_notm}}

* [June 2021](/docs/schematics?topic=schematics-schematics-relnotes#june-2021)

    * Review the release notes for June 2021.

    * [30 June 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jun3021)

        * Support `taint` and `untaint` feature enhancement in {{site.data.keyword.bplong_notm}}

        * Documentation support to deploy resources in a specific region or across multiple regions

        * Documentation support to create workspace by using {{site.data.keyword.bplong_notm}} resources

        * One-page view to create workspace by using `UI`, `CLI`, `API`, and `Terraform` switcher documentation

        * Temporarily {{site.data.keyword.bplong_notm}} workspaces stop activity API is deactivated

* [May 2021](/docs/schematics?topic=schematics-schematics-relnotes#may-2021)

    * Review the release notes for May 2021.

    * [26 May 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may2621)

        * Version constraints support in {{site.data.keyword.bplong_notm}}

        * Troubleshooting guide support

        * {{site.data.keyword.bpshort}} supports sample solutions

* [April 2021](/docs/schematics?topic=schematics-schematics-relnotes#april-2021)

    * Review the release notes for April 2021.

    * [14 April 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apri1421)

        * Ansible support in {{site.data.keyword.bplong_notm}} is now generally available

* [March 2021](/docs/schematics?topic=schematics-schematics-relnotes#march-2021)

    * Review the release notes for March 2021.

    * [29 March 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-mar1421)

        * Terraform v0.14 support

* [February 2021](/docs/schematics?topic=schematics-schematics-relnotes#feb-2021)

    * Review the release notes for February 2021.

    * [25 February 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb2521)

        * {{site.data.keyword.bpshort}} supports the ability to store the user-defined file

        * Allowed file extensions in {{site.data.keyword.bpshort}}

        * {{site.data.keyword.bpshort}} CLI plug-in and commands support in CLI documentation

    * [12 February 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-feb1221)

        * Ansible open beta release

* [January 2021](/docs/schematics?topic=schematics-schematics-relnotes#jan-2021)

    * Review the release notes for January 2021.

    * [29 January 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan2921)

        * Virtual Private Endpoint Gateways support

    * [20 January 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan2021)

        * Terraform commands API support

        * Terraform commands command-line support

        * Command-line commands

    * [7 January 2021](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jan0721)

        * Multiple SDK support

* [December 2020](/docs/schematics?topic=schematics-schematics-relnotes#dec-2020)

    * Review the release notes for December 2020.

    * [9 December 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec92020)

        * Ansible beta release

        * Beta

* [November 2020](/docs/schematics?topic=schematics-schematics-relnotes#nov-2020)

    * Review the release notes for November 2020.

    * [25 November 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-dec252020)

        * Terraform v0.13 support

* [October 2020](/docs/schematics?topic=schematics-schematics-relnotes#oct-2020)

    * Review the release notes for October 2020.

    * [16 October 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-oct162020)

        * Monitoring

        * Files and resources for your workspace actions

        * Creating a deployment to {{site.data.keyword.bplong_notm}} link

* [September 2020](/docs/schematics?topic=schematics-schematics-relnotes#sept-2020)

    * Review the release notes for September 2020.

    * [11 September 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-sept112020)

        * `Bitbucket` supports private repository

        * Support to override the default variable

* [August 2020](/docs/schematics?topic=schematics-schematics-relnotes#aug-2020)

    * Review the release notes for August 2020.

    * [14 August 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-aug142020)

        * Support for multiple Terraform providers

        * Time out set for local-exec and remote-exec users

        * `Bitbucket` is used as a template repository source

* [July 2020](/docs/schematics?topic=schematics-schematics-relnotes#jul-2020)

    * Review the release notes for July 2020.

    * [9 July 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jul92020)

        * Stop apply support

        * New {{site.data.keyword.bpshort}} locations

* [June 2020](/docs/schematics?topic=schematics-schematics-relnotes#jun-2020)

    * Review the release notes for June 2020.

    * [26 June 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jun262020)

        * Ansible provisioner support

    * [25 June 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jun252020)

        * Version 1.8.0 of the {{site.data.keyword.cloud_notm}} Provider plug-in available

    * [22 June 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-jun222020)

        * Upload Terraform templates as `TAR` files

* [May 2020](/docs/schematics?topic=schematics-schematics-relnotes#may-2020)

    * Review the release notes for May 2020.

    * [8 May 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-may82020)

        * New EU API endpoint

* [April 2020](/docs/schematics?topic=schematics-schematics-relnotes#april-2020)

    * Review the release notes for April 2020.

    * [17 April 2020](/docs/schematics?topic=schematics-schematics-relnotes#schematics-apr172020)

        * Terraform v0.12 support

        * New workspace creation flow


## Getting started
{: #sitemap_getting_started}


[Using workspaces to deploy infrastructure and cloud services](/docs/schematics?topic=schematics-get-started-terraform#get-started-terraform)

* [Before you begin](/docs/schematics?topic=schematics-get-started-terraform#prereq)

* [Creating an {{site.data.keyword.cos_full_notm}} instance with {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-get-started-terraform#create-cos)

    * [Output](/docs/schematics?topic=schematics-get-started-terraform#create-cos-output)

* [What's next?](/docs/schematics?topic=schematics-get-started-terraform#whats-next-gs)

[Using actions to perform configuration management](/docs/schematics?topic=schematics-getting-started-ansible#getting-started-ansible)

* [Before you begin](/docs/schematics?topic=schematics-getting-started-ansible#ansible-prereq)

* [Starting and stopping {{site.data.keyword.vsi_is_short}}](/docs/schematics?topic=schematics-getting-started-ansible#ansible-vsi)

* [What's next?](/docs/schematics?topic=schematics-getting-started-ansible#ansible-whats-next)

[Deploying software with {{site.data.keyword.bplong_notm}} templates](/docs/schematics?topic=schematics-get-started-software#get-started-software)

* [Before you begin](/docs/schematics?topic=schematics-get-started-software#vsi-postgres-prereq)

* [Setting up and configuring a classic VSI to run PostgreSQL with {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-get-started-software#vsi-postgres)

* [What's next?](/docs/schematics?topic=schematics-get-started-software#whats-next)


## Creating an {{site.data.keyword.containerlong_notm}} cluster on VPC
{: #sitemap_creating_an_cluster_on_vpc}


[Creating an {{site.data.keyword.containerlong_notm}} cluster on VPC](/docs/schematics?topic=schematics-provisioning-terraform-template#provisioning-terraform-template)

* [Description](/docs/schematics?topic=schematics-provisioning-terraform-template#provisioning-desc)

* [Objectives](/docs/schematics?topic=schematics-provisioning-terraform-template#provisioning-tut-obj)

* [Time required](/docs/schematics?topic=schematics-provisioning-terraform-template#provisioning-timereq)

* [Audience](/docs/schematics?topic=schematics-provisioning-terraform-template#provisioning-tut-audience)

* [Before you begin](/docs/schematics?topic=schematics-provisioning-terraform-template#provisioning-tut-prereq)

* [Creating your {{site.data.keyword.bpshort}} workspace](/docs/schematics?topic=schematics-provisioning-terraform-template#create-wkspace-for-cluster)

* [Creating your {{site.data.keyword.bplong_notm}} workspace](/docs/schematics?topic=schematics-provisioning-terraform-template#create-tut-wks)

* [Planning and applying the Terraform template](/docs/schematics?topic=schematics-provisioning-terraform-template#tut-plan-wks)

* [What's next?](/docs/schematics?topic=schematics-provisioning-terraform-template#tut_whats_next)


## Setting up continuous deployment with {{site.data.keyword.bpshort}} and a DevOps toolchain
{: #sitemap_setting_up_continuous_deployment_with_and_a_devops_toolchain}


[Setting up continuous deployment with {{site.data.keyword.bpshort}} and a DevOps toolchain](/docs/schematics?topic=schematics-workspace-continuous-deployment#workspace-continuous-deployment)

* [Description](/docs/schematics?topic=schematics-workspace-continuous-deployment#workspace-desc)

* [Objectives](/docs/schematics?topic=schematics-workspace-continuous-deployment#workspace-obj)

* [Time needed](/docs/schematics?topic=schematics-workspace-continuous-deployment#workspace-timereq)

* [Audience](/docs/schematics?topic=schematics-workspace-continuous-deployment#workspace-tut-audience)

* [Before you begin](/docs/schematics?topic=schematics-workspace-continuous-deployment#workspace-prereq)

    * [About {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-workspace-continuous-deployment#wks-preqre-abt-sch)

    * [About DevOps toolchain](/docs/schematics?topic=schematics-workspace-continuous-deployment#wks-preqre-abt-devops)

* [Accessing the {{site.data.keyword.cloud_notm}} and GitHub](/docs/schematics?topic=schematics-workspace-continuous-deployment#access-automate-template)

* [Creating your {{site.data.keyword.bplong_notm}} workspace](/docs/schematics?topic=schematics-workspace-continuous-deployment#create-wkspace)

* [Configuring variables](/docs/schematics?topic=schematics-workspace-continuous-deployment#configure-the-variables)

* [Automating the continuous deployment process](/docs/schematics?topic=schematics-workspace-continuous-deployment#continuous-deployment)

* [Analyzing the pipeline execution process](/docs/schematics?topic=schematics-workspace-continuous-deployment#analyze-deployment)

* [Analyzing the {{site.data.keyword.bpshort}} workspace](/docs/schematics?topic=schematics-workspace-continuous-deployment#analyze-workspace-process)

* [What's next?](/docs/schematics?topic=schematics-workspace-continuous-deployment#automate-what-next)


## Importing {{site.data.keyword.bpshort}} templates into the {{site.data.keyword.cloud_notm}} catalog
{: #sitemap_importing_templates_into_the_catalog}


[Importing {{site.data.keyword.bpshort}} templates into the {{site.data.keyword.cloud_notm}} catalog](/docs/schematics?topic=schematics-private-catalog#private-catalog)

* [Objectives](/docs/schematics?topic=schematics-private-catalog#private-tut-obj)

* [Time required](/docs/schematics?topic=schematics-private-catalog#private-timereq)

* [Audience](/docs/schematics?topic=schematics-private-catalog#private-tut-audience)

* [Before you begin](/docs/schematics?topic=schematics-private-catalog#private-prerequisites)

* [Prepare your Terraform template for the private catalog](/docs/schematics?topic=schematics-private-catalog#prepare-tf-templates)

* [Creating a release](/docs/schematics?topic=schematics-private-catalog#create-release)

* [Create a private catalog and add your Terraform template as a product](/docs/schematics?topic=schematics-private-catalog#create-private-catalog)

* [What's next?](/docs/schematics?topic=schematics-private-catalog#private_what's_next)


## Deploying a VPC environment with bastion host on IBM Cloud
{: #sitemap_deploying-a-vpc-environment-with-bastion-host-on-ibm-cloud}

[Deploying a VPC environment with bastion host on IBM Cloud](https://developer.ibm.com/articles/secure-vpc-access-with-a-bastion-host-and-terraform/){: external}


## Deploying a multitiered VPC with bastion host on IBM Cloud
{: #sitemap_deploying-a-multitiered-vpc-with-bastion-host-on-ibm-cloud}

[Deploying a multitiered VPC with bastion host on IBM Cloud](https://github.com/Cloud-Schematics/multitier-vpc-bastion-host/blob/master/README.md){: external}


## Configuring the CLI and API
{: #sitemap_configuring_the_cli_and_api}


[Setting up the {{site.data.keyword.bpshort}} API to automate {{site.data.keyword.cloud_notm}}](/docs/schematics?topic=schematics-setup-api#setup-api)

* [Working with the {{site.data.keyword.bpshort}} API](/docs/schematics?topic=schematics-setup-api#cs_api)

* [Refreshing {{site.data.keyword.cloud_notm}} IAM access tokens and obtaining new tokens with the API](/docs/schematics?topic=schematics-setup-api#api_refresh)

[Setting up the {{site.data.keyword.bpshort}} CLI plug-in to automate {{site.data.keyword.cloud_notm}}](/docs/schematics?topic=schematics-setup-cli#setup-cli)

* [Installing the {{site.data.keyword.cloud_notm}} command-line](/docs/schematics?topic=schematics-setup-cli#install-schematics-cli)

* [Installing the {{site.data.keyword.bplong_notm}} command-line plug-in](/docs/schematics?topic=schematics-setup-cli#install-schematics-plugin)

* [Updating the CLI](/docs/schematics?topic=schematics-setup-cli#schematics-cli-update)

* [Uninstalling the {{site.data.keyword.bplong_notm}} command-line plug-in](/docs/schematics?topic=schematics-setup-cli#uninstall-schematics-plugin)


## Working with Ansible
{: #sitemap_working_with_ansible}


[Understanding {{site.data.keyword.bpshort}} actions for Ansible automation](/docs/schematics?topic=schematics-sc-actions#sc-actions)

* [{{site.data.keyword.bpshort}} actions overview](/docs/schematics?topic=schematics-sc-actions#sc-actions-overview)

* [Using Actions](/docs/schematics?topic=schematics-sc-actions#sc-actions-use)

* [Next steps](/docs/schematics?topic=schematics-sc-actions#sch-actions-nextsteps)

[Creating Ansible roles and galaxy](/docs/schematics?topic=schematics-ansible-roles-galaxy#ansible-roles-galaxy)

* [Creating your own roles in Ansible](/docs/schematics?topic=schematics-ansible-roles-galaxy#main-file)

* [Installing roles from Ansible Galaxy](/docs/schematics?topic=schematics-ansible-roles-galaxy#requirements-file)

[Creating an Ansible playbook for {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-create-playbook#create-playbook)

* [Referencing Ansible collections in your playbook](/docs/schematics?topic=schematics-create-playbook#schematics-collections)

* [Preparing Your Ansible Playbook for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-create-playbook#plan-ansible-playbook)

* [Next steps](/docs/schematics?topic=schematics-create-playbook#create-playbook-nextsteps)

[Creating {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-action-working#action-working)

* [Before you begin](/docs/schematics?topic=schematics-action-working#action-working-prereq)

* [Creating an action by using Console](/docs/schematics?topic=schematics-action-working&interface=ui#create-action-working-ui)

* [Creating an action by using CLI](/docs/schematics?topic=schematics-action-working&interface=cli#create-action-working-cli)

* [Creating an action by using API](/docs/schematics?topic=schematics-action-working&interface=api#create-action-working-api)

* [Next steps](/docs/schematics?topic=schematics-action-working&interface=api#create-action-working-nextsteps)

[Updating a {{site.data.keyword.bpshort}} action](/docs/schematics?topic=schematics-action-working-update#action-working-update)

* [Before you begin](/docs/schematics?topic=schematics-action-working-update#action-working-prereq)

* [Updating an action by using Console](/docs/schematics?topic=schematics-action-working-update&interface=ui#action-settings)

* [Updating an action by using CLI](/docs/schematics?topic=schematics-action-working-update&interface=cli#update-action-settings-cli)

* [Updating an action by using API](/docs/schematics?topic=schematics-action-working-update&interface=api#update-action-settings-api)

* [Next steps](/docs/schematics?topic=schematics-action-working-update&interface=api#action-working-update-nextsteps)

[Deleting a {{site.data.keyword.bpshort}} action and its Ansible playbook data](/docs/schematics?topic=schematics-delete-ansible-actions#delete-ansible-actions)

* [Deleting an action by using Console](/docs/schematics?topic=schematics-delete-ansible-actions&interface=ui#create-action-working-ui)

* [Deleting an action by using CLI](/docs/schematics?topic=schematics-delete-ansible-actions&interface=cli#delete-action-working-cli)

* [Deleting an action by using API](/docs/schematics?topic=schematics-delete-ansible-actions&interface=api#delete-action-settings-api)

* [Next steps](/docs/schematics?topic=schematics-delete-ansible-actions&interface=api#action-working-update-nextsteps)


### Managing Ansible
{: #sitemap_managing_ansible}


[Creating resource inventories for {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-inventories-setup#inventories-setup)

* [Creating static inventory files](/docs/schematics?topic=schematics-inventories-setup#static-inv)

    * [Defining static hosts](/docs/schematics?topic=schematics-inventories-setup#static-host-defs)

    * [Creating the host file](/docs/schematics?topic=schematics-inventories-setup#static-inv-create)

    * [File format](/docs/schematics?topic=schematics-inventories-setup#inv-file-format)

    * [Limitations](/docs/schematics?topic=schematics-inventories-setup#inv-file-limitation)

* [Dynamically building resource inventories from {{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-inventories-setup#dynamic-inv)

    * [Supported resource queries](/docs/schematics?topic=schematics-inventories-setup#supported-queries)

    * [Limitations](/docs/schematics?topic=schematics-inventories-setup#dynamic-inv-limitation)

[Secure and streamline Ansible automation with {{site.data.keyword.bpshort}} multihost credentials and variables](/docs/schematics?topic=schematics-sch-multihost-setup#sch-multihost-setup)

* [Managing Credentials](/docs/schematics?topic=schematics-sch-multihost-setup#sch-multihost-credentials)

* [Types of credentials](/docs/schematics?topic=schematics-sch-multihost-setup#sch-multihost-credential-types)

* [Managing variables](/docs/schematics?topic=schematics-sch-multihost-setup#sch-multihost-variable)

* [Managing credentials and variables by using Console](/docs/schematics?topic=schematics-sch-multihost-setup&interface=ui#sch-multihost-mange)

* [Managing credentials and variables by using CLI](/docs/schematics?topic=schematics-sch-multihost-setup&interface=cli#sch-multihost-manage-cli)

* [Managing credentials and variables by using API](/docs/schematics?topic=schematics-sch-multihost-setup&interface=api#sch-multihost-manage-api)

* [Next steps](/docs/schematics?topic=schematics-sch-multihost-setup&interface=api#sch-multihost-manage-nextsteps)

[Sample Ansible playbook templates for {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-sample_actiontemplates#sample_actiontemplates)

* [Running cloud operations on {{site.data.keyword.vsi_is_short}}](/docs/schematics?topic=schematics-sample_actiontemplates#ansible-vpc)

* [Provisioning a LAMP stack on {{site.data.keyword.vsi_is_short}}](/docs/schematics?topic=schematics-sample_actiontemplates#ansible-lamp-stack)

* [Configuring {{site.data.keyword.databases-for-postgresql_full_notm}} with WAL2JSON plug-in](/docs/schematics?topic=schematics-sample_actiontemplates#ansible-databases)

* [Automating app deployments in {{site.data.keyword.containerfull_notm}}](/docs/schematics?topic=schematics-sample_actiontemplates#ansible-iks-deploy)

* [Installing `kubectl` on {{site.data.keyword.vsi_is_short}}](/docs/schematics?topic=schematics-sample_actiontemplates#ansible-kubectl)

[Creating an auto deploy button for {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-auto-deploy-url#auto-deploy-url)

* [Creating the deployment URL](/docs/schematics?topic=schematics-auto-deploy-url#create-url)

* [Adding the button to a website or page](/docs/schematics?topic=schematics-auto-deploy-url#add_an_image)

    * [Adding the button in HTML](/docs/schematics?topic=schematics-auto-deploy-url#add-button-html)

    * [Adding the button in Markdown](/docs/schematics?topic=schematics-auto-deploy-url#add-button-markdown)

* [Next steps](/docs/schematics?topic=schematics-auto-deploy-url#sample-actions-nextsteps)

[Managing {{site.data.keyword.bpshort}} Action state](/docs/schematics?topic=schematics-action-state-diagram#action-state-diagram)

* [State diagram flow](/docs/schematics?topic=schematics-action-state-diagram#state-diagram-flow)

[Reviewing {{site.data.keyword.bpshort}} action job details and Ansible logs](/docs/schematics?topic=schematics-action-jobs#action-jobs)


## Working with Extensions
{: #sitemap_working_with_extensions}


[Understanding {{site.data.keyword.bpshort}} agents for private infrastructure](/docs/schematics?topic=schematics-agent-about-intro#agent-about-intro)

* [{{site.data.keyword.bpshort}} Agent overview](/docs/schematics?topic=schematics-agent-about-intro#about-agentb1-architecture)

* [Private network configuration when using agents](/docs/schematics?topic=schematics-agent-about-intro#about-agentb1-networking)

* [Benefits of using agents](/docs/schematics?topic=schematics-agent-about-intro#agentb1-usage)

* [Next steps](/docs/schematics?topic=schematics-agent-about-intro#nextsteps-agentb1-arch)

[Preparing for {{site.data.keyword.bpshort}} agent deployment on Kubernetes](/docs/schematics?topic=schematics-plan-agent-overview#plan-agent-overview)

* [Planning agent network access and configuration](/docs/schematics?topic=schematics-plan-agent-overview#agentb1-network-config)

* [Agent capacity planning](/docs/schematics?topic=schematics-plan-agent-overview#agent-capacity-planning)

* [Next steps](/docs/schematics?topic=schematics-plan-agent-overview#agent-plan-nextsteps)

[Deploying agent prerequisite infrastructure](/docs/schematics?topic=schematics-agent-infrastructure-overview#agent-infrastructure-overview)

* [Before you begin](/docs/schematics?topic=schematics-agent-infrastructure-overview#agents-setup-prereq)

* [Provisioning agent infrastructure using {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-agent-infrastructure-overview#agents-infra-workspace)

    * [Expected outcome](/docs/schematics?topic=schematics-agent-infrastructure-overview#agents-setup-infra-output)

* [Next steps](/docs/schematics?topic=schematics-agent-infrastructure-overview#nextsteps-agent-infra)

[Deploying a {{site.data.keyword.bpshort}} agent to your private network](/docs/schematics?topic=schematics-deploy-agent-overview#deploy-agent-overview)

* [Before you begin](/docs/schematics?topic=schematics-deploy-agent-overview#deploy-prereq)

* [Creating an agent definition](/docs/schematics?topic=schematics-deploy-agent-overview&interface=ui#create-agent-ui)

* [Creating an agent definition through CLI](/docs/schematics?topic=schematics-deploy-agent-overview&interface=cli#create-agent-cli)

* [Verifying prerequisites for agent deployment through CLI](/docs/schematics?topic=schematics-deploy-agent-overview&interface=cli#verify-agent-cli)

* [Deploying an agent through CLI](/docs/schematics?topic=schematics-deploy-agent-overview&interface=cli#apply-agent-cli)

* [Verifying the agent deployment through CLI](/docs/schematics?topic=schematics-deploy-agent-overview&interface=cli#d-agent-cli)

* [Creating an agent through API](/docs/schematics?topic=schematics-deploy-agent-overview&interface=api#create-agent-api)

* [Creating an agent through Terraform](/docs/schematics?topic=schematics-deploy-agent-overview&interface=terraform#create-agent-terraform)

* [Note](/docs/schematics?topic=schematics-deploy-agent-overview&interface=terraform#agent-create-note)

* [Next steps](/docs/schematics?topic=schematics-deploy-agent-overview&interface=terraform#agent-create-nextsteps)

[Displaying {{site.data.keyword.bpshort}} agents and agent details](/docs/schematics?topic=schematics-display-agentb1-overview#display-agentb1-overview)

* [Displaying the agents through UI](/docs/schematics?topic=schematics-display-agentb1-overview&interface=ui#display-agentb1-get-ui)

* [Displaying the agents through CLI](/docs/schematics?topic=schematics-display-agentb1-overview&interface=cli#display-agentb1-list-cli)

* [Displaying agent configuration through CLI](/docs/schematics?topic=schematics-display-agentb1-overview&interface=cli#display-agentb1-get-cli)

* [Displaying agents through API](/docs/schematics?topic=schematics-display-agentb1-overview&interface=api#display-agentb1-api)

* [Displaying agents through Terraform](/docs/schematics?topic=schematics-display-agentb1-overview&interface=terraform#display-agent-terraform)

* [Next steps](/docs/schematics?topic=schematics-display-agentb1-overview&interface=terraform#agent-delete-nextsteps)

[Updating your {{site.data.keyword.bpshort}} agent to a new version](/docs/schematics?topic=schematics-update-agent-overview#update-agent-overview)

* [Before you begin](/docs/schematics?topic=schematics-update-agent-overview#update-prereq)

* [Updating an agent definition](/docs/schematics?topic=schematics-update-agent-overview&interface=ui#update-agent-ui)

* [Creating an agent definition through CLI](/docs/schematics?topic=schematics-update-agent-overview&interface=cli#update-agent-cli)

* [Verifying agent update](/docs/schematics?topic=schematics-update-agent-overview&interface=cli#verify-agent-update-cli)

* [Updating an agent through API](/docs/schematics?topic=schematics-update-agent-overview&interface=api#update-agent-api)

* [Agents version history](/docs/schematics?topic=schematics-update-agent-overview&interface=api#agent_version-releases)

* [Next steps](/docs/schematics?topic=schematics-update-agent-overview&interface=api#agent-update-nextsteps)

[Deleting a {{site.data.keyword.bpshort}} agent from your Kubernetes cluster](/docs/schematics?topic=schematics-delete-agent-overview#delete-agent-overview)

* [Deleting an agent through UI](/docs/schematics?topic=schematics-delete-agent-overview&interface=ui#delete-agentb1-ui)

* [Deleting an agent through CLI](/docs/schematics?topic=schematics-delete-agent-overview&interface=cli#delete-agentb1-cli)

* [Deleting an agent through API](/docs/schematics?topic=schematics-delete-agent-overview&interface=api#delete-agentb1-api)

* [Next steps](/docs/schematics?topic=schematics-delete-agent-overview&interface=api#agent-delete-nextstep)


### Using agents
{: #sitemap_using_agents}


[Working with {{site.data.keyword.bpshort}} agent assignment policies](/docs/schematics?topic=schematics-policy-manage#policy-manage)

* [Creating an agent policy using the UI](/docs/schematics?topic=schematics-policy-manage&interface=ui#agentb1-createpolicy-ui)

* [Listing all policies using the UI](/docs/schematics?topic=schematics-policy-manage&interface=ui#agentb1-listpolicy-ui)

* [Displaying a policy using the UI](/docs/schematics?topic=schematics-policy-manage&interface=ui#agentb1-getpolicy-ui)

* [Updating an agent policy using the UI](/docs/schematics?topic=schematics-policy-manage&interface=ui#agentb1-updatepolicy-ui)

* [Deleting a policy using the UI](/docs/schematics?topic=schematics-policy-manage&interface=ui#agentb1-deletepolicy-ui)

* [Creating an agent policy using the CLI](/docs/schematics?topic=schematics-policy-manage&interface=cli#agentb1-createpolicy-cli)

    * [Defining a JSON policy file](/docs/schematics?topic=schematics-policy-manage&interface=cli#agent-policy-json)

    * [Create agent policy](/docs/schematics?topic=schematics-policy-manage&interface=cli#agent-policy-CLI)

* [Listing all policies using the CLI](/docs/schematics?topic=schematics-policy-manage&interface=cli#agentb1-listpolicy-cli)

* [Displaying a policy using the CLI](/docs/schematics?topic=schematics-policy-manage&interface=cli#agentb1-getpolicy-cli)

* [Updating an agent policy using the CLI](/docs/schematics?topic=schematics-policy-manage&interface=cli#agentb1-updatepolicy-cli)

* [Deleting a policy using the CLI](/docs/schematics?topic=schematics-policy-manage&interface=cli#agentb1-deletepolicy-cli)

* [Agent policy creation using the API](/docs/schematics?topic=schematics-policy-manage&interface=api#agentb1-policydm-api)

    * [Example to create a policy using the API](/docs/schematics?topic=schematics-policy-manage&interface=api#agentb1-createpolicy-api)

    * [Example to get a policy using the API](/docs/schematics?topic=schematics-policy-manage&interface=api#agentb1-getpolicy-api)

    * [Example to update a policy using the API](/docs/schematics?topic=schematics-policy-manage&interface=api#agentb1-updatepolicy-api)

    * [Example to find policies using the API](/docs/schematics?topic=schematics-policy-manage&interface=api#agentb1-searchpolicy-api)

* [Next steps](/docs/schematics?topic=schematics-policy-manage&interface=api#agent-policy-nextsteps)

[Configuring the {{site.data.keyword.bpshort}} agent on a Kubernetes cluster](/docs/schematics?topic=schematics-configure-k8s-cluster#configure-k8s-cluster)

* [Default network policies](/docs/schematics?topic=schematics-configure-k8s-cluster#k8s-cluster-network-policy)

* [Default workspace and action runtime-job](/docs/schematics?topic=schematics-configure-k8s-cluster#k8s-cluster-runtime-job)

* [Agent job-runner configuration](/docs/schematics?topic=schematics-configure-k8s-cluster#agent-job-runner-config)

* [Sandbox configuration](/docs/schematics?topic=schematics-configure-k8s-cluster#k8s-cluster-sandbox)

* [{{site.data.keyword.bpshort}} agents controller manager](/docs/schematics?topic=schematics-configure-k8s-cluster#k8s-cluster-agent-controller-manager)

* [Agent sandbox allowed list](/docs/schematics?topic=schematics-configure-k8s-cluster#agent-sandbox-allowlist)

* [Agent runtime configuration for Terraform](/docs/schematics?topic=schematics-configure-k8s-cluster#agent-runtime-config-terraform)

* [Agent runtime configuration for Ansible](/docs/schematics?topic=schematics-configure-k8s-cluster#agent-runtime-config-ansible)

* [Editing the agent namespace configurations](/docs/schematics?topic=schematics-configure-k8s-cluster#edit-agent-namespace-confg)

[Monitoring agent health](/docs/schematics?topic=schematics-agentb1-health#agentb1-health)

* [Monitoring agent health using the CLI](/docs/schematics?topic=schematics-agentb1-health&interface=cli#health-agentb1-cli)

* [Health properties](/docs/schematics?topic=schematics-agentb1-health&interface=cli#agent-health-property)

* [Monitoring agent health using API](/docs/schematics?topic=schematics-agentb1-health&interface=api#health-agentb1-api)

* [Next steps](/docs/schematics?topic=schematics-agentb1-health&interface=api#agent-health-nextstep)

[Configuring {{site.data.keyword.bpshort}} agents to use a proxy server](/docs/schematics?topic=schematics-proxy-agent-overview#proxy-agent-overview)

* [Before you begin](/docs/schematics?topic=schematics-proxy-agent-overview#proxy-prereq)

* [Configuring a proxy server](/docs/schematics?topic=schematics-proxy-agent-overview#proxy-configure)

* [Verifying proxy server access](/docs/schematics?topic=schematics-proxy-agent-overview#proxy-verify)

[Configuring {{site.data.keyword.bpshort}} agents to use a private registry](/docs/schematics?topic=schematics-agent-registry-overview#agent-registry-overview)

* [Setting the credentials to access a private provider registry](/docs/schematics?topic=schematics-agent-registry-overview#agent-registry-tf-creds)

* [Using Artifactory as a provider registry](/docs/schematics?topic=schematics-agent-registry-overview#agent-registry-artifactory)

    * [Configuring a local Artifactory provider registry](/docs/schematics?topic=schematics-agent-registry-overview#agent-registry-artifactory_1)

    * [Configuring a remote Artifactory provider registry](/docs/schematics?topic=schematics-agent-registry-overview#agent-registry-artifactory_2)

    * [Configuring a virtual Artifactory provider registry](/docs/schematics?topic=schematics-agent-registry-overview#agent-registry-artifactory_3)

[KMS integration for BYOK or KYOK](/docs/schematics?topic=schematics-kms-integration#kms-integration)

* [Launching key management](/docs/schematics?topic=schematics-kms-integration#key-mgt-ui)

    * [Before you begin](/docs/schematics?topic=schematics-kms-integration#kms-key-prerequisites)

    * [Enabling {{site.data.keyword.keymanagementservicelong_notm}} through UI](/docs/schematics?topic=schematics-kms-integration&interface=ui#integrate-byok-ui)

    * [Enabling {{site.data.keyword.keymanagementservicelong_notm}} through CLI](/docs/schematics?topic=schematics-kms-integration&interface=cli#integrate-byok-cli)

[Integrating {{site.data.keyword.secrets-manager_short}} in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-sm-integration#sm-integration)

* [Before you begin](/docs/schematics?topic=schematics-sm-integration#sm-integration-prerequisites)

* [Integrating {{site.data.keyword.secrets-manager_short}} in {{site.data.keyword.bpshort}} Terraform by using console](/docs/schematics?topic=schematics-sm-integration&interface=ui#sm-integrate-wks)

    * [Integrating {{site.data.keyword.secrets-manager_short}} in variable](/docs/schematics?topic=schematics-sm-integration&interface=ui#sm-integrate-variable)

* [Steps to integrate {{site.data.keyword.secrets-manager_short}} in {{site.data.keyword.bpshort}} by using CLI](/docs/schematics?topic=schematics-sm-integration&interface=cli#sm-cli)

* [Integrating {{site.data.keyword.secrets-manager_short}} in {{site.data.keyword.bpshort}} Terraform by using API](/docs/schematics?topic=schematics-sm-integration&interface=api#sm-api)

* [Integrating {{site.data.keyword.secrets-manager_short}} in {{site.data.keyword.bpshort}} Terraform by using Terraform](/docs/schematics?topic=schematics-sm-integration&interface=terraform#sm-terraform)


## Working with Terraform
{: #sitemap_working_with_terraform}


[Understanding {{site.data.keyword.bpshort}} workspaces and Terraform](/docs/schematics?topic=schematics-sc-workspaces#sc-workspaces)

* [{{site.data.keyword.bpshort}} workspace overview](/docs/schematics?topic=schematics-sc-workspaces#sch-wks-overview)

* [Features](/docs/schematics?topic=schematics-sc-workspaces#sc-wks-features)

* [Next steps](/docs/schematics?topic=schematics-sc-workspaces#sc-wks-nextsteps)

[Creating {{site.data.keyword.bpshort}} workspaces and importing your Terraform](/docs/schematics?topic=schematics-sch-create-wks#sch-create-wks)

* [Before you begin](/docs/schematics?topic=schematics-sch-create-wks#prerequisites-create)

* [Creating a workspace using the UI](/docs/schematics?topic=schematics-sch-create-wks&interface=ui#create-wks-ui)

    * [Importing your Terraform template](/docs/schematics?topic=schematics-sch-create-wks&interface=ui#import-template)

    * [Using Terraform templates in {{site.data.keyword.cloud_notm}}](/docs/schematics?topic=schematics-sch-create-wks&interface=ui#run-template)

* [Creating a workspace using the CLI](/docs/schematics?topic=schematics-sch-create-wks&interface=cli#create-wks-cli)

* [Creating a workspace using API](/docs/schematics?topic=schematics-sch-create-wks&interface=api#create-wks-api)

* [Creating workspace using Terraform](/docs/schematics?topic=schematics-sch-create-wks&interface=terraform#create-wks-terraform)

* [Next steps](/docs/schematics?topic=schematics-sch-create-wks&interface=terraform#sch-create-wks-nextsteps)

[Using environment variables with workspaces](/docs/schematics?topic=schematics-set-parallelism#set-parallelism)

* [Usage](/docs/schematics?topic=schematics-set-parallelism#env-var-usage)

    * [Passing TF_CLI_ARGS as env-vars](/docs/schematics?topic=schematics-set-parallelism#passing-cli-args)

    * [Example setting parallelism or TF_LOGS](/docs/schematics?topic=schematics-set-parallelism#parallelism-example)

* [List of Terraform environment variables](/docs/schematics?topic=schematics-set-parallelism#list-special-env-vars)

[Creating Terraform templates for use with {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-create-tf-config#create-tf-config)

* [Configuring the `provider` block](/docs/schematics?topic=schematics-create-tf-config#configure-provider)

* [Adding Cloud resources to the `resource` block](/docs/schematics?topic=schematics-create-tf-config#configure-resources)

    * [Referencing resources in other resource blocks](/docs/schematics?topic=schematics-create-tf-config#reference-resource-info)

* [Managing resources in other account](/docs/schematics?topic=schematics-create-tf-config#manage-resource-account)

* [Using `variable` blocks to customize resources](/docs/schematics?topic=schematics-create-tf-config#configure-variables)

    * [Referencing variables](/docs/schematics?topic=schematics-create-tf-config#reference-variables)

* [Leveraging Terraform IBM Modules for faster development](/docs/schematics?topic=schematics-create-tf-config#using-tim-modules)

    * [Example: Using the VPC module from TIM](/docs/schematics?topic=schematics-create-tf-config#example-using-the-vpc-module-from-tim)

* [Providing values to {{site.data.keyword.bplong_notm}} for the declared variables](/docs/schematics?topic=schematics-create-tf-config#declare-variable)

    * [Example for list of Strings](/docs/schematics?topic=schematics-create-tf-config#example-list-strings)

    * [Example for list of Objects](/docs/schematics?topic=schematics-create-tf-config#example-list-object)

* [Storing your Terraform templates](/docs/schematics?topic=schematics-create-tf-config#store-template)

* [Sample Terraform solutions](/docs/schematics?topic=schematics-create-tf-config#sol-overview)

[Using Terraform to configure {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-terraform-setup#terraform-setup)

* [Example - Creating the {{site.data.keyword.bpshort}} workspaces by using Terraform](/docs/schematics?topic=schematics-terraform-setup#workspace-resource)

* [What's next?](/docs/schematics?topic=schematics-terraform-setup#terraform-setup-next)


## Managing Terraform
{: #sitemap_managing_terraform}


[Planning for using workspaces](/docs/schematics?topic=schematics-workspaces-plan#workspaces-plan)

* [Workspaces and Git repositories](/docs/schematics?topic=schematics-workspaces-plan#structure-workspace)

    * [How many workspaces does my application environment need?](/docs/schematics?topic=schematics-workspaces-plan#plan-number-of-workspaces)

    * [How do I structure my Git repositories to map my workspaces?](/docs/schematics?topic=schematics-workspaces-plan#plan-github-structure)

    * [How can I reuse configuration files across environments and workspaces?](/docs/schematics?topic=schematics-workspaces-plan#plan-reuse)

    * [How do I control access to my workspaces?](/docs/schematics?topic=schematics-workspaces-plan#plan-workspace-access)

    * [What do I need to be aware of when I have a repository that has been previously used with Terraform standalone?](/docs/schematics?topic=schematics-workspaces-plan#plan-terraform-migration)

* [Setting up a continuous delivery toolchain for your workspace](/docs/schematics?topic=schematics-workspaces-plan#continuous-delivery)

[Running a plan on a {{site.data.keyword.bpshort}} workspace before you deploy](/docs/schematics?topic=schematics-sch-plan-wks#sch-plan-wks)

* [Before you begin](/docs/schematics?topic=schematics-sch-plan-wks#plan-prerequisites)

* [Generate a workspace plan using the UI](/docs/schematics?topic=schematics-sch-plan-wks&interface=ui#plan-wks-ui)

    * [Verifying workspace plan](/docs/schematics?topic=schematics-sch-plan-wks&interface=ui#verify-wks-plan-ui)

* [Generate a workspace plan using the CLI](/docs/schematics?topic=schematics-sch-plan-wks&interface=cli#plan-wks-cli)

    * [Verifying workspace plan execution](/docs/schematics?topic=schematics-sch-plan-wks&interface=cli#verify-wks-plan-cli)

* [Generate a workspace plan using the API](/docs/schematics?topic=schematics-sch-plan-wks&interface=api#plan-wks-api)

    * [Verifying workspace plan execution](/docs/schematics?topic=schematics-sch-plan-wks&interface=api#verify-wks-plan-api)

* [Generating a workspace plan using Terraform](/docs/schematics?topic=schematics-sch-plan-wks&interface=terraform#plan-wks-terraform)

* [Next steps](/docs/schematics?topic=schematics-sch-plan-wks&interface=terraform#sch-plan-wks-nextsteps)

[Running a {{site.data.keyword.bpshort}} workspace apply to deploy resources](/docs/schematics?topic=schematics-sch-deploy-wks#sch-deploy-wks)

* [Before you begin](/docs/schematics?topic=schematics-sch-deploy-wks#deploy-prerequisites)

* [Perform a workspace apply using the UI](/docs/schematics?topic=schematics-sch-deploy-wks&interface=ui#deploy-wks-ui)

    * [Verifying workspace apply](/docs/schematics?topic=schematics-sch-deploy-wks&interface=ui#verify-wks-deploy-ui)

* [Perform a workspace apply using the CLI](/docs/schematics?topic=schematics-sch-deploy-wks&interface=cli#deploy-wks-cli)

    * [Verifying workspace deploy](/docs/schematics?topic=schematics-sch-deploy-wks&interface=cli#verify-wks-deploy-cli)

* [Perform the workspace deploy using the API](/docs/schematics?topic=schematics-sch-deploy-wks&interface=api#deploy-wks-api)

    * [Verifying workspace deploy](/docs/schematics?topic=schematics-sch-deploy-wks&interface=api#verify-wks-deploy-api)

* [Perform the workspace deploy with Terraform](/docs/schematics?topic=schematics-sch-deploy-wks&interface=terraform#deploy-wks-terraform)

* [Next steps](/docs/schematics?topic=schematics-sch-deploy-wks&interface=terraform#sch-deploy-wks-nextsteps)

[Updating the details of your {{site.data.keyword.bpshort}} workspace](/docs/schematics?topic=schematics-sch-update-wks#sch-update-wks)

* [Before you begin](/docs/schematics?topic=schematics-sch-update-wks#update-prerequisites)

* [Updating a workspace using the UI](/docs/schematics?topic=schematics-sch-update-wks&interface=ui#update-wks-ui)

    * [Verifying workspace update](/docs/schematics?topic=schematics-sch-update-wks&interface=ui#verify-wks-update-ui)

* [Updating a workspace using the CLI](/docs/schematics?topic=schematics-sch-update-wks&interface=cli#update-wks-cli)

    * [Verifying workspace update](/docs/schematics?topic=schematics-sch-update-wks&interface=cli#verify-wks-update-cli)

* [Updating a workspace using the API](/docs/schematics?topic=schematics-sch-update-wks&interface=api#update-wks-api)

    * [Verifying workspace update](/docs/schematics?topic=schematics-sch-update-wks&interface=api#verify-wks-update-api)

* [Updating a workspace with Terraform](/docs/schematics?topic=schematics-sch-update-wks&interface=terraform#update-wks-terraform)

* [Next steps](/docs/schematics?topic=schematics-sch-update-wks&interface=terraform#sch-update-wks-nextsteps)

[Displaying {{site.data.keyword.bpshort}} workspaces and workspace details](/docs/schematics?topic=schematics-sch-display-wks#sch-display-wks)

* [Before you begin](/docs/schematics?topic=schematics-sch-display-wks#display-prerequisites)

* [Displaying the workspace through UI](/docs/schematics?topic=schematics-sch-display-wks&interface=ui#list-wks-ui)

    * [Verifying workspace display](/docs/schematics?topic=schematics-sch-display-wks&interface=ui#verify-wks-list-ui)

* [Displaying the workspace through CLI](/docs/schematics?topic=schematics-sch-display-wks&interface=cli#list-wks-cli)

    * [Verifying workspace list](/docs/schematics?topic=schematics-sch-display-wks&interface=cli#verify-wks-list-cli)

* [Displaying the workspace list through API](/docs/schematics?topic=schematics-sch-display-wks&interface=api#list-wks-api)

    * [verifying workspace update:](/docs/schematics?topic=schematics-sch-display-wks&interface=api#verify-wks-list-api)

* [Displaying the workspace list with Terraform](/docs/schematics?topic=schematics-sch-display-wks&interface=terraform#list-wks-terraform)

* [Next steps](/docs/schematics?topic=schematics-sch-display-wks&interface=terraform#sch-list-wks-nextsteps)

[Deleting a {{site.data.keyword.bpshort}} workspace and its resources](/docs/schematics?topic=schematics-sch-delete-wks#sch-delete-wks)

* [Before you begin](/docs/schematics?topic=schematics-sch-delete-wks#prerequisites-delete)

* [Deleting the workspace through UI](/docs/schematics?topic=schematics-sch-delete-wks&interface=ui#delete-wks-ui)

    * [Verifying workspace delete](/docs/schematics?topic=schematics-sch-delete-wks&interface=ui#verify-wks-delete-ui)

* [Deleting the workspace through CLI](/docs/schematics?topic=schematics-sch-delete-wks&interface=cli#delete-wks-cli)

    * [Verifying workspace delete](/docs/schematics?topic=schematics-sch-delete-wks&interface=cli#verify-wks-delete-cli)

* [Deleting the workspace through API](/docs/schematics?topic=schematics-sch-delete-wks&interface=api#delete-wks-api)

* [Deleting the workspace with Terraform](/docs/schematics?topic=schematics-sch-delete-wks&interface=terraform#delete-wks-terraform)

* [Next steps](/docs/schematics?topic=schematics-sch-delete-wks&interface=terraform#sch-delete-wks-nextsteps)

[Downloading {{site.data.keyword.bpshort}} workspace job files and state files](/docs/schematics?topic=schematics-job-download#job-download)

* [Workspace job execution](/docs/schematics?topic=schematics-job-download#wks-job-execution)

* [Note](/docs/schematics?topic=schematics-job-download#job-note)

[Stopping or terminating running {{site.data.keyword.bpshort}} jobs](/docs/schematics?topic=schematics-interrupt-job#interrupt-job)

* [Stop job types](/docs/schematics?topic=schematics-interrupt-job#interrupt-types)

* [Canceling a job](/docs/schematics?topic=schematics-interrupt-job#cancelling)

* [Stopping a running job using the UI](/docs/schematics?topic=schematics-interrupt-job&interface=ui#stop-job-ui)

* [Stopping a running job using the CLI](/docs/schematics?topic=schematics-interrupt-job&interface=cli#stop-job-cli)

* [Stopping a running job through API](/docs/schematics?topic=schematics-interrupt-job&interface=api#stop-job-api)

    * [Syntax to stop running jobs](/docs/schematics?topic=schematics-interrupt-job&interface=api#stop-jobs-api)

* [Reviewing the {{site.data.keyword.bpshort}} job details](/docs/schematics?topic=schematics-interrupt-job&interface=api#sch-job-logs)

[Understanding {{site.data.keyword.bpshort}} workspace operational states](/docs/schematics?topic=schematics-wks-state#wks-state)

* [Workspace state overview](/docs/schematics?topic=schematics-wks-state#states-overview)

* [Workspace state diagram and manipulative job](/docs/schematics?topic=schematics-wks-state#workspace-state-diagram)

* [Creating an auto deployment to the {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-wks-state#sch-create-deploy-to-schematics)

* [Reviewing the {{site.data.keyword.bpshort}} job details](/docs/schematics?topic=schematics-wks-state#job-state-logs)


### Managing resources
{: #sitemap_managing_resources}


[Displaying Terraform managed resources](/docs/schematics?topic=schematics-resource-features#resource-features)

[Deploying resources in a specific region or across multiple regions](/docs/schematics?topic=schematics-multi-region-deployment#multi-region-deployment)

* [Deploying services in a specific region](/docs/schematics?topic=schematics-multi-region-deployment#single-region)

* [Deploying services across regions](/docs/schematics?topic=schematics-multi-region-deployment#across-regions)

[Using Terraform templates and modules in the repositories](/docs/schematics?topic=schematics-download-modules-pvt-git#download-modules-pvt-git)

* [Using private modules with templates](/docs/schematics?topic=schematics-download-modules-pvt-git#netrc-example)

[Managing resources with {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-manage-lifecycle#manage-lifecycle)

* [Deploying your resources](/docs/schematics?topic=schematics-manage-lifecycle&interface=ui#deploy-resources)

    * [Before you begin](/docs/schematics?topic=schematics-manage-lifecycle&interface=ui#deploy-resources-prereq)

    * [To deploy your resources](/docs/schematics?topic=schematics-manage-lifecycle&interface=ui#to-deploy-resources)

* [Updating your resources](/docs/schematics?topic=schematics-manage-lifecycle&interface=ui#update-resources)

* [Managing drift between your cloud environment and Terraform configuration](/docs/schematics?topic=schematics-manage-lifecycle&interface=ui#drift-report)

* [Reviewing resource and deployment details](/docs/schematics?topic=schematics-manage-lifecycle&interface=ui#review-logs)

* [Removing your resources](/docs/schematics?topic=schematics-manage-lifecycle&interface=ui#destroy-resources)

* [Deploying your resources through CLI](/docs/schematics?topic=schematics-manage-lifecycle&interface=cli#deploy-resources-cli)

* [Updating your resources through CLI](/docs/schematics?topic=schematics-manage-lifecycle&interface=cli#update-resources-cli)

* [Managing drift between your cloud environment and Terraform configuration through CLI](/docs/schematics?topic=schematics-manage-lifecycle&interface=cli#drift-report-cli)

* [Reviewing resource and deployment details through CLI](/docs/schematics?topic=schematics-manage-lifecycle&interface=cli#review-logs-cli)

* [Removing your resources through CLI](/docs/schematics?topic=schematics-manage-lifecycle&interface=cli#destroy-resources-cli)

[Detecting drift in your {{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-drift-note#drift-note)

* [Example drift scenario](/docs/schematics?topic=schematics-drift-note#drift-scenario)

* [Drift detection in {{site.data.keyword.cloud_notm}}](/docs/schematics?topic=schematics-drift-note#drift-in-ibm)

* [Drift detection using the UI](/docs/schematics?topic=schematics-drift-note&interface=ui#drift-ui)

    * [Viewing detect drift logs using the UI](/docs/schematics?topic=schematics-drift-note&interface=ui#drift-view-ui)

* [Drift detection using the CLI](/docs/schematics?topic=schematics-drift-note&interface=cli#drift-cli)

    * [Creating and viewing the detect drift logs using the CLI](/docs/schematics?topic=schematics-drift-note&interface=cli#drift-view-cli)

* [Creating and viewing the detect drift through API](/docs/schematics?topic=schematics-drift-note&interface=api#drift-api)

[Sharing remote state and access across {{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-remote-state#remote-state)

* [Accessing workspace state and outputs](/docs/schematics?topic=schematics-remote-state#data-sources)

[Terraform version support and deprecation in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-tf-version)

* [{{site.data.keyword.bpshort}} Terraform deprecation lifecycle](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-phase)

    * [Terraform maintenance and fixes](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-maintenance)

    * [Restrict workspace creation](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-wks-create)

    * [Restrict workspace execution](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-wks-execute)

* [Deprecation Schedule](/docs/schematics?topic=schematics-deprecate-tf-version#deprecate-timeline)

* [User actions](/docs/schematics?topic=schematics-deprecate-tf-version#user-action)

[Upgrading a {{site.data.keyword.bpshort}} workspace to a new Terraform version](/docs/schematics?topic=schematics-migrating-terraform-version#migrating-terraform-version)

* [Upgrading the Terraform template version 1.x and higher](/docs/schematics?topic=schematics-migrating-terraform-version#terraform-version-upgrade1x)

    * [Updating the workspace Terraform 1.x version](/docs/schematics?topic=schematics-migrating-terraform-version#terraform-version-upgrade1x-process)

* [Upgrading the Terraform template version 0.x to 1.x](/docs/schematics?topic=schematics-migrating-terraform-version#terraform-version-upgrade0x)

* [Upgrading a Terraform v0.12 workspace to v0.13](/docs/schematics?topic=schematics-migrating-terraform-version#migrate-steps12)

* [Upgrade Terraform template from `v0.13` and higher to `v1.0`](/docs/schematics?topic=schematics-migrating-terraform-version#upgrade-13-to10)

[Downloading compact Git repositories in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-compact-download#compact-download)

* [Using compact download](/docs/schematics?topic=schematics-compact-download#compact-active)

* [Note](/docs/schematics?topic=schematics-compact-download#compact-note)

[Destroying {{site.data.keyword.cloud_notm}} resources in a {{site.data.keyword.bpshort}} workspace](/docs/schematics?topic=schematics-sch-destroy-wks#sch-destroy-wks)

* [Before you begin](/docs/schematics?topic=schematics-sch-destroy-wks#prerequisites-destroy)

* [Destroying workspace resources using the UI](/docs/schematics?topic=schematics-sch-destroy-wks&interface=ui#destroy-wks-ui)

    * [Verifying a workspace destroy operation](/docs/schematics?topic=schematics-sch-destroy-wks&interface=ui#verify-wks-destroy-ui)

* [Destroying workspace resources using the CLI](/docs/schematics?topic=schematics-sch-destroy-wks&interface=cli#destroy-wks-cli)

    * [Verifying a workspace destroy operation](/docs/schematics?topic=schematics-sch-destroy-wks&interface=cli#verify-workspace-destroy-cli)

* [Destroying workspace resources using the  API](/docs/schematics?topic=schematics-sch-destroy-wks&interface=api#destroy-wks-api)

    * [Verifying a workspace destroy operation](/docs/schematics?topic=schematics-sch-destroy-wks&interface=api#verify-workspace-destroy-api)

* [destroying workspace resources with Terraform](/docs/schematics?topic=schematics-sch-destroy-wks&interface=terraform#destroy-wks-terraform)

* [Next steps](/docs/schematics?topic=schematics-sch-destroy-wks&interface=terraform#sch-destroy-wks-nextsteps)


### Logging and Monitoring
{: #sitemap_logging_and_monitoring}


[Activity tracking events for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-at_events#at_events)

* [Locations where activity tracking events are sent to {{site.data.keyword.atracker_full_notm}} hosted event search](/docs/schematics?topic=schematics-at_events#at-legacy-locations)

* [Locations where activity tracking events are sent by {{site.data.keyword.atracker_full_notm}}](/docs/schematics?topic=schematics-at_events#atracker-locations)

* [Viewing activity tracking events for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-at_events#at-viewing)

* [Launching {{site.data.keyword.logs_full_notm}}](/docs/schematics?topic=schematics-at_events#sc-log-launch-standalone)

* [List of platform events](/docs/schematics?topic=schematics-at_events#at_actions_platform)

    * [Terraform (Workspace) events](/docs/schematics?topic=schematics-at_events#schematics-wks-events)

    * [Ansible events](/docs/schematics?topic=schematics-at_events#schematics-action-events)

    * [Job events](/docs/schematics?topic=schematics-at_events#schematics-job-events)

* [Analyzing {{site.data.keyword.bpshort}} activity tracking events](/docs/schematics?topic=schematics-at_events#at_events_analyze)

    * [Creating a workspace](/docs/schematics?topic=schematics-at_events#at_analyze_wks)

[Logging for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-logging#logging)

* [Locations where logs are sent to {{site.data.keyword.logs_full_notm}}](/docs/schematics?topic=schematics-logging#la-legacy-locations)

* [Locations where logs are sent by {{site.data.keyword.logs_routing_full_notm}}](/docs/schematics?topic=schematics-logging#lr-locations)

* [Platform logs that are generated](/docs/schematics?topic=schematics-logging#log-platform)

* [Launching {{site.data.keyword.logs_full_notm}} from the Observability page](/docs/schematics?topic=schematics-logging#log-launch-standalone)

* [Fields by log type](/docs/schematics?topic=schematics-logging#log-fields)

[Monitoring {{site.data.keyword.bpshort}} metrics with {{site.data.keyword.cloud_notm}} Monitoring](/docs/schematics?topic=schematics-monitoring#monitoring)

* [Locations where metrics are generated](/docs/schematics?topic=schematics-monitoring#mon-locations)

* [Enabling platform metrics for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-monitoring#monitoring-enable)

* [Viewing metrics](/docs/schematics?topic=schematics-monitoring#monitoring-view)

    * [Launching and monitoring {{site.data.keyword.mon_full}} from the Observability page](/docs/schematics?topic=schematics-monitoring#monitoring-view-ob)

* [Creating a custom dashboard](/docs/schematics?topic=schematics-monitoring#create-dashboard)

* [{{site.data.keyword.bplong_notm}} metrics dictionary](/docs/schematics?topic=schematics-monitoring#monitoring-metrics-dictionary)

    * [`ibm_schematics_workspace_count`](/docs/schematics?topic=schematics-monitoring#wkspace-count)

    * [`ibm_schematics_workspace_actions_count`](/docs/schematics?topic=schematics-monitoring#wkspace-actions-count)

    * [`ibm_schematics_vulnerability_count`](/docs/schematics?topic=schematics-monitoring#wkspace-vulnerability-count)

[Estimating {{site.data.keyword.cloud_notm}} infrastructure costs with {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-cost-estimation#cost-estimation)

* [Viewing the infrastructure costs](/docs/schematics?topic=schematics-cost-estimation#cost-deploy)

* [Accepting the estimated cost](/docs/schematics?topic=schematics-cost-estimation#cost-accept)

[Managing location based access to {{site.data.keyword.cloud_notm}} catalog](/docs/schematics?topic=schematics-access-ibm-cloud-catalog#access-ibm-cloud-catalog)

* [Manage location settings in the catalog](/docs/schematics?topic=schematics-access-ibm-cloud-catalog#configure-location)

[Understanding {{site.data.keyword.bpshort}} job execution and queuing](/docs/schematics?topic=schematics-job-queue-process#job-queue-process)

* [About the {{site.data.keyword.bpshort}} job queue](/docs/schematics?topic=schematics-job-queue-process#about-job-queue)

* [Functioning of job queue](/docs/schematics?topic=schematics-job-queue-process#functions-job-queue)

* [When does the job enter into the pending queue?](/docs/schematics?topic=schematics-job-queue-process#pending-job-queue)

* [Job time out](/docs/schematics?topic=schematics-job-queue-process#job-queue-timeout)

[Specifying version constraints in {{site.data.keyword.bpshort}} workspaces](/docs/schematics?topic=schematics-version-constraints#version-constraints)

* [Overview of {{site.data.keyword.bpshort}} images and packaged Terraform providers](/docs/schematics?topic=schematics-version-constraints#schematics-image-ov)

* [Specifying version constraints for the Terraform CLI and Terraform providers](/docs/schematics?topic=schematics-version-constraints#version-constraints-terraform)

    * [Version constraints for the Terraform CLI](/docs/schematics?topic=schematics-version-constraints#tf-version-constraint)

    * [Version constraints for Terraform providers](/docs/schematics?topic=schematics-version-constraints#provider-version-contraint)

* [Specifying version constraints in Ansible](/docs/schematics?topic=schematics-version-constraints#version-constraints-ansible)


### Enhancing security
{: #sitemap_enhancing_security}


[Managing user access to {{site.data.keyword.bpshort}} by using IAM policies](/docs/schematics?topic=schematics-access#access)

* [Overview of {{site.data.keyword.bpshort}} service access roles and permissions](/docs/schematics?topic=schematics-access#access-roles)

* [Region-based access](/docs/schematics?topic=schematics-access#rba-role)

    * [Setting up region-based access to invite a user](/docs/schematics?topic=schematics-access#rba-access-setup)

* [{{site.data.keyword.bpshort}} Platform roles and service roles](/docs/schematics?topic=schematics-access#iam-platform-svc-roles)

    * [Platform roles](/docs/schematics?topic=schematics-access#iam-platform-roles)

    * [Service roles](/docs/schematics?topic=schematics-access#iam-service-roles)

* [Roles and permissions about {{site.data.keyword.bpshort}} offerings](/docs/schematics?topic=schematics-access#iam-roles-permission-schematics)

    * [Workspace permissions](/docs/schematics?topic=schematics-access#workspace-permissions)

    * [Action permissions](/docs/schematics?topic=schematics-access#action-permissions)

    * [Agent permissions](/docs/schematics?topic=schematics-access#agent-permissions)

    * [KMS permissions](/docs/schematics?topic=schematics-access#kms-permissions)

* [Setting up access for your users](/docs/schematics?topic=schematics-access#access-setup)

* [Manage the access tag in your account](/docs/schematics?topic=schematics-access#access-tag)

[Protecting {{site.data.keyword.bpshort}} with context-based restrictions](/docs/schematics?topic=schematics-access-control-cbr#access-control-cbr)

* [Managing CBR settings](/docs/schematics?topic=schematics-access-control-cbr#manage-cbr-settings)

* [Overview](/docs/schematics?topic=schematics-access-control-cbr#cbr-overview)

* [Understanding network zones](/docs/schematics?topic=schematics-access-control-cbr#cbr-network-zones)

    * [Creating network zones by using the CBR API](/docs/schematics?topic=schematics-access-control-cbr&interface=api#cbr-create-zones-api)

    * [Creating network zones by using the CBR UI](/docs/schematics?topic=schematics-access-control-cbr&interface=ui#cbr-create-zone-ui)

* [Understanding network rules](/docs/schematics?topic=schematics-access-control-cbr&interface=ui#cbr-network-rules)

    * [Create network rules by using the CBR API](/docs/schematics?topic=schematics-access-control-cbr&interface=api#cbr-create-rules-api)

    * [Creating network rules by using the CBR UI](/docs/schematics?topic=schematics-access-control-cbr&interface=ui#cbr-create-rules-ui)

* [Next steps](/docs/schematics?topic=schematics-access-control-cbr&interface=ui#cbr-next-steps)

[Using private endpoints to access {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-private-endpoints#private-endpoints)

* [Private service endpoints in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-private-endpoints#private-cse)

    * [Enable VRF and service endpoints for your account](/docs/schematics?topic=schematics-private-endpoints#private-network-prereqs)

    * [Connect to the {{site.data.keyword.bpshort}} private service endpoint](/docs/schematics?topic=schematics-private-endpoints#configure-private-network)

* [Virtual Private Endpoints Gateways for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-private-endpoints#endpoint-setup)

    * [Before you begin](/docs/schematics?topic=schematics-private-endpoints#endpoint-prereq)

    * [Adding Virtual Private Endpoint Gateways for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-private-endpoints#endpoint-add)

[Securing your {{site.data.keyword.bpshort}} data with encryption](/docs/schematics?topic=schematics-secure-data#secure-data)

* [How your data is stored and encrypted in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-secure-data#data-storage)

    * [Key deletion or disable](/docs/schematics?topic=schematics-secure-data#key-delete)

    * [Key enable or restore](/docs/schematics?topic=schematics-secure-data#key-enable)

* [What technical information is stored in {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-secure-data#ti-data)

* [Where is my information stored?](/docs/schematics?topic=schematics-secure-data#pi-location)

* [How is my information encrypted?](/docs/schematics?topic=schematics-secure-data#pi-encrypt)

* [How can I delete my information?](/docs/schematics?topic=schematics-secure-data#delete-data)

[Firewall access - allowed IP addresses](/docs/schematics?topic=schematics-allowed-ipaddresses#allowed-ipaddresses)

* [{{site.data.keyword.bpshort}} IP addresses](/docs/schematics?topic=schematics-allowed-ipaddresses#ipaddresses)

[Understanding data privacy and governance in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-data-privacy-and-governance#data-privacy-and-governance)

[General Data Protection Regulation (GDPR)](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#general-data-protection-regulation-gdpr)

* [How do you audit access to {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#how-do-i-audit-access-to-ibm-schematics)

* [Supporting classifications of personal data](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#supported-classifications-of-personal-data)

* [About user data](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#data-about-me)

* [Is the {{site.data.keyword.bpshort}} database encrypted?](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#is-our-ibm-schematics-database-encrypted)

* [Data locations](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#data-locations)

* [Service security](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#service-security)

* [Deletion of data](/docs/schematics?topic=schematics-general-data-protection-regulation-gdpr#deletion-of-data)

[Deleting your {{site.data.keyword.bpshort}} data and objects from {{site.data.keyword.cloud_notm}}](/docs/schematics?topic=schematics-delete-schematics-data-intro#delete-schematics-data-intro)

* [Scope](/docs/schematics?topic=schematics-delete-schematics-data-intro#delete-schematics-data-scope)

* [Deleting {{site.data.keyword.bpshort}} objects from UI](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=ui#delete-schematics-data-ui)

    * [Workspaces](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=ui#delete-schematics-data-wkscategory)

    * [Actions](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=ui#delete-schematics-data-actionscategory)

    * [Inventories](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=ui#delete-schematics-data-invcategory)

* [Deleting {{site.data.keyword.bpshort}} objects from CLI](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=cli#delete-schematics-data-cli)

    * [Workspaces](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=cli#delete-schematics-data-cliwks)

    * [Actions](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=cli#delete-schematics-data-cliactions)

    * [Inventories](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=cli#delete-schematics-data-cliinvcategory)

* [Deleting {{site.data.keyword.bpshort}} objects from API](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=api#delete-schematics-data-api)

    * [Workspaces](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=api#delete-schematics-data-apiwks)

    * [Actions](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=api#delete-schematics-data-apiactions)

    * [Inventories](/docs/schematics?topic=schematics-delete-schematics-data-intro&interface=api#delete-schematics-data-apicategory)


## Understanding high availability and disaster recovery for {{site.data.keyword.bpshort}}
{: #sitemap_understanding_high_availability_and_disaster_recovery_for_}


[Understanding high availability and disaster recovery for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-ha-dr#ha-dr)

* [High availability architecture](/docs/schematics?topic=schematics-ha-dr#ha-architecture)

    * [High availability features](/docs/schematics?topic=schematics-ha-dr#ha-features)

* [Disaster recovery architecture](/docs/schematics?topic=schematics-ha-dr#disaster-recovery-intro)

    * [Disaster recovery features](/docs/schematics?topic=schematics-ha-dr#dr-features)

    * [Planning for DR](/docs/schematics?topic=schematics-ha-dr#features-for-disaster-recovery)

* [Backup and restore customer-provided feature](/docs/schematics?topic=schematics-ha-dr#feature-backup-restore-feature)

    * [Live synchorization](/docs/schematics?topic=schematics-ha-dr#features-live-sync-feature)

* [Your responsibilities for HA and DR](/docs/schematics?topic=schematics-ha-dr#feature-responsibilities)

* [Recovery time objective (RTO) and recovery point objective (RPO)](/docs/schematics?topic=schematics-ha-dr#rto-rpo-features)

* [Change management](/docs/schematics?topic=schematics-ha-dr#change-management)

* [How {{site.data.keyword.IBM_notm}} supports disaster recovery planning](/docs/schematics?topic=schematics-ha-dr#ibm-disaster-recovery)

    * [How {{site.data.keyword.IBM_notm}} recovers from zone failures](/docs/schematics?topic=schematics-ha-dr#ibm-zone-failure)

    * [How {{site.data.keyword.IBM_notm}} recovers from regional failures](/docs/schematics?topic=schematics-ha-dr#ibm-regional-failure)

* [How {{site.data.keyword.IBM_notm}} maintains services](/docs/schematics?topic=schematics-ha-dr#ibm-service-maintenance)


## Understanding your responsibilities when using {{site.data.keyword.bpshort}}
{: #sitemap_understanding_your_responsibilities_when_using_}


[Understanding your responsibilities when using {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-sc-responsibilities#sc-responsibilities)

* [Incident and operations management](/docs/schematics?topic=schematics-sc-responsibilities#incident-ops-mgt)

* [Change management](/docs/schematics?topic=schematics-sc-responsibilities#change-mgt)

* [Identity and access management](/docs/schematics?topic=schematics-sc-responsibilities#iam)

* [Security and regulation compliance](/docs/schematics?topic=schematics-sc-responsibilities#security-reg-compliance)

* [Disaster recovery](/docs/schematics?topic=schematics-sc-responsibilities#disaster-recovery)


## API reference
{: #sitemap_api_reference}


[IBM Cloud Schematics API](https://cloud.ibm.com/apis/schematics){: external}


## IBM Cloud Schematics CLI
{: #sitemap_ibm_cloud_schematics_cli}


[{{site.data.keyword.bplong_notm}} CLI](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-cli-reference)

* [Before you begin](/docs/schematics?topic=schematics-schematics-cli-reference#cli-prerequisites)

* [Actions commands](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-action-commands)

    * [`ibmcloud schematics action create`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-create-action)

    * [`ibmcloud schematics action update`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-update-action)

    * [`ibmcloud schematics action get`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-get-action)

    * [`ibmcloud schematics action list`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-list-action)

    * [`ibmcloud schematics action delete`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-delete-action)

    * [`ibmcloud schematics action upload`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-upload-action)

* [Actions Job commands](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-job-commands)

    * [`ibmcloud schematics job run`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-run-job)

    * [`ibmcloud schematics job update`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-update-job)

    * [`ibmcloud schematics job get`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-get-job)

    * [`ibmcloud schematics job list`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-list-job)

    * [`ibmcloud schematics job logs`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-logs-job)

    * [`ibmcloud schematics job delete`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-delete-job)

* [Agents commands](/docs/schematics?topic=schematics-schematics-cli-reference#agents-cmd)

    * [`ibmcloud schematics agent create`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-create)

    * [`ibmcloud schematics agent delete`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-delete)

    * [`ibmcloud schematics agent deploy`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-apply)

    * [`ibmcloud schematics agent destroy`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-destroy)

    * [`ibmcloud schematics agent get`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-get)

    * [`ibmcloud schematics agent health`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-health)

    * [`ibmcloud schematics agent list`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-list)

    * [`ibmcloud schematics agent update`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-update)

    * [`ibmcloud schematics agent validate`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-agent-plan)

* [Agents policy commands](/docs/schematics?topic=schematics-schematics-cli-reference#policy-cmd)

    * [`ibmcloud schematics policy create`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-policy-create)

    * [`ibmcloud schematics policy delete`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-policy-delete)

    * [`ibmcloud schematics policy get`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-policy-get)

    * [`ibmcloud schematics policy list`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-policy-list)

    * [`ibmcloud schematics policy update`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-policy-update)

* [Configure BYOK or KYOK commands](/docs/schematics?topic=schematics-schematics-cli-reference#kms-commands)

    * [Before you begin](/docs/schematics?topic=schematics-schematics-cli-reference#key-prerequisites)

    * [`ibmcloud schematics kms instance ls`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-kms-list)

    * [`ibmcloud schematics kms enable`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-kms-enable)

    * [`ibmcloud schematics kms info`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-kms-info)

* [General commands](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-general-commands)

    * [`ibmcloud schematics help`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-help-cmd)

    * [`ibmcloud schematics version`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-version)

* [Inventory commands](/docs/schematics?topic=schematics-schematics-cli-reference#inv-commands)

    * [`ibmcloud schematics inventory create`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-create-inv)

    * [`ibmcloud schematics inventory delete`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-delete-inventory)

    * [`ibmcloud schematics inventory get`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-get-inv)

    * [`ibmcloud schematics inventory list`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-list-inv)

    * [`ibmcloud schematics inventory update`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-update-inv)

* [Inventory resource query commands](/docs/schematics?topic=schematics-schematics-cli-reference#rq-commands)

    * [`ibmcloud schematics resource query create`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-create-rq)

    * [`ibmcloud schematics resource query delete`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-delete-resource-query)

    * [`ibmcloud schematics resource query get`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-get-rq)

    * [`ibmcloud schematics resource query list`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-list-rq)

    * [`ibmcloud schematics resource query update`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-update-rq)

* [Workspace commands](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-commands)

    * [`ibmcloud schematics workspace action`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-action)

    * [`ibmcloud schematics workspace delete`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-delete)

    * [`ibmcloud schematics workspace get`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-get)

    * [`ibmcloud schematics workspace import`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-import)

    * [`ibmcloud schematics workspace list`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-list)

    * [`ibmcloud schematics workspace new`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-new)

    * [`ibmcloud schematics refresh`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-refresh)

    * [`ibmcloud schematics state list`](/docs/schematics?topic=schematics-schematics-cli-reference#state-list)

    * [`ibmcloud schematics workspace taint`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-taint)

    * [`ibmcloud schematics workspace untaint`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-untaint)

    * [`ibmcloud schematics workspace update`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-update)

    * [`ibmcloud schematics workspace update variables`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-update-variables)

    * [`ibmcloud schematics workspace upload`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-upload)

* [Workspace job commands](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-resource-commands)

    * [`ibmcloud schematics apply`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-apply)

    * [`ibmcloud schematics destroy`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-destroy)

    * [`ibmcloud schematics logs`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-logs)

    * [`ibmcloud schematics output`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-output2)

    * [`ibmcloud schematics plan`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-plan)

* [Workspace stop commands](/docs/schematics?topic=schematics-schematics-cli-reference#stop-cmds)

    * [`ibmcloud schematics workspace job stop`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-stop-job)

* [Workspace state file commands](/docs/schematics?topic=schematics-schematics-cli-reference#state-file-cmds)

    * [`ibmcloud schematics state pull`](/docs/schematics?topic=schematics-schematics-cli-reference#state-pull)

    * [`ibmcloud schematics workspace state show`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-workspace-show)

    * [`ibmcloud schematics workspace state mv`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-wks_statemv)

    * [`ibmcloud schematics workspace state rm`](/docs/schematics?topic=schematics-schematics-cli-reference#schematics-wks_staterm)

* [Workspace Terraform commands](/docs/schematics?topic=schematics-schematics-cli-reference#tf-cmds)

    * [Terraform commands](/docs/schematics?topic=schematics-schematics-cli-reference#cmds)

* [CLI version history](/docs/schematics?topic=schematics-schematics-cli-reference#cli_version-releases)


## Understanding security and compliance
{: #sitemap_understanding_security_and_compliance}


[Understanding security and data protection in {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-security#security)

* [Secure access control](/docs/schematics?topic=schematics-security#secure-access-control)

[Understanding compliance with Schematics](/docs/schematics?topic=schematics-compliance#compliance)

* [Available goals for {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-compliance#schematics-available-goals)

* [General Data Protection Regulation (GDPR) readiness](/docs/schematics?topic=schematics-compliance#compliance-gdpr)

* [Privacy shield](/docs/schematics?topic=schematics-compliance#compliance-privacy)

* [International Organization for Standardization (ISO)](/docs/schematics?topic=schematics-compliance#international-organization-for-standardization-iso)

* [SOC 2 Type 2 Certification](/docs/schematics?topic=schematics-compliance#soc-2-type-2-certification)


## Understanding data portability in {{site.data.keyword.bplong_notm}}
{: #sitemap_understanding_data_portability_in_}


[Understanding data portability in {{site.data.keyword.bplong_notm}}](/docs/schematics?topic=schematics-data-portability#data-portability)

* [Responsibilities](/docs/schematics?topic=schematics-data-portability#data-portability-responsibilities)

* [Data export procedures](/docs/schematics?topic=schematics-data-portability#data-portability-procedures)

* [Exported data formats](/docs/schematics?topic=schematics-data-portability#data-portability-data-formats)

* [Data ownership](/docs/schematics?topic=schematics-data-portability#data-portability-ownership)


## Schematics SDKs
{: #sitemap_schematics_sdks}


[Using {{site.data.keyword.bpshort}} SDKs to automate IaC in your applications](/docs/schematics?topic=schematics-schematics-sdks#schematics-sdks)

[IBM Cloud Schematics Go SDK](https://github.com/IBM/schematics-go-sdk/blob/main/README.md){: external}

[IBM Cloud Schematics Java Admin SDK](https://github.com/IBM/schematics-java-sdk/blob/main/README.md){: external}

[IBM Cloud Schematics Node Admin SDK](https://github.com/IBM/schematics-node-sdk/blob/main/README.md){: external}

[IBM Cloud Schematics Python Admin SDK](https://github.com/IBM/schematics-python-sdk/blob/main/README.md){: external}


## Ansible
{: #sitemap_ansible}


[Ansible documentation](https://docs.ansible.com/projects/ansible/latest/index.html){: external}


## Understanding the {{site.data.keyword.bpshort}} worker runtime and job pods
{: #sitemap_understanding_the_worker_runtime_and_job_pods}


[Understanding the {{site.data.keyword.bpshort}} worker runtime and job pods](/docs/schematics?topic=schematics-sch-utilities#sch-utilities)

* [Runtime-terraform-job image](/docs/schematics?topic=schematics-sch-utilities#sch-runtime-tf-job)

* [Runtime-ansible-job image](/docs/schematics?topic=schematics-sch-utilities#sch-runtime-ansible-job)


## Reviewing {{site.data.keyword.bpshort}} service locations and endpoints
{: #sitemap_reviewing_service_locations_and_endpoints}


[Reviewing {{site.data.keyword.bpshort}} service locations and endpoints](/docs/schematics?topic=schematics-locations#locations)

* [Where can I create and run {{site.data.keyword.bpshort}} workspaces?](/docs/schematics?topic=schematics-locations#where-wks-created)

* [Where do my {{site.data.keyword.bpshort}} actions run?](/docs/schematics?topic=schematics-locations#where-do-locations-run)

* [Where is my {{site.data.keyword.bpshort}} and template data stored?](/docs/schematics?topic=schematics-locations#where-is-data-stored)

* [Where are my Cloud resources provisioned?](/docs/schematics?topic=schematics-locations#where-are-resources-provisioned)


## Reviewing {{site.data.keyword.bpshort}} adoption considerations and limits
{: #sitemap_reviewing_adoption_considerations_and_limits}


[Reviewing {{site.data.keyword.bpshort}} adoption considerations and limits](/docs/schematics?topic=schematics-schematics-limitations#schematics-limitations)

* [Differences to native Terraform](/docs/schematics?topic=schematics-schematics-limitations#terraform-vs-schematics)

    * [Do I need to provide an {{site.data.keyword.cloud_notm}} API key in the `provider` block?](/docs/schematics?topic=schematics-schematics-limitations#provider-block)

    * [Can I use my local `terraform.tfvars` file?](/docs/schematics?topic=schematics-schematics-limitations#terraformtfvars)

    * [Is Terraform remote state supported?](/docs/schematics?topic=schematics-schematics-limitations#tf-remote-state)

    * [Why do local-exec and remote-exec provisioner terminate after 30 minutes?](/docs/schematics?topic=schematics-schematics-limitations#local-remote-exec)

* [What is the use of refresh token header?](/docs/schematics?topic=schematics-schematics-limitations#refresh-token)

* [Git repo restrictions](/docs/schematics?topic=schematics-schematics-limitations#git-restrictions)

* [Cost estimate](/docs/schematics?topic=schematics-schematics-limitations#cost-restrictions)


## High availability and disaster recovery for {{site.data.keyword.bpshort}}
{: #sitemap_high_availability_and_disaster_recovery_for_}


[High availability and disaster recovery for {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-high-availability#high-availability)


## Understanding {{site.data.keyword.bpshort}} notices in IBM Cloud documentation
{: #sitemap_understanding_notices_in_ibm_cloud_documentation}


[Understanding {{site.data.keyword.bpshort}} notices in IBM Cloud documentation](/docs/schematics?topic=schematics-schematics-notices#schematics-notices)

* [Creative Commons Attribution 3.0](/docs/schematics?topic=schematics-schematics-notices#CC-BY-3.0)

* [Creative Commons Attribution 4.0](/docs/schematics?topic=schematics-schematics-notices#CC-BY-4.0)

* [Creative Commons Attribution Share Alike 1.0 Generic](/docs/schematics?topic=schematics-schematics-notices#CC-BY-SA-1.0)

* [Creative Commons Attributions Share Alike 2.0 Generic](/docs/schematics?topic=schematics-schematics-notices#CC-BY-SA-2.0)

* [Creative Commons Attribution 2.5 Generic](/docs/schematics?topic=schematics-schematics-notices#CC-BY-SA-2.5)

* [Creative Commons Attribution Share Alike 3.0 Generic](/docs/schematics?topic=schematics-schematics-notices#CC-BY-SA-3.0)

* [Creative Commons Attribution Share Alike 4.0 Generic](/docs/schematics?topic=schematics-schematics-notices#CC-BY-SA-4.0)


## Getting help and support for {{site.data.keyword.cloud_notm}} {{site.data.keyword.bpshort}}
{: #sitemap_getting_help_and_support_for_}


[Getting help and support for {{site.data.keyword.cloud_notm}} {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-schematics-help#schematics-help)

* [Providing support case details](/docs/schematics?topic=schematics-schematics-help#support-case-details)


## FAQs
{: #sitemap_faqs}


[Ansible and actions FAQs for {{site.data.keyword.cloud_notm}} {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-actions-faq#actions-faq)

* [Are Classic VSIs supported for use with actions?](/docs/schematics?topic=schematics-actions-faq#Classic-vsi-faq)

* [What network configuration is suggested for use with actions?](/docs/schematics?topic=schematics-actions-faq#network-faq)

* [Why does the SSH connection fail with static inventory files?](/docs/schematics?topic=schematics-actions-faq#ssh-faq)

* [Why does my action job display a DEPRECATION WARNING message?](/docs/schematics?topic=schematics-actions-faq#deprecation-warn-faq)

* [How can I resolve that might not run action error while provisioning `WinRM` by using {{site.data.keyword.bpshort}} action?](/docs/schematics?topic=schematics-actions-faq#winrm-faq)

* [When are new Terraform and Ansible versions added to {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-actions-faq#new-versions)

* [Can I run Ansible playbooks with {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-actions-faq#ansible-playbooks)

[Extensions and agents FAQs for {{site.data.keyword.cloud_notm}} {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-faqs-agent#faqs-agent)

* [What are the updates in the GA agent release?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-update)

* [What are the costs of installing and using agents?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-cost)

* [Is it possible to install more than one Agent on a cluster?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-install)

* [What Terraform versions are supported with agents?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-terraform-versions)

* [Why does workspace execution fail with `terraformx.x: executable file not found in $PATH`](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-terraform-version-old)

* [What type of jobs can be run in an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-jobs)

* [How can I see the {{site.data.keyword.bpshort}} job results and logs for the jobs running on an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-workload)

* [What is the minimum cluster configuration required in Agent release?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-min-cluster)

* [How many workspaces can be assigned to an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-min-wks)

* [How many jobs can run in parallel on an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-min-job)

* [What is the default polling interval for agents?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-poll-interval)

* [Are there execution timeout limits when working with agents?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-timeout)

* [What is the difference between `agent-location` and `location` flag in agent service?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-diff-location)

* [Can an agent run workspace jobs that are associated with different resource groups?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-diff-rg)

* [Can an agent work with workspaces and actions belonging to different {{site.data.keyword.bpshort}} regions?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-diff-region)

* [Is it possible to use an agent to execute jobs for multiple accounts?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-register)

* [Can an existing workspace run jobs on an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-conf)

* [What IAM permissions is needed to deploy an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-permission)

* [Can I inject self signed or TLS certificates in {{site.data.keyword.containerlong_notm}} pod or container trusted CA root certificate store during agent runtime?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-cert)

* [What attributes of workspaces or actions are used to dynamically select a target agent for execution](/docs/schematics?topic=schematics-faqs-agent#agent-dynamic-attribute)

* [How can I enable debug mode in an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-debugmode)

* [Can I upgrade an agent beta version to an agent General Availability (GA) version?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-upgrade)

* [Are {{site.data.keyword.bpshort}} Agent the same as Terraform cloud agents?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-terraform-agent)

* [Do the agents run on {{site.data.keyword.cloud_notm}} cloud resources?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-run)

* [What are the minimum cluster configurations needed to support 30 jobs on the {{site.data.keyword.bpshort}} agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-min-cluster-conf)

* [How can a user identify the job is created by an agent?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-job-id)

* [Is it possible that a workspace is created by an agent and still do not have a reference in the workspace job log?](/docs/schematics?topic=schematics-faqs-agent#faqs-agent-wks-job)

* [Can {{site.data.keyword.bpshort}} Agent establish a connection with the private Git instance?](/docs/schematics?topic=schematics-faqs-agent#faqs-git-instance-cert)

* [Can {{site.data.keyword.bpshort}} Agent update a connection with the private Git instance?](/docs/schematics?topic=schematics-faqs-agent#faqs-git-instance-update)

[General FAQs about {{site.data.keyword.cloud_notm}} {{site.data.keyword.bpshort}} and how it works](/docs/schematics?topic=schematics-general-faq#general-faq)

* [What is {{site.data.keyword.bplong_notm}} and how does it work?](/docs/schematics?topic=schematics-general-faq#what-is-schematics)

* [What is Infrastructure as Code?](/docs/schematics?topic=schematics-general-faq#what-is-iac)

* [Can I use Terraform IBM Modules with {{site.data.keyword.bpshort}} to provision the required infrastructure?](/docs/schematics?topic=schematics-general-faq#use-terraform-ibm-modules)

* [What is the cost charged for using {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-general-faq#charges)

* [How do I save files between operations?](/docs/schematics?topic=schematics-general-faq#saving-files)

* [Job failures due to files removed or missing from workspace, or actions (Ansible) template repos](/docs/schematics?topic=schematics-general-faq#missing-files)

* [Files that are removed using from Terraform, or Ansible template repos](/docs/schematics?topic=schematics-general-faq#clone-file-extension)

* [Is the use of `symlinks` supported in Git repos?](/docs/schematics?topic=schematics-general-faq#symlinks-ws)

* [Is the use of Git submodules supported in Git repos or TGZ files?](/docs/schematics?topic=schematics-general-faq#git-submodules-ws)

* [Is there a rate limit?](/docs/schematics?topic=schematics-general-faq#rate-limit)

* [Why are jobs waits in a run queue?](/docs/schematics?topic=schematics-general-faq#job-queue-faq)

* [How do I generate IAM access token, if client ID `bx` is used?](/docs/schematics?topic=schematics-general-faq#createworkspace-generate-tokens)

* [How to rectify failed to clone Git repository, might not find remote reference or heads or master most likely invalid branch name is passed?](/docs/schematics?topic=schematics-general-faq#template-errors)

* [Can you increase the timeout for null-exec and remote-exec resource?](/docs/schematics?topic=schematics-general-faq#timeout-null-resource)

* [How can I save user-defined files by the Terraform modules and use them across multiple Terraform commands?](/docs/schematics?topic=schematics-general-faq#persist-file)

* [How do I identify the best way to synchronize a deleted resource with the Terraform state?](/docs/schematics?topic=schematics-general-faq#sync-delresource-terraform)

* [How do I overcome the request that exceeds the Cluster resource quota of '100' for the account in any region?](/docs/schematics?topic=schematics-general-faq#clusterquota-warn-faq)

* [While creating Red Hat OpenShift or Kubernetes resources, can I tune the 90-minute time out to higher?](/docs/schematics?topic=schematics-general-faq#resourcetimeout-warn-faq)

* [How can I rectify the 403 Error while validating the location in the global catalog account?](/docs/schematics?topic=schematics-general-faq#global-setting-location)

* [Can I start or stop the {{site.data.keyword.vsi_is_short}} based on tags and through scheduler or cron job?](/docs/schematics?topic=schematics-general-faq#vm-tags-faq)

* [Might I create a worker node in an existing worker node pool?](/docs/schematics?topic=schematics-general-faq#workernode-kubernetes-faq)

* [Where can I view the list of public and private allowed IP addresses of `us-south`, `us-east`, `eu-gb`, and `eu-de` regions?](/docs/schematics?topic=schematics-general-faq#privateip-workspace-faq)

* [Can I manually add, or remove a resource from the service dashboard directly?](/docs/schematics?topic=schematics-general-faq#add-remove-resource-faq)

* [What changes can I make to my resources?](/docs/schematics?topic=schematics-general-faq#resource-faq)

* [How can I compare the required state of my cloud resources against the actual state of my resources?](/docs/schematics?topic=schematics-general-faq#required-resource-state-faq)

* [What are the deviations that cannot be detected?](/docs/schematics?topic=schematics-general-faq#edit-resource-faq)

* [How must I remove resources with {{site.data.keyword.bplong_notm}}?](/docs/schematics?topic=schematics-general-faq#remove-resource-faq)

* [What happens if I choose to delete my resource directly from the resource dashboard?](/docs/schematics?topic=schematics-general-faq#delete-resource-directly-faq)

* [Does {{site.data.keyword.bpshort}} support `ibmcloud terraform` command?](/docs/schematics?topic=schematics-general-faq#ibmcloud-terraform-cmd-faq)

* [Can I access a private network through {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-general-faq#private-endpoint-faq)

* [How can I resolve the error message when connecting to Bastion host IP addresses through {{site.data.keyword.bplong_notm}}?](/docs/schematics?topic=schematics-general-faq#bastion-ipaddress-faq)

* [How do I create a cluster by using Terraform on {{site.data.keyword.cloud_notm}} environment?](/docs/schematics?topic=schematics-general-faq#newcluster-workspace-faq)

* [Can I always set Terraform to use the current or default version?](/docs/schematics?topic=schematics-general-faq#terraform-defaultversion-faq)

* [If I set `type: = terraform_v1.4` in the JSON file as shown in the code block, does `Terraform version 1.4` continue to use even if `Terraform version 2.0` or higher releases?](/docs/schematics?topic=schematics-general-faq#terraform-type-faq)

* [Can I specify only the provider version in the version parameter? Or is it mandatory to provide the required_version parameter in the versions.tf file?](/docs/schematics?topic=schematics-general-faq#terraform-reqparam-faq)

* [What is the difference between delete and destroy in {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-general-faq#faq-delete-destroy)

* [Can I delete and destroy operation as one step?](/docs/schematics?topic=schematics-general-faq#faq-delete-destroy-operation)

* [What is a resource group and how does it help me organize my team?](/docs/schematics?topic=schematics-general-faq#faq-rg-team)

* [What is the benefit of using IAM access group?](/docs/schematics?topic=schematics-general-faq#faq-iam-accessgrp-benefit)

* [What are the steps to create and restrict the fine-grained and classic personal access tokens (PAT)?](/docs/schematics?topic=schematics-general-faq#faq-pat)

* [Can I run the `terraform init -backend-config="KEY=VALUE"` option through CLI?](/docs/schematics?topic=schematics-general-faq#faq-tf-backend)

* [When do you specify the GitHub master or subdirectory branch?](/docs/schematics?topic=schematics-general-faq#gitbranch-faq)

* [Can you configure the activeness of the {{site.data.keyword.bpshort}} API call?](/docs/schematics?topic=schematics-general-faq#http-api-call)

* [Does {{site.data.keyword.bpshort}} support region-based access?](/docs/schematics?topic=schematics-general-faq#rba-faq-access)

* [Does Workspace and Action support {{site.data.keyword.secrets-manager_short}}?](/docs/schematics?topic=schematics-general-faq#secmgr-faq)

* [Why are `eval` and `uname` commands being restricted?](/docs/schematics?topic=schematics-general-faq#eval-restrict-faq)

* [How do `eval` and `uname` command restriction affect existing scripts and automation?](/docs/schematics?topic=schematics-general-faq#evalcmd-faq)

* [What alternative solutions can replace `eval` and `uname` commands?](/docs/schematics?topic=schematics-general-faq#evalcmd-alt-faq)

* [Does the change of `eval` and `uname` commands impact Terraform execution within {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-general-faq#evalcmd-impact-faq)

* [What are the endpoints supported by {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-general-faq#sch-endpoint-faq)

[Terraform and workspaces FAQs for {{site.data.keyword.cloud_notm}} {{site.data.keyword.bpshort}}](/docs/schematics?topic=schematics-workspaces-faq#workspaces-faq)

* [Does {{site.data.keyword.bpfull_notm}} support multiple Terraform provider versions?](/docs/schematics?topic=schematics-workspaces-faq#provider-versions)

* [How do I update the Terraform version](/docs/schematics?topic=schematics-workspaces-faq#migrate-terraform-v11)

* [How do I `pull latest` code from a Git repo by using the command line?](/docs/schematics?topic=schematics-workspaces-faq#latestcode-workspace-commandline)

* [What tools and utilities are used in the runtime?](/docs/schematics?topic=schematics-workspaces-faq#schematics-tools)

* [How can I fix Git token issues when creating workspaces by using the CLI](/docs/schematics?topic=schematics-workspaces-faq#create-workspace-cli-tokens)

* [How do I fix authorization issues when creating or updating a workspace?](/docs/schematics?topic=schematics-workspaces-faq#workspace-auth)

* [How can I use Terraform IBM Modules with {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-workspaces-faq#terraform-ibm-modules)

* [What are the benefits of using Terraform IBM Modules?](/docs/schematics?topic=schematics-workspaces-faq#terraform-ibm-modules-benefits)

* [How to use {{site.data.keyword.bpshort}} services with a test ID?](/docs/schematics?topic=schematics-workspaces-faq#global-catalog-faq)

* [How to limit Git repo folder cloning](/docs/schematics?topic=schematics-workspaces-faq#compact-faq)

* [How to delete a workspace when the delete fails?](/docs/schematics?topic=schematics-workspaces-faq#clusterdeletion-warn-faq)

* [What is the best way to deploy a Helm chart by using credentials or secrets?](/docs/schematics?topic=schematics-workspaces-faq#gherepo-warn-faq)

* [How to address job failures that are caused by maintenance activities?](/docs/schematics?topic=schematics-workspaces-faq#impact-downtime-workspace)

* [How do you set the Git release tag?](/docs/schematics?topic=schematics-workspaces-faq#releasetag-warn-faq)

* [Why do I get a 403 error instead of a 404 error when using an invalid workspace ID?](/docs/schematics?topic=schematics-workspaces-faq#invalidwspid-warn-faq)

* [How can I enable Terraform debug logging](/docs/schematics?topic=schematics-workspaces-faq#terraform-debug-ibmcli)

* [How can I import Cloud resources into a workspace?](/docs/schematics?topic=schematics-workspaces-faq#workspace-import-ibmcli)

* [How can I download Job files?](/docs/schematics?topic=schematics-workspaces-faq#download-jobfile)

* [How do I set the TF_CLI_ARGS environment variable?](/docs/schematics?topic=schematics-workspaces-faq#terraformcli-arguments-faq)

* [Can I use private Git repositories for modules?](/docs/schematics?topic=schematics-workspaces-faq#download-module-netrc-faq)

* [Can I edit all the variables in a workspace?](/docs/schematics?topic=schematics-workspaces-faq#edit-variables-faq)

* [How do I import keys when importing KMS resources?](/docs/schematics?topic=schematics-workspaces-faq#kmskey-value-faq)

* [Can you enable the TRACE to help DEBUG {{site.data.keyword.bpshort}} API while running workspace list command?](/docs/schematics?topic=schematics-workspaces-faq#traces-api-faq)

* [How do I resolve errors in listing workspaces?](/docs/schematics?topic=schematics-workspaces-faq#badstatus-workspace-faq)

* [How can I use (IBM) GitLab repositories?](/docs/schematics?topic=schematics-workspaces-faq#gitlab-workspace-faq)

* [Can IAM access groups be managed in {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-workspaces-faq#manageaccessgrp-iam-faq)

* [How do I work with resources in another account?](/docs/schematics?topic=schematics-workspaces-faq#account-resource-faq)

* [What does `North America` location indicate?](/docs/schematics?topic=schematics-workspaces-faq#location-faq)

* [What ports and IP addresses are used by {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-workspaces-faq#port-faq)

* [When do I use {{site.data.keyword.bpshort}} versus the individual resource dashboards?](/docs/schematics?topic=schematics-workspaces-faq#schematics-vs-cloud-resource-faq)

* [Are changes to Git repos refreshed in {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-workspaces-faq#edit-resource-confg-faq)

* [Where is the Terraform state file stored?](/docs/schematics?topic=schematics-workspaces-faq#resource-state-faq)

* [Are resources removed on delete workspace?](/docs/schematics?topic=schematics-workspaces-faq#delete-resource-wks-faq)

* [Can I set environment variables for workspaces?](/docs/schematics?topic=schematics-workspaces-faq#workspace-env-vars)

* [Does drift detection run automatically?](/docs/schematics?topic=schematics-workspaces-faq#drift-automatic-faq)

* [How can I initiate drift detection?](/docs/schematics?topic=schematics-workspaces-faq#drift-initiate-faq)

* [Where can I see the status of a drift detection job?](/docs/schematics?topic=schematics-workspaces-faq#drift-status-faq)

* [Can I `interrupt` or `terminate` running jobs?](/docs/schematics?topic=schematics-workspaces-faq#stopping-job-faq)

* [How do I correct an `Incorrect Location Input` error?](/docs/schematics?topic=schematics-workspaces-faq#postcartapi-job-faq)

* [How can I view workspace resources?](/docs/schematics?topic=schematics-workspaces-faq#clicmdresource-job-faq)

* [How do I fix the `CreateworkspaceWithContext failed Bad request` error?](/docs/schematics?topic=schematics-workspaces-faq#locationres-job-faq)

* [Are sensitive values in the state file encrypted?](/docs/schematics?topic=schematics-workspaces-faq#encrypt-state-file)

* [Why do workspace variables that are defined by using CLI throw 400 errors?](/docs/schematics?topic=schematics-workspaces-faq#wks-list-var)

* [Can you update the Terraform version (`TF_VERSION`) using a `JSON` file?](/docs/schematics?topic=schematics-workspaces-faq#tf-version-update)

* [Can start with a new Terraform state file on each job run?](/docs/schematics?topic=schematics-workspaces-faq#wks-job-trigger)

* [Can I import an existing Terraform state file?](/docs/schematics?topic=schematics-workspaces-faq#tf-state-argument)

* [What is the maximum variable length of characters?](/docs/schematics?topic=schematics-workspaces-faq#wks-name-maxlength)

* [What is the maximum state file to import?](/docs/schematics?topic=schematics-workspaces-faq#wks-statefile-limit)

* [How do I fix authentication errors when using the API?](/docs/schematics?topic=schematics-workspaces-faq#createworkspace-authentication-error)

* [How to retrieve the {{site.data.keyword.bpshort}} Workspace ID as environment variable?](/docs/schematics?topic=schematics-workspaces-faq#retrieve-wks-id-env-var-faq)

* [How do I rectify 401 errors from the broker call when deleting the {{site.data.keyword.bpshort}} objects?](/docs/schematics?topic=schematics-workspaces-faq#sch-obj-delete-faq)


## Troubleshooting
{: #sitemap_troubleshooting}



### Terraform errors
{: #sitemap_terraform_errors}


[Why does creating a {{site.data.keyword.bpshort}} workspace fail with the API?](/docs/schematics?topic=schematics-wks-create-api#wks-create-api)

[Why did my {{site.data.keyword.bpshort}} workspace creation fail?](/docs/schematics?topic=schematics-wks-failure#wks-failure)

* [Workspace create fails with message `Request Entity Too Large`](/docs/schematics?topic=schematics-wks-failure#wks-new-fails1)

[Why does Generate Plan fail with connection refused?](/docs/schematics?topic=schematics-wks-connection-refuse#wks-connection-refuse)

[Why is {{site.data.keyword.bpshort}} apply failing with null_resource?](/docs/schematics?topic=schematics-nullresource-errors#nullresource-errors)

[Why do timeout failures taint {{site.data.keyword.bpshort}} resources?](/docs/schematics?topic=schematics-tainted-resources#tainted-resources)

[Why can't {{site.data.keyword.bpshort}} find my resource group?](/docs/schematics?topic=schematics-rg-not-found#rg-not-found)

[Why am I receiving 5xx HTTP errors in {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-server-errors#server-errors)


### Troubleshooting Extensions
{: #sitemap_troubleshooting_extensions}


[How do I fix the missing `schematics_resource_crn` variable?](/docs/schematics?topic=schematics-agent-crn-not-found#agent-crn-not-found)

[Why do I get an endpoint gateway error in {{site.data.keyword.bpshort}}?](/docs/schematics?topic=schematics-agent-endpoint-error#agent-endpoint-error)

[Troubleshooting Ansible errors in {{site.data.keyword.bpshort}} actions](/docs/schematics?topic=schematics-handling-error#handling-error)

* [Action error messages](/docs/schematics?topic=schematics-handling-error#action-errmsg)

    * [Parameter error](/docs/schematics?topic=schematics-handling-error#param-error)

    * [Service error](/docs/schematics?topic=schematics-handling-error#svc-error)

    * [State error](/docs/schematics?topic=schematics-handling-error#state-error)

    * [Job error](/docs/schematics?topic=schematics-handling-error#job-error)
