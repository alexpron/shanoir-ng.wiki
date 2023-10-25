# Virtual Imaging Platform  (VIP)
VIP (https://vip.creatis.insa-lyon.fr/) is a web portal for medical imaging applications. It allows access to scientific applications as a service, as well as distributed computing resources available in the biomed virtual organization of the EGI e-infrastructure.

# Interface with Shanoir
Shanoir allow an authenticated user to start executions on VIP platform

# Operation
## Prerequisite
To access VIP pipelines and start execution from Shanoir, the authenticated user must have previously created an account on the VIP platform.

This user must have the **same email address than the Shanoir account**, so that the 2 account can be linked between the two application.

To create an account on VIP, see https://vip.creatis.insa-lyon.fr/sign-up.html.

## Selecting dataset(s) to process

Dataset to process through VIP pipeline are **selected through the _Dataset search (Solr)_ view**.

Once the selection made, click the `Run a process` button. The user must have **admin rights on all the selected datasets**.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/634e261e-6ea4-42cc-823f-14515f6a623d)

## Choosing a pipeline

The user can then select one of the VIP pipelines he has access to. Click Run this pipeline` button to configure the pipeline execution.

![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/721b1470-68fe-4304-acb3-c2ce3493a415)

## Configuring execution

- `Execution name` is filled by default but can me modified by the user
- `Group by`
- `Dataset export format`

Other fields are execution parameters, specific to the chosen pipeline.

`infile` type fields correspond to the selected datasets. User can alter their selection by using regular expressions in these fields.


> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/1f022821-27fc-4d82-b829-81ccc208ac1f)

Once the execution started (after a few seconds), the user is redirected to the _Details on dataset processing_ view.

## Following execution

The user can follow the state of the execution through the _Jobs_ view.

In the _Details on dataset processing_ view, he can check the status of the execution, and download some logs from VIP.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/0351a496-57e8-4e49-a1ae-bd0de54b9682)


## Accessing results

At the end of a successful execution, _processings_ and _processed datasets_ are created under each selected datasets. 

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/973233c7-e273-4276-9c1f-4d70e60e4ab8)

The processings represents the VIP pipeline execution.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/ac74b90b-7845-4dd7-8690-681d5c29f0c2)

The processed dataset contains the raw results archive of the VIP execution, that can be downloaded through the `Download process data` button in the _Details on dataset_ view

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/8eddd7ef-bd78-4930-b6a8-abf110399eed)

Some pipelines (e.g. `ofsep_sequence_identification`) can trigger specifically developed post-processing.
