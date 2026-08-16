# Terraform:

* **Terraform is an open-source Infrastructure as Code (IaC) tool by HashiCorp that lets you define, provision, and manage cloud infrastructure using simple configuration files (.tf files) instead of manually clicking through a console.**

* **Terraform turns your OCI infrastructure into version-controlled, repeatable, automated code — eliminating manual effort, human error, and configuration drift permanently.**

* **Terraform is a constructive and distructive language it can create and terminate Infrastructure however resource management is not possible by this language.**

##  Example — create an OCI VCN with Terraform
<img width="575" height="198" alt="image" src="https://github.com/user-attachments/assets/83f7aee8-4ce9-410a-a0e2-c37a1cf1baeb" />

## Terraform core workflow
<img width="613" height="567" alt="image" src="https://github.com/user-attachments/assets/c6da26bd-85a0-4ac1-8a83-a61d430a9d64" />


## Terraform in OCI

OCI has an official Terraform provider, meaning you can write code to create and manage any OCI resource — VCNs, subnets, compute instances, databases, load balancers, policies — automatically and repeatedly.

Key Benefits in OCI specifically:

* Provision entire OCI environments — network, compute, storage — in minutes
* Manage OCI Resource Manager (Oracle's native Terraform service) directly from the Console
* Reuse modules across projects — write once, deploy anywhere
* Enforce governance — infrastructure reviewed like code before it goes live


<img width="742" height="417" alt="image" src="https://github.com/user-attachments/assets/38cb11e7-81a2-48ab-b1cc-0b961ccb8080" />


# Stack

**In OCI (and Terraform generally), a Stack is a collection of Terraform configuration files (.tf) bundled together as a deployable unit. Think of it as a "package" of infrastructure code that OCI's Resource Manager can run, track, and manage — including its state. One Stack = one environment's complete infrastructure definition.**

**A Stack is your infrastructure in a zip file — OCI Resource Manager unpacks it, runs it, tracks its state, and lets you update or destroy it cleanly at any time.**

**The real power of a Stack over raw Terraform is that OCI Resource Manager handles the state file for you — no S3 bucket, no manual backend config, no team conflicts. It just works, natively, inside the console.**

## Key Points:
<img width="631" height="276" alt="image" src="https://github.com/user-attachments/assets/b759d404-e140-466c-bca1-276faf5b1232" />

## What is a Terraform Stack in OCI
<img width="606" height="407" alt="image" src="https://github.com/user-attachments/assets/7db81a95-9e1f-4659-a05e-81774d0940ee" />

## Terraform Stack lifecycle in OCI
**Here is the lifecycle — how you go from writing a Stack to a fully running OCI environment, step by step**

<img width="627" height="337" alt="image" src="https://github.com/user-attachments/assets/b1caa965-bfd6-4245-9f8b-33c27501ebc5" />


***
# Creating instance via terraform and stack method by CLI:

<img width="1888" height="853" alt="image" src="https://github.com/user-attachments/assets/f8fd31a7-186a-4aea-b78f-4cbd523d59c0" />
<img width="1401" height="746" alt="image" src="https://github.com/user-attachments/assets/32f82f7c-7ed7-483c-a7af-8aafceb8f871" />
<img width="1747" height="810" alt="image" src="https://github.com/user-attachments/assets/bf478f1f-cfc3-4c76-ba8b-08fada4fb87e" />
<img width="1738" height="567" alt="image" src="https://github.com/user-attachments/assets/7935b788-b689-4a83-93d4-d7fa0fda2d1a" />
<img width="1316" height="228" alt="image" src="https://github.com/user-attachments/assets/99fdebe3-b7ba-46d9-8053-5a1d6b27a6e0" />

**Opne OCI Code Editor:**
<img width="1866" height="893" alt="image" src="https://github.com/user-attachments/assets/3440c5d4-1359-4669-87e7-7cef51a7fea4" />
<img width="1727" height="652" alt="image" src="https://github.com/user-attachments/assets/a77a2109-2045-47a0-a221-dac809c3a5c0" />

**Needs to fill the required OCI details for our Terraform script under the OCI block**

`provider "oci" {`

  `auth             = "APIKey"`

  `tenancy_ocid     = ""`

  `user_ocid        = ""`

  `fingerprint      = ""`

  `private_key_path = ""`

  `region           = ""`

`}`

**Generating Key :**
<img width="1187" height="687" alt="image" src="https://github.com/user-attachments/assets/e2986926-a3c5-4ad4-afb7-a1c9882b5920" />

As we don't have server or public key created as of now hence choosing Generate Key so OCI will create it automatically:
<img width="1328" height="436" alt="image" src="https://github.com/user-attachments/assets/7c73c8ac-5208-44d2-9398-ec1abbe44c21" />

<img width="748" height="747" alt="image" src="https://github.com/user-attachments/assets/87e41f5b-39b3-476b-be42-62a00ee86a3f" />

<img width="1462" height="413" alt="image" src="https://github.com/user-attachments/assets/a25530de-348c-4bea-8e3f-11f4c4f19787" />

Save this key in a seprate file under OCI code editor:
<img width="1092" height="668" alt="image" src="https://github.com/user-attachments/assets/b9a8fc50-5459-478d-ac1f-8ee52dc30e5b" />

<img width="1027" height="732" alt="image" src="https://github.com/user-attachments/assets/054405eb-1a63-4a51-8a8e-ab60877c8c8d" />

## Imp commands for terraform script:

**To initiate the terraform script:**
`terraform init`

**To see the plan of terraform script:**
`terraform plan`


**To apply or create the instance in the terraform script:**
`terraform apply`


**To destroy or delete the instance in the terraform script:**
`terraform destroy`

**Initialization:**

<img width="617" height="102" alt="image" src="https://github.com/user-attachments/assets/1011168a-7f0a-48b5-97d2-a4f6f86308f3" />
<img width="716" height="165" alt="image" src="https://github.com/user-attachments/assets/625691e3-783d-40c6-bd86-831510577dcb" />


**view the planning:**


<img width="810" height="27" alt="image" src="https://github.com/user-attachments/assets/be95c4d5-0f0c-4f6a-8d3c-96eb1514fbf7" />


<img width="477" height="38" alt="image" src="https://github.com/user-attachments/assets/16817aba-1e82-494b-a8b6-2248c3d618f7" />


****Instance creation:****

<img width="1335" height="285" alt="image" src="https://github.com/user-attachments/assets/812c9bd6-e081-4691-b6f0-5e147b529c2b" />
<img width="427" height="32" alt="image" src="https://github.com/user-attachments/assets/12e347db-442c-40a6-a3de-3733d57461c5" />



<img width="1464" height="307" alt="image" src="https://github.com/user-attachments/assets/6d1d5326-8e80-493e-bf17-e27cf6e9a66a" />




**Validating the instance creation by terraform code:**

<img width="1463" height="488" alt="image" src="https://github.com/user-attachments/assets/7edb36c3-bfad-465f-835d-2eec3636bb41" />


**Deleting the instance:**
<img width="1395" height="279" alt="image" src="https://github.com/user-attachments/assets/d0164888-d431-4cd1-bee3-fa69943c64c3" />
<img width="788" height="186" alt="image" src="https://github.com/user-attachments/assets/51231929-7e5d-4107-95bc-c3ca7e4a2964" />
<img width="1445" height="257" alt="image" src="https://github.com/user-attachments/assets/5f395a70-200d-4f17-83d2-1bf92ad63345" />
<img width="1541" height="471" alt="image" src="https://github.com/user-attachments/assets/7154d697-5a79-4db7-b23e-537f9877d32a" />

***

# Creating instance via terraform and stack method by GUI:
***


<img width="1172" height="487" alt="image" src="https://github.com/user-attachments/assets/89e43db8-a86b-4451-93c3-ce4b2f54d20f" />

<img width="1843" height="854" alt="image" src="https://github.com/user-attachments/assets/82ddd1b9-91a4-4541-a1a3-b25e1e52f858" />
<img width="1382" height="783" alt="image" src="https://github.com/user-attachments/assets/14c9c931-11ce-4807-bf1a-59202aa9453f" />
<img width="1915" height="827" alt="image" src="https://github.com/user-attachments/assets/81aa50ad-59a5-4840-bb88-12cf28955366" />
<img width="1672" height="776" alt="image" src="https://github.com/user-attachments/assets/b267583d-4cca-4d58-bb5d-8f658afbef43" />
<img width="1918" height="461" alt="image" src="https://github.com/user-attachments/assets/c927f35e-5069-4b15-a625-70a4c9595c0c" />
<img width="1896" height="856" alt="image" src="https://github.com/user-attachments/assets/5bc50335-89f8-4012-b9f1-daa42940db37" />

<img width="1857" height="761" alt="image" src="https://github.com/user-attachments/assets/c826a646-4645-424b-989d-9220fa8b6932" />
<img width="1542" height="460" alt="image" src="https://github.com/user-attachments/assets/08f69c7f-e382-4ef8-81c7-296494851c5c" />

**As an output Jump_Server has been created:**

<img width="1882" height="483" alt="image" src="https://github.com/user-attachments/assets/1c50b433-37e1-4f68-a5cc-9c9183a164df" />
<img width="1907" height="556" alt="image" src="https://github.com/user-attachments/assets/1fca4ef8-bfbe-4974-9b9f-7aa52a8f452d" />

<img width="1840" height="836" alt="image" src="https://github.com/user-attachments/assets/27961cc1-07fb-45f5-9ac7-9ecd8ecd1415" />


`It has a default log files which keeps all the steps it should not be deleted.`


<img width="1883" height="825" alt="image" src="https://github.com/user-attachments/assets/d94a14d6-3078-4808-9754-b1dadedc0642" />
<img width="1867" height="441" alt="image" src="https://github.com/user-attachments/assets/c4990088-1477-4343-bd6e-5629036cf2f7" />

