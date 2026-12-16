# Workspace and Notebooks

## Agenda

- Get familiar with the Databricks Workspace interface.
- Create our first notebook and compute resource.

## 1. Exploring the Databricks Workspace

- The options available on the left-hand navigation panel of a Databricks Workspace depend on the `roles and privileges` assigned to the user.

- The first option on the left-hand navigation panel is `Workspace`.
    - This is where workspace artifacts, such as notebooks, folders, and other files, are organized.
    - Navigation structure:
        - Workspace (Left-hand navigation) --> Workspace (Folder) --> Users
    - Under the `Users` folder, individual folders are created for users who have access to the workspace.
    - These folders provide users with a personal workspace to organize their artifacts.

## 2. Notebooks

- A notebook is an interactive development environment where you can write and execute code.
- A single notebook can support multiple programming languages.
    - For example: Python, SQL, Scala, and R.
    - You can switch between languages using `Magic Commands`.

- To execute notebook cells, you need to attach a suitable `Compute` resource.

### Notebook Interface

- On the left side of the notebook interface, you can find four icons:
    - **Table of Contents:** Displays the notebook's structure and helps navigate between sections.
    - **Workspace:** Provides access to workspace files and folders.
    - **Unity Catalog:** Provides access to catalogs, schemas, tables, and other governed data objects.
    - **Parameters:** Allows you to define and manage notebook parameters.

- On the right side of the notebook interface, you can find options such as:
    - **Version History:** Allows you to view previous versions of the notebook and restore an earlier version when required.

### Notebook Collaboration

- Databricks notebooks support collaborative development.
- Multiple users with the necessary permissions can access and work on the same notebook simultaneously.

## 3. Compute

- In order to execute a notebook, you need to attach a suitable compute resource.
- Compute provides the processing resources required to execute notebook commands and Spark workloads.

### Compute Configuration

- While creating a compute resource, always pay attention to the `Terminate after` configuration.
    - This setting automatically terminates the compute resource after a specified period of inactivity.
    - **Rationale:** Helps reduce unnecessary compute usage and associated costs.

## 4. Spark Session

- By default, a Spark session is available in a notebook when using Spark-based compute.
- The Spark session can be accessed through the predefined object `spark`.
- The `spark` object is an instance of `SparkSession`.
    - It acts as the entry point for interacting with Spark functionality.
    - It allows you to perform operations such as reading data, executing SQL queries, and creating DataFrames.

## 5. Magic Commands

- Databricks provides `Magic Commands` to execute code using different programming languages within the same notebook.
- For example:
    - `%python` - Execute Python code.
    - `%sql` - Execute SQL queries.
    - `%scala` - Execute Scala code.
    - `%r` - Execute R code.
    - `%md` - Write Markdown content.

- This allows you to combine multiple languages within a single notebook, depending on the requirements of your workload.