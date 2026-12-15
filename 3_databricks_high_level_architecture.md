# Databricks - High-Level Architecture

## Agenda

- Understand the high-level architecture of Databricks.
- Understand the different administrative roles provided by Databricks to manage its platform.

## Databricks Account and Workspace

- Databricks supports three major cloud providers:
    - Microsoft Azure
    - AWS
    - Google Cloud Platform (GCP)

- To start working with Databricks, you first need to create a **Databricks Account**.

- Once the account is created, you can create one or more `Workspaces` under it.
    - A single Databricks account can manage multiple workspaces.
    - For example, you can create separate workspaces for different environments:
        - DEV
        - UAT
        - PROD

- Regardless of the workload you want to build or execute, such as Spark notebooks, data ingestion jobs, or workflows, you typically work through a Databricks Workspace.

- At the account level, administrators can perform tasks such as:
    - Creating a `Metastore` and assigning it to multiple workspaces.
    - Managing users, groups, and service principals.
    - Managing account-level configurations and permissions.

- **Workspace URL (Azure Databricks):**
    - `https://adb-<workspace_id>.<random_number>.azuredatabricks.net`

## Databricks - High-Level Architecture

- Databricks architecture primarily consists of two planes:
    1. `Control Plane`
    2. `Data Plane`

### 1. Control Plane

- The Control Plane is where Databricks manages its backend services and administrative operations.
- It resides within the Databricks-managed cloud account.
- The Databricks Web Application (Workspace UI) is hosted and managed in this plane.
- It maintains metadata and configurations required to operate the platform, such as:
    - Notebook configurations and metadata.
    - Cluster configurations.
    - Job and workflow information.
    - Other workspace-related metadata.

### 2. Data Plane

- The Data Plane is responsible for executing workloads and processing data.
- In the traditional architecture, it resides within the customer's cloud account.
- It contains the compute resources (clusters) used for data processing.
- These clusters are provisioned based on the configurations defined through the Control Plane.
- The clusters execute workloads, process customer data, and store the resulting data in the customer's cloud storage.

### How Control Plane and Data Plane Work Together

- The Control Plane provides the necessary configurations and orchestrates the execution of workloads.
- The Data Plane provides the compute resources required to execute those workloads.
- For example:
    1. A user creates a Spark job through the Databricks Workspace.
    2. The job configuration and metadata are maintained by the Control Plane.
    3. The required compute resources are provisioned in the Data Plane.
    4. The cluster executes the Spark job.
    5. The processed data is stored in the customer's cloud storage.

- This is how the Control Plane and Data Plane work together to operate a typical Databricks platform.

### Connecting to External Data Sources

- A Databricks cluster can connect to external data sources, such as a MySQL database.
- It can extract data from the external source, process it within the Data Plane, and store the processed data in the customer's cloud storage.

### Main Purpose of the Control Plane

- The primary responsibility of the Control Plane is to **orchestrate and manage workloads** by maintaining the configurations and metadata required to provision compute resources and execute jobs.

---

## Roles in Databricks

There are four major administrative roles in Databricks:

1. Account Admin
2. Metastore Admin
3. Workspace Admin
4. Owner

### 1. Account Admin

- Has administrative privileges at the account level.
- Main responsibilities include:
    - Creating and managing workspaces.
    - Managing metastores and their assignments to workspaces.
    - Managing account-level users, groups, and service principals.
    - Managing account-level configurations and permissions.

### 2. Metastore Admin

- Has administrative privileges over the Unity Catalog metastore.
- Main responsibilities include:
    - Managing catalogs and other data objects.
    - Managing permissions and access controls across the metastore.
    - Granting and delegating `GRANT` permissions to other users.
    - Managing data governance at the metastore level.

### 3. Workspace Admin

- Has administrative privileges at the workspace level.
- Main responsibilities include:
    - Managing users, groups, and service principals within the workspace.
    - Managing workspace-level configurations.
    - Managing workspace assets and resources.
    - Controlling access to workspace-level resources.

### 4. Owner

- An owner is the user or principal who owns a particular data object.
- The owner has administrative control over that specific object.
- Main responsibilities include:
    - Managing permissions on the owned object.
    - Granting access to other users.
    - Transferring ownership, where permitted.

- Ownership is assigned at the individual object level, rather than being a platform-wide administrative role.