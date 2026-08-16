# Non modular approach

**Non-modular:** In this technique all ``.tf files`` live flat in one folder — simple to start, but hard to reuse across environments.

<img width="692" height="378" alt="image" src="https://github.com/user-attachments/assets/ff6aedbc-fa4e-4633-a549-e48b82f3adae" />




# Modular approach:
********Modular********: Resources are packaged into a reusable ``modules/dev/ ``folder called from root ``main.tf`` — change variables, not code, to deploy to staging or prod.


<img width="736" height="346" alt="image" src="https://github.com/user-attachments/assets/be1dac68-aba6-42ef-867b-d1d527aac9bd" />
<img width="737" height="587" alt="image" src="https://github.com/user-attachments/assets/3b4ed669-5ef7-4a30-a1e1-c4be371cf5b2" />


## Requierment:

**We needs to prepare a tamplate which can be used by different teams such as Dev,Test, Prod,UAT to create comupte instance as per their need just passing their requirement to the tamplate**

Steps to perform modular approch in OCI:

****S1: Open code editor in OCI.****

****S2: Create one tamplate which can be used by all the dept `terra_compute_template` which has four files****

<img width="363" height="267" alt="image" src="https://github.com/user-attachments/assets/5f7100ff-f423-4e78-8940-e1512d5646aa" />

## 1 **provider.tf**
****It contains all the OCI related information.****

* provider "oci" 
* auth            
* tenancy_ocid    
* user_ocid       
* fingerprint     
* private_key_path 
* region           

<img width="1325" height="596" alt="image" src="https://github.com/user-attachments/assets/b598ea76-d558-4ca4-8a39-dbd641106962" />



## 2 **main.tf**
****It has all the definition for instance creation.****

<img width="946" height="613" alt="image" src="https://github.com/user-attachments/assets/8788da19-bc9a-4db9-933a-3f5fefffe86b" />

## 3 **priavate_key.pem**
****It has key details for securily connecting with OCI.****
<img width="1012" height="653" alt="image" src="https://github.com/user-attachments/assets/00e4bd87-de9c-470d-93a4-93e8fe0c5d58" />


## 4 **variable.tf**
****It contains all the variable definition which passed the req details to tamplate received by differernt dept such as dev,uat****

<img width="1152" height="537" alt="image" src="https://github.com/user-attachments/assets/51d23676-7ced-4efa-969a-7b56cb9eca63" />

****S3. Created one folder TK which contain all the instance form diffrent environment dev,test,prod,UAT now  under which 04 more dircory has been created.****
<img width="1028" height="662" alt="image" src="https://github.com/user-attachments/assets/12433b0f-3f7a-4771-af03-12e46f09fd06" />

****S4.`` Dev/Instance.tf``: It contains module which has all the core infomation for isntance such as instance name, processing unit and memory.****

<img width="921" height="393" alt="image" src="https://github.com/user-attachments/assets/5968e0d5-a11a-4c8a-aeaf-0f1198a9cd89" />

****S5. Dev/provider.tf: It contain the OCI related information for Dev environment.****
<img width="1310" height="347" alt="image" src="https://github.com/user-attachments/assets/f40b04a8-502b-4076-91f2-17f5db8a35dd" />

****S6. Creating instance for Dev department:****

``terraform plan``

<img width="967" height="532" alt="image" src="https://github.com/user-attachments/assets/76f507d9-3c7c-448f-9ff5-d09422f7fbb3" />

<img width="787" height="510" alt="image" src="https://github.com/user-attachments/assets/5db3d668-5661-4888-97a1-a69a78a79b46" />

``terraform apply``

<img width="1600" height="686" alt="image" src="https://github.com/user-attachments/assets/afd25d4f-e7b2-42c0-a2a3-7a39316544ae" />

<img width="1482" height="295" alt="image" src="https://github.com/user-attachments/assets/a444dcb0-152c-4419-9ae8-7347a7493a2b" />

****S7.Finallay insatnce has been created:****
<img width="1552" height="421" alt="image" src="https://github.com/user-attachments/assets/61565fa4-d412-4ec4-9863-5912f6fcd56d" />

**S8. Destroying the Dev instance:**

`terrraform destroy`

<img width="1456" height="563" alt="image" src="https://github.com/user-attachments/assets/8621d23a-0e2c-4290-8895-704f04464ea4" />

<img width="1128" height="420" alt="image" src="https://github.com/user-attachments/assets/0dd68642-d521-4a51-88d3-002f644f6722" />
<img width="1152" height="580" alt="image" src="https://github.com/user-attachments/assets/d12393ef-38c4-4c1b-acaa-9b7e7a1b9509" />
<img width="1621" height="402" alt="image" src="https://github.com/user-attachments/assets/f87d9b5f-a7c0-4eec-babc-9c0c343adac5" />


****``Note``: we can create multiple instance with respect to diff deparatment such as UAT, Prod,testing following the same logic.****