# Advance Modular approach to create instance

**In this approch instead of writing all your Terraform code in one big file, you break it into reusable, independent modules — just like building with LEGO blocks. Each module does one job, does it well, and can be reused across Dev, UAT, and Prod environments without rewriting code.**

**Advanced Modular Approach is simply breaking your Terraform code into specialist teams (modules) — just like a construction project where separate contractors handle foundation, electrical, and plumbing — and the root module is the project manager who provides direction to all the team and  coordinates with them all.**

<img width="821" height="186" alt="image" src="https://github.com/user-attachments/assets/655b820b-2271-4193-8a42-40b542bba70f" />

**Folder structure — this is what it looks like on disk:**

<img width="742" height="612" alt="image" src="https://github.com/user-attachments/assets/9326bc30-5a07-4f95-8d2a-ed71e5a6f0c6" />



<img width="658" height="631" alt="image" src="https://github.com/user-attachments/assets/047a512b-52e0-4c5f-82ef-b21293bc6913" />

# What is map in terraform:
****In Terraform, a map is a core structural unordered collection type that stores data as key-value pairs, where each key is a unique string and maps to a value.****

***

# Steps to perform in OCI editor:

## advance_modular_tamplate_instance
```/home/Er_ATKhan9/advance_modular_tamplate_instance
```




<img width="415" height="143" alt="image" src="https://github.com/user-attachments/assets/41a6f7ab-c869-415b-a017-7e5e26dbf6d0" />

## main.tf

```

resource "oci_core_instance" "generated_oci_core_instance" {
	agent_config {
		is_management_disabled = "false"
		is_monitoring_disabled = "false"
		plugins_config {
			desired_state = "DISABLED"
			name = "WebLogic Management Service"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Vulnerability Scanning"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Oracle Java Management Service"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "OS Management Hub Agent"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Management Agent"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Fleet Application Management Service"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Custom Logs Monitoring"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute RDMA GPU Monitoring"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Compute Instance Run Command"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Compute Instance Monitoring"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute HPC RDMA Auto-Configuration"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute HPC RDMA Authentication"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Cloud Guard Workload Protection"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Block Volume Management"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Bastion"
		}
	}
	availability_config {
		recovery_action = "RESTORE_INSTANCE"
	}
	availability_domain = "Xmsk:EU-FRANKFURT-1-AD-1"
	compartment_id = "ocid1.compartment.oc1..aaaaaaaapjoxq5den524gduyanx5xlbxtflesp62bdybczm4uckyx62zq3tq"
	create_vnic_details {
		assign_ipv6ip = "false"
		assign_private_dns_record = "true"
		assign_public_ip = "true"
		subnet_id = "ocid1.subnet.oc1.eu-frankfurt-1.aaaaaaaaptqmfq35wjfefzta6sy5ndplk5g6tyoatqiipa42hm22zt4p4kca"
	}
	display_name = var.test_display_name
	instance_options {
		are_legacy_imds_endpoints_disabled = "true"
	}
	is_pv_encryption_in_transit_enabled = "true"
	metadata = {
		"ssh_authorized_keys" = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDaceR5HOtgvHqVAf8inPco21eT/cZMGyz11Xg0JUZSiO+OVitNHbVTVQaE/+nOQ0rSZK9JkHXIfCjwpKfUIVe5Gvzy2RldM3BiiGI+9ffHhpB0+jlDf/6xr78faKz1hVbgr4LPD7oCBxNmyGsoUcOHadTtbIl3yc52EGE7zoyW2ctQCq6Z0sLDnkvWqhsX9KGS4lF8kVP44WSBWtoR0nHYeSyoGMx2uZ73ylAcu9l08RmZO+rlN14QQHwcSVQzJYxLI6W03adrl9aJGvMRU7QRKhTMstofP1jzIvjBGFmufDv03XKgpYA0wiPJZtgpohwVGLthpELSdRsq8Tdunmyj ssh-key-2026-05-09"
	}
	platform_config {
		is_symmetric_multi_threading_enabled = "true"
		type = "AMD_VM"
	}
	shape = "VM.Standard.E5.Flex"
	shape_config {
	memory_in_gbs = var.test_memory_in_gbs
		ocpus = var.test_cpu_in_count
	}
	source_details {
		source_id = "ocid1.image.oc1.eu-frankfurt-1.aaaaaaaaoiwaatpf6sjtuhyoupgloykq72wydgv2u36q6wqqjxke5vkwmyzq"
		source_type = "image"
	}
}
```
## Key.pem

