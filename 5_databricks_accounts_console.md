# Databricks Accounts Console

- **Agenda:**
    - Features and configurations available in the Databricks Accounts Console.

- **Accessing the Databricks Accounts Console:**
    - For Azure Databricks, use the following link to access the Accounts Console:
        - [Databricks Accounts Console](https://accounts.azuredatabricks.net/)
    - Once you log in, you can view the workspaces associated with your Databricks account.
    - You can manage and configure these workspaces from the Accounts Console.

- **Catalog Tab:**
    - The `Catalog` tab is used to create and manage Metastores.
    - Note: A Metastore is the `top-level container` in Unity Catalog.
        - It holds the metadata and governs access to the data managed by Unity Catalog.

- **User Management Tab:**
    - Account Admins have the privilege of managing users and identities at the account level (i.e., through the Accounts Console).
    - Users provisioned through Microsoft Entra ID can be made available in the Databricks account.
    - You can assign account-level roles and permissions to these users.
    - Apart from users, you can also manage:
        - `Service Principals`
        - `Groups`

    - **Service Principals:**
        - Service Principals are essentially `non-human identities` (similar to robot accounts) used by applications and automated processes to authenticate and interact with Databricks.
        - They allow applications and automated jobs to operate without depending on an individual user's identity.
        - Note: It is generally not a good practice to use an individual `User Principal` to execute production workloads.
            - **Rationale:** If the employee leaves the organization, their account might be disabled or deleted, causing dependent jobs and automated processes to fail.
            - Service Principals provide a more reliable identity for production workloads.

    - **Groups:**
        - Groups allow you to organize users and Service Principals based on their departments, roles, or responsibilities.
        - For example, assume an organization has two departments:
            - HR
            - Developers
        - HR employees should be able to access specific HR-related data, whereas Developers should have access to development-related data.
        - To achieve this:
            - Create separate groups for HR and Developers.
            - Assign the appropriate roles and permissions to each group.
            - Add the respective users or Service Principals to these groups.
        - Users and Service Principals inherit the permissions assigned to the groups they belong to.
        - This simplifies identity and access management by allowing permissions to be managed at the group level rather than individually.