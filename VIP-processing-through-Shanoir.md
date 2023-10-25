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

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/721b1470-68fe-4304-acb3-c2ce3493a415)

## Configuring execution

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/1f022821-27fc-4d82-b829-81ccc208ac1f)

Once the execution started, the user is redirected to the _Details on dataset processing_ view.

## Following execution

The user can follow the state of the execution through the _Jobs_ view

## Accessing results