```
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQDDJMN1WkNkMniE
w4fMNxB1zSrNaROIjTCqeAHdymVS+oFcegx9MBC7osI8Kyy/5v2ToW4j+hQa3pRe
Nu+UKMv0hNZKqvQrOhTn7Q2webteSxja/H18l6NWk45AoLlZICSrwUbFgoPzCDe3
4kmGN8mBA1FIwxRPMi8DSKf7uaC+xQIGhJzlax0OFLv4A632VOhVRJ5j2KWZZ7X6
eya+o1hNVAHS8f7ka4hRrlo9CMZBEoBkhEEW2+lDt5mOROnokbXO5bmBoZhTiZzX
j0DvRynYJFThB+5aviNzbymQRxKZFAYSfJRd9WY3IKstPJNUhBmSDPkW2dw0GA5v
9kBmnmfnAgMBAAECggEABIhtFePD3vxLz7cEXNpb7TCX3ET4PtrGFPT2riKOb1AB
revpMFtBIuqpR7aFB+wjWx42gxVttCC+zOAfzo7oC0UD/qCxTUkVxTwSGQBVjt+A
XfiG0wcUCeXMOcoXTsUFX7anSzKN7W5Kb7YM7oDgkw5IVsAD+mxNqpjcdhIeHsWb
Cn+pzzfILUhLDKUDFMgOE7S5KGregucqm6xYTZERJ1nrohQBy9pW8BOaEfHzmXa4
JuHcicDM3bDnrZLgIwIL4jjLWolnIpXf463LLDDDeEN03D2thOKiJ0Iv8bPYhPPt
06Dg6e7SavaV1TaQ+20NoH0LxqpRhR1lJm/zIwChyQKBgQDgTqyyVDxycTEqN0c5
5zHW69Lw5J1lrk2tw6UpAMLmXz7qcL46vN6AOXq4Xfs+PvWN4XYI28bS0v5EXJxY
OTk8oKmXlNDC/Z42a3mRz+oxdkpwRY/ZmuY4GAG8anAOqddM8EP5kffNUEfhSoME
2UTkQS0EVOJiUde9jGcobM9SxQKBgQDetzhyLrUhYY9895pcxne722+gaaVfWNqp
LE47Td/Day7hAtu53TM2Npq/YEEfLESyygSeppf7gficsd+pwHeoY6cZdhPfmHRR
I/8Bzia19A2cPGwujUG+TsIIxekHDSaeagUq8bQbbqp3S6W8jzJANiLIzbjjatBU
upED3EBKuwKBgGBP5786hCnviFjEG4U1TCUoZQ6iWyMJ0LjHxObyOL2KMA2iE0xN
RIxyIcuALxzvE6i0ImZzV8+2YQ8hZNBM4dKyeZ9oeqr/EyvyweRmDfzm+ddzRuz8
odV8GWK5oRvquVOD5uwGTQyPaA3IXLF8SSRpB9dQS1REKApveuvUrMCxAoGBAKDa
SZ1GGLHsSXrjRYx+FxoJqXx88OCFRx/qDPKOEu+L6QbATrvVg9hC5c8UkNQX3+IV
P/LptVkEDO/3E+gBRyrKFnSwMDhMXq3/xnyiTJkbk/zkMuoIQZRWQ5OchOn/2IWP
Yv4aJY+uhNW2QBSIg62Wq9bFpiQyEBcxy+yy1YhjAoGAKZa03iAJbk5exA4trtrI
oPH0k1pEW1P1FCwHqaU7aMH9wvNt6ynG0n8q6Y2edZOgIddCaVwoqb6yDBhh3CHJ
Ie81j0iGTAFp6EoyBOICWGDa7Btv98XwtqkcgXBGrzSo6Qx6VyxO7G7BmrmcTZ+r
V6R+tTVTs1N/WrU3JoM9HtM=
-----END PRIVATE KEY-----

```

## variable.tf

```
variable "test_display_name" {
  type=string
  description="This will display the name of comupte instance in OCI"
}

variable "test_memory_in_gbs"{
    type=string
    description = "It will explain the req size of processor"
  
}
variable "test_cpu_in_count" {
    type=string
    description = "It will explain the req of OCPUS in coumupte instance"
  
}
```
# Test production environment:

`/home/Er_ATKhan9/TK/test`

<img width="402" height="152" alt="image" src="https://github.com/user-attachments/assets/53f1e6a3-32aa-481a-a4a7-3bc20dff33d0" />

## instance.tf


````
module "test_instance" {
        source            = "/home/Er_ATKhan9/advance_modular_tamplate_instance"
        for_each          = var.inst_var
        test_display_name  = each.value.test_display_name
        test_memory_in_gbs = each.value.test_memory_in_gbs
       test_cpu_in_count         = each.value.test_cpu_in_count
}
````

## provider.tf
```
provider "oci" {
auth             = "APIKey"
tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
user_ocid        = "ocid1.user.oc1..aaaaaaaavdlimo3e3t7oyngsgpzv73zix4zhp4mooodzkvpv7otese44smuq"
fingerprint      = "12:c9:0b:27:84:e3:68:9b:2e:9f:59:8f:d8:3c:7f:8b"
private_key_path = "/home/Er_ATKhan9/advance_modular_tamplate_instance/private_key.pem"
region           = "eu-frankfurt-1"
}
```

## terraform.tfvars

```inst_var = {
        instance1 = {
            test_display_name  = "test_instance"
            test_memory_in_gbs = "12"
             test_cpu_in_count     = "1"
                    }

        instance2 = {
            test_display_name  = "test2_instance"
            test_memory_in_gbs = "24"
             test_cpu_in_count   = "2"
                    }
}
```



## varibale.tf

```
variable "inst_var" {
        type = map(object({
            test_display_name  = string
            test_memory_in_gbs = string
            test_cpu_in_count  = string
        
   })
  )
}
```

```
terraform.init
```

<img width="581" height="38" alt="image" src="https://github.com/user-attachments/assets/98acbece-fc0f-4e49-97f7-bbb44e83aa2a" />



```terraform.plan
```
<img width="456" height="20" alt="image" src="https://github.com/user-attachments/assets/4f58c4fb-5cd6-4145-9bc9-c2ba137721a0" />



```terraform.apply
```

<img width="1369" height="270" alt="image" src="https://github.com/user-attachments/assets/b20824f1-d3db-4fb7-8ba0-659bdc5ee491" />

**both the instance has been created:**

<img width="1535" height="530" alt="image" src="https://github.com/user-attachments/assets/c1332a27-eb4c-4581-abbf-f1962685cff8" />


```
terraform.destroy
```

<img width="769" height="163" alt="image" src="https://github.com/user-attachments/assets/d413772b-fc4e-47b4-a4c7-879ac7fddf15" />

<img width="1551" height="540" alt="image" src="https://github.com/user-attachments/assets/60a764f1-2794-4ebb-bf30-fa7ad0a12cf5" />
