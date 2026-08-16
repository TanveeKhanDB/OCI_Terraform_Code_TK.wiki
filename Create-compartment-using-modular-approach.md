**Scenario: We have to create one compartment and two sub compartment in OCI with the help of Terracode by using modular approach.**
****A modular Terraform approach is the recommended way to provision resources in Oracle Cloud Infrastructure (OCI) because it makes your code reusable, scalable, and easier to maintain.****
<img width="625" height="686" alt="image" src="https://github.com/user-attachments/assets/8a4d2552-a8fa-4dc8-a33b-ebe11833af88" />


# Steps to create compartment by terraform code with Modular approch

**S1. I have created on tamplate as terra_compartment_tamplate**

<img width="322" height="470" alt="image" src="https://github.com/user-attachments/assets/324f2538-e217-418e-936d-6af8fbef4f4d" />

**S2. Providing OCID of our teanancy where going to create compartment.**
<img width="1820" height="786" alt="image" src="https://github.com/user-attachments/assets/6c214cad-394e-49ae-a3ab-b0fa55c49a51" />
<img width="1430" height="417" alt="image" src="https://github.com/user-attachments/assets/76cb390e-634b-4620-9f96-fb21860d1aa7" />


**S3. Terraform plan is working fine**
```
terraform plan
```
<img width="1396" height="232" alt="image" src="https://github.com/user-attachments/assets/94fe296a-d807-4436-ba3a-289f2ec03250" />
<img width="462" height="220" alt="image" src="https://github.com/user-attachments/assets/e81206b8-0271-4718-bd92-2ab7c5936759" />


**S4. Succesfully creation of parent compartment which is Blinkit:**

````
terraform apply
````
<img width="1303" height="301" alt="image" src="https://github.com/user-attachments/assets/8d57477b-251b-4dcd-93ab-37a6bde0e3b0" />

<img width="1520" height="277" alt="image" src="https://github.com/user-attachments/assets/d11435be-054b-4aeb-b101-9fc78acec3c1" />


<img width="1812" height="655" alt="image" src="https://github.com/user-attachments/assets/614b0caa-fa34-442d-932b-612291bc2fe3" />

<img width="1525" height="160" alt="image" src="https://github.com/user-attachments/assets/045570ee-6d31-490d-94b4-360a12ffc78b" />



**S5.Creating two child compartment under Blinkit**

`Blinkit_compute_and_storage`

`Blinkit_networking`

<img width="1905" height="713" alt="image" src="https://github.com/user-attachments/assets/5dfbb648-50ed-4706-943d-887b59613c04" />


**How to distroy any specific services in OCI by Terraform.**

```
terraform destroy -target=module.<module_name>.<Resource_type>.<Resource_Name>
```


``` 
terraform destroy -target=module.parent_compartment.oci_identity_compartment.compartment1
```

<img width="1517" height="232" alt="image" src="https://github.com/user-attachments/assets/f0286cf9-c5fe-4bdb-a871-3988835668f7" />

