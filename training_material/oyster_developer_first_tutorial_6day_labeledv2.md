# Oyster developer tutorial: six-day MVP path

This document keeps the Day 1 design and provisioning session from the
[original six-day tutorial](./oyster_developer_first_tutorial_6day_labeled.md)
and gives minimum viable steps for Days 2–6. Complete each day's acceptance
gate before moving on. Use synthetic training data and an approved development
workspace; do not use real customer data.

## [CORE] Use case: Oyster Bank – From Everyday Banking to Business Intelligence

### [CORE] The story behind the data platform

Imagine Oyster Bank, a growing retail bank serving thousands of individual
customers.

Every day, customers use their bank accounts to pay for groceries, shop online,
withdraw money and manage their savings. They have different types of accounts,
different debit cards and different banking needs.

Behind every transaction, there is a small piece of information about the
customer's financial activity.

But Oyster Bank wants to understand much more than individual transactions.

It wants to understand the bigger picture.

### [CORE] 1. Meet the customer

Let's follow Anna, an Oyster Bank customer.

Anna has been a customer for several years. She has a checking account and a
savings account. She also has a debit card connected to her checking account.

Like many customers, Anna's information changes over time.

She might move to a new address, update her personal details or open another
account.

Her banking activity changes too. Some months she spends very little, while in
other months she makes significantly more purchases.

From the bank's perspective, Anna is not just one record in a database. She is
connected to several business entities:

- Her customer profile.
- Her registered addresses.
- Her bank accounts.
- Her debit cards.
- Her financial transactions.

The bank needs to understand these connections.

### [CORE] 2. Every transaction tells a story

Throughout the month, Anna uses her checking account.

She buys groceries, pays utility bills, books a holiday and makes online
purchases.

Each operation creates a transaction record containing information such as:

- A unique transaction identifier.
- The account associated with the transaction.
- The transaction amount.
- The date and time of the transaction.

Over time, these transactions create a detailed picture of how Anna uses her
account.

But looking at individual transactions is not enough.

Oyster Bank wants to understand the customer's overall spending behaviour.

For example:

**How much has Anna spent during the last 30 calendar days?**

To answer this question, the bank needs to combine transaction data, account
information and a consistent calendar.

It also needs to include days when Anna did not make any transactions.
Otherwise, the calculation would not represent a complete 30-day period.

### [CORE] 3. Is the customer using the right debit card?

Oyster Bank offers different debit card tiers.

For example:

- Standard
- Gold
- Platinum

The recorded card tier represents the tier currently assigned to the card.

However, the bank would also like to calculate a spending-based tier using the
customer's recent account activity.

For this training exercise, the bank uses the following illustrative business
rules:

| Spending over the last 30 calendar days | Calculated tier |
|---|---|
| Below 2,000 | Standard |
| 2,000 to below 5,000 | Gold |
| 5,000 or more | Platinum |

Imagine Anna's spending over the last 30 days reaches 5,400.

Her calculated spending tier would therefore be Platinum.

But her debit card is still recorded as Gold.

This creates a mismatch.

The bank now has a useful business question:

**Are there customers whose current debit card tier does not reflect their
recent spending activity?**

The same analysis can identify customers whose spending has decreased and whose
recorded card tier may be higher than their calculated tier.

This is the business problem that our data platform will help investigate.

### [CORE] 4. The challenge: data is spread across different systems and structures

To answer these questions reliably, Oyster Bank needs to bring together
information from several business entities.

Customer information is maintained separately from addresses.

Accounts are connected to customers.

Debit cards are connected to accounts.

Transactions are associated with accounts and occur over time.

These relationships must be preserved during data processing.

There is another important challenge: business information changes.

A customer can change their name or address. A debit card can move from one tier
to another.

If the platform only stores the latest values, the bank may lose the ability to
investigate what was observed previously.

Oyster Bank therefore needs a solution that can retain raw deliveries, provide
queryable data, preserve observed changes and produce consistent analytical
results.

### [CORE] 5. Building the Oyster data platform

Our task as data engineers is to build this platform step by step.

We will use Microsoft Fabric as the main data platform.

The journey starts with generated source data and continues through several
processing layers.

**Implementation boundary:** Anna is a fictional example, not a real customer.
The implemented spend calculation is at **account/day** grain, not a combined
customer-wide total across checking and savings accounts. The training uses
synthetic file deliveries rather than live banking systems; the conceptual
story is broader than the columns supplied by the generator. The following
user story and six-day plan define the implementation scope and acceptance
gates.

### [CORE] Project user story

**As an Oyster Bank analyst, I want a repeatable, tested view of customers,
their addresses, accounts, debit cards and transactions, so that I can explain
account spending over the last 30 calendar days, compare the calculated
spending tier with the recorded card tier, and investigate observed changes
without losing their history.**

The developer delivers this story incrementally: agree on the conceptual and
physical designs, provision the development environment, land the five source
entities, build tested Warehouse models, and automate an accepted end-to-end
run. Use synthetic training data, not real customer data.

## [CORE] Six-day MVP plan

| Day | MVP outcome | Acceptance gate |
|---|---|---|
| 1 — Design and provision | Review the conceptual and physical designs; provision or confirm the capacity-backed development workspace and `lh_oyster_path`. | Both designs are completed and reviewed; the capacity-backed workspace and Lakehouse are accessible. |
| 2 — Landing Delta | Import and run the generator notebook from a Landing Raw pipeline, then load all five required source entities into Landing Delta. | All five entities are nonempty, queryable Delta tables in the Lakehouse. |
| 3 — dbt, sources, and Bronze | Configure dbt, register Landing sources, and build five typed Bronze models with snake_case columns. | dbt connects, sources resolve, `dbt debug` and `dbt parse` pass, and all five typed Bronze models build and pass key and relationship tests. |
| 4 — Silver SCD2 history | Build customer and address SCD2 history in Silver, including active-version flags, and check unchanged reruns. | Silver histories exist; active-row, history, and repeat-build checks pass. |
| 5 — Silver business model | Build the required Silver models from the accepted Bronze/history inputs. | Required models build; transaction grain, dimension relationships, and reconciliation checks pass. |
| 6 — Gold and end-to-end run | Build the Gold transaction fact and account/day snapshot, then run Landing and the success-gated dbt pipeline with a manual SQL metadata check between them. | Both Gold facts reconcile to Silver; repeating the accepted steps with unchanged inputs is safe. |

## [CORE] Day 1 — Design and provision

### [CORE] Day 1 Step 1: Core session

1. Read the Oyster business story and agree on the source-to-Landing boundary.
2. Produce and review a conceptual design covering entities, grains, keys, and
   cardinalities.
3. Produce and review a physical design mapping sources to Landing tables,
   types, storage layers, history ownership, and orchestration boundaries.
4. Confirm the intended development workspace, Fabric capacity, and access.
   Reuse an approved workspace where possible; provision one only if needed.
5. Create or confirm the `lh_oyster_path` Lakehouse in that workspace.
6. Record evidence that both designs are reviewed and that the workspace and
   Lakehouse are provisioned and accessible.

### [CORE] Day 1 Step 2: Conceptual design

| Entity | Grain and identity | Relationship |
|---|---|---|
| Customer | One customer; `CustomerID` | A customer can have zero or many addresses and accounts. |
| CustomerAddress | One recorded address; `AddressID` | Each address belongs to one customer; distinguish Permanent, Mailing, and Billing. |
| Account | One account; `AccountID` | Each account belongs to one customer and can have transactions and cards. |
| DebitCard | One card; `CardID` | Each card belongs to one account; its tier can change. |
| Transaction_Ledger | One transaction; `TransactionID` | Each transaction belongs to one account and has an amount and event timestamp. |

Walk through one customer, multiple addresses, an account, a card, and
transactions. Trace each child record to its parent and identify which keys
remain stable when names, addresses, or tiers change. The conceptual model
allows multiple cards per account, while current Bronze checks expect one card
per account; treat concurrent cards as a separate modelling decision.

### [CORE] Day 1 Step 3: Physical design

Record and review these implementation boundaries before ingestion:

| Component | Day 1 decision |
|---|---|
| Development boundary | Approved capacity-backed Fabric workspace containing `lh_oyster_path`; record the actual provisioned identifiers. |
| Raw inputs | Lakehouse `Files/landing/oyster/<batch>/`; all five entities come from the supplied sample-data generator. |
| Runtime configuration | Lakehouse `Files/config/oyster_path_core/tutorial_load_config.csv`; upload separately because Fabric Git integration does not deploy Lakehouse Files. |
| Landing storage | Managed Delta tables under Lakehouse Tables; business fields remain strings. |
| SQL read boundary | Lakehouse SQL analytics endpoint, schema `dbo`; refresh metadata and verify source visibility before dbt reads new Landing data. |
| Warehouse transformation | Development Warehouse for dbt Bronze, Silver, and Gold models, snapshots, and data-quality checks. |
| Execution boundary | Fabric notebooks for ingestion; local dbt for initial acceptance; later, the deployed dbt runner and success-gated pipeline. |

| Source filename prefix | Landing table | Key and relationship fields | Typed downstream contract |
|---|---|---|---|
| `Customer` | `ld_oys_customer` | `CustomerID` | Integer key; text names |
| `CustomerAddress` | `ld_oys_customeraddress` | `AddressID`, `CustomerID` | Integer keys; text address/type fields |
| `Account` | `ld_oys_account` | `AccountID`, `CustomerID` | Integer keys; decimal balance |
| `DebitCard` | `ld_oys_debitcard` | `CardID`, `AccountID` | Integer keys; text card tier |
| `Transaction_Ledger` | `ld_oys_transaction_ledger` | `TransactionID`, `AccountID` | Integer keys; decimal amount and timestamp |

The generator uses the filename prefix `CustomerAddress`; the canonical dbt
Landing table is `ld_oys_customeraddress`. Older batches using the prefix
`CustomerAdress` require a matching legacy configuration or regeneration.
Record source-to-target names in the five-entity mapping before loading.

### [EXTENDED PROJECT]

### [CORE] Acceptance criteria

- Conceptual design covering entities, grain, keys, and relationships is completed and reviewed.
- Physical design covering mappings, storage, types, history, and orchestration is completed and reviewed.
- A capacity-backed Fabric development workspace is accessible.
- The `lh_oyster_path` Lakehouse exists and is accessible.

Do not run the generator, load data, create pipelines, or set up dbt during
the Day 1 core session. Those are later increments.

## [CORE] Day 2 — Landing Delta

### [CORE] MVP steps

1. Start with the accepted workspace and Lakehouse from Day 1.
2. Import `nb_generate_deterministic_sample_data` from the local repository
   into the Fabric workspace.
3. Confirm its default Lakehouse is `lh_oyster_path` and review the imported
   code before running it.
4. Create `pl_jb_landing_raw` and add a Notebook activity that invokes the
   imported generator with the agreed training parameters.
5. Run the raw pipeline and verify that the generated files appear in the
   Lakehouse batch folder.
6. Build `nb_load_source_to_ld` incrementally: read one raw file, save it as
   Delta, and then parameterize the load.
7. Configure and run a Landing Delta pipeline that calls the notebook for all
   five entities using one selected batch.
8. Verify each target exists, is queryable, is nonempty, and has unique,
   populated business keys.

### [CORE] Day 2 Step 1: Import the generator notebook from your computer

Use the supplied `nb_generate_deterministic_sample_data` notebook from the
Oyster project's `files/sample_data/` folder. Choose its importable notebook
file, not the Fabric Git `.Notebook` source folder. The notebook and the
tutorial loader configuration must use the `CustomerAddress` filename prefix.
See Microsoft's [How to use notebooks](https://learn.microsoft.com/en-us/fabric/data-engineering/how-to-use-notebook).

1. In Fabric, open the Day 1 development workspace that contains
   `lh_oyster_path`.
2. From the workspace toolbar, select **Import notebook**.
3. Browse to the saved location and select the downloaded notebook.

4. Upload/import the file. Open the resulting notebook item and give it the
   workspace name `nb_generate_deterministic_sample_data` if Fabric assigns a
   different display name.
5. In the notebook's Lakehouse pane, select **Add lakehouse**, choose the
   existing `lh_oyster_path`, and make it the default Lakehouse. Confirm the
   notebook's first `%%configure` cell still points to this Lakehouse and is
   not frozen or skipped.
6. Inspect the imported parameter cell and code. Keep the notebook unchanged
   for the baseline run; it generates all five entities.
7. Save the notebook. If running it interactively as a smoke check, select
   **Run all** and confirm the output names the created batch and files before
   proceeding to pipeline authoring.

### [CORE] Day 2 Step 2: The pipeline big picture

The complete data flow runs in this order:

1. **Landing Raw:** a pipeline runs the generator notebook and saves the five
   source files in a timestamped Lakehouse folder.
2. **Landing Delta:** a pipeline reads the load configuration and calls the
   loader notebook for each entity, creating the Lakehouse Delta tables from
   one selected raw batch.
3. **dbt run:** after Landing Delta succeeds, refresh the Lakehouse SQL
   endpoint metadata and run dbt to build and test the Bronze, history, Silver,
   and Gold data used for reporting.
4. **Power BI semantic model refresh:** after the Gold data is ready, refresh
   the semantic model as appropriate for its storage mode, then verify the
   report against the updated Gold data.

Each stage depends on the preceding stage succeeding. Day 2 builds the first
two pipelines; the dbt models and end-to-end orchestration come in later days.
The Power BI refresh is a later step, not something the Day 2 pipelines
automatically perform.

### [CORE] Day 2 Step 3: Create the Landing Raw pipeline and call the notebook

1. Return to the workspace and select **New item** > **Data pipeline**. Name
   the pipeline `pl_jb_landing_raw`.
2. On the pipeline canvas, add a **Notebook** activity from the Activities
   pane. Select the activity and rename it `gen_source_data`.
3. In the activity's **Settings**, choose the imported
   `nb_generate_deterministic_sample_data` notebook from the same workspace.
4. Open **Base parameters**. Use **Auto-populate base parameters** if shown,
   then confirm the names and types match the notebook parameter cell. Set:

   | Notebook parameter | Type | Baseline value |
   |---|---|---|
   | `p_simulate_changes` | Int | `0` |

   This notebook's parameter cell exposes `p_simulate_changes` only. Its
   customer count is fixed in the notebook; `num_customers` and `anchor_date`
   are not pipeline parameters for this generator.
5. Open the pipeline **Parameters** tab and add `p_simulate_changes` (Int,
   default `0`). In the Notebook activity's Base parameters, select
   **Add dynamic content** and map:

   | Notebook base parameter | Dynamic value |
   |---|---|
   | `p_simulate_changes` | `@pipeline().parameters.p_simulate_changes` |

   This keeps the pipeline reusable while preserving a baseline default.
   For the MVP, run with `p_simulate_changes = 0`; use `1` only for a
   deliberate history-change exercise. If adapting the checked-in raw
   pipeline, remove its `num_customers` notebook base-parameter mapping: that
   mapping belongs to the other generator, not this imported notebook.
6. Save the pipeline. Select **Run** and use the default parameters for the
   baseline. Wait for the Notebook activity to finish successfully.
7. Open the activity output or notebook run details and record the batch
   timestamp. In `lh_oyster_path` > **Files**, verify that
   `landing/oyster/<batch timestamp>` contains CSV files with the prefixes
    `Customer`, `CustomerAddress`, `Account`, `DebitCard`, and
   `Transaction_Ledger`. The names contain the UTC run timestamp, for example
   `Customer_20261215T080000.csv`. The generator also writes nested
   Transaction_Ledger JSON; the CSV path is the Day 2 default.

The notebook runs as the identity of the user who last modified the pipeline,
not necessarily the person who selected **Run**. Ensure that identity can
access the workspace and Lakehouse. See Microsoft's
[Notebook activity](https://learn.microsoft.com/en-us/fabric/data-factory/notebook-activity)
documentation for activity settings and base-parameter behavior.

The raw pipeline only creates source files. It does not load Delta tables;
continue with the five-entity Landing Delta load before accepting Day 2.

### [CORE] Day 2 Step 4: Create `nb_load_source_to_ld`: read one raw file

The following exercises use one batch from the generator. They build a small
teaching version based on
[`nb_csv_load_source_to_ld`](../../fabric-artifacts/notebooks/nb_csv_load_source_to_ld.Notebook/notebook-content.py).
Use the development Lakehouse only: the write steps overwrite their target
tables.

1. In the workspace, select **New item** > **Notebook** and name it
   `nb_load_source_to_ld`.
2. Attach `lh_oyster_path` as the default Lakehouse. If the Lakehouse uses
   schemas, select `dbo` as the active schema for the notebook; otherwise use
   its default namespace. Restart the Spark session if you changed the default
   Lakehouse or schema.
3. In `lh_oyster_path` > **Files** > `landing/oyster`, open the batch created
    by the raw pipeline. Find the `Customer_...csv` file, select the ellipsis
    (**...**) on the right, then choose **Load data** > **Spark**. Fabric adds
    a code cell that reads the selected file into `df`.
4. Add a new code cell below the generated cell and run:

    ```python
    display(df)
    ```

5. Confirm the output contains `CustomerID`, `FirstName`, and `LastName`, and
    rows from the selected batch.

### [CORE] Day 2 Step 5: Set CSV schema inference

In the generated Spark read cell, use this option:

```python
.option("inferSchema", "false")
```

`inferSchema` is a Boolean CSV reader option with two values:

| Value | Behavior |
|---|---|
| `"false"` | Do not infer types; read CSV columns as strings. This is the Landing behavior used in this tutorial. |
| `"true"` | Infer column types from the CSV data. Spark may scan the input to determine those types. |

Keep it set to `"false"` so identifiers and other source values remain
strings in Landing; type conversion belongs in the downstream Bronze models.

### [CORE] Day 2 Step 6: Save the file as a Delta table

1. Add a second code cell and run it:

   ```python
   df.write.format("delta").mode("overwrite").saveAsTable("ld_oys_customer")
   ```

2. Refresh **Tables** in the Lakehouse and open `ld_oys_customer`. Add and run
   another cell to verify that the table contains rows:

   ```python
   display(spark.table("ld_oys_customer"))
   ```

### [CORE] Day 2 Step 7: Parameterize the load

Replace the exercise cells rather than leaving them in the notebook: a
pipeline run executes the notebook from the beginning.

1. Replace the first cell with the following. Replace the sample batch value
   with the actual 14-digit folder name. From the cell's **More options** menu,
   select **Toggle parameter cell**; confirm it is marked as a parameter cell.

   ```python
   p_batch_folder = "20261215070000"
   p_in_table_name = "Customer"
   p_target_table = "ld_oys_customer"
   ```

2. Delete the two remaining exercise cells. Add one new code cell after the
   parameter cell and paste the following:

   ```python
   import re
   from datetime import datetime
   from pyspark.sql.functions import col, trim

   tables = {
       "Customer": ("ld_oys_customer", "CustomerID", ["CustomerID", "FirstName", "LastName"]),
    "CustomerAddress": (
           "ld_oys_customeraddress", "AddressID",
           ["AddressID", "CustomerID", "AddressType", "Country", "PostalCode",
            "City", "Street", "HouseNumber"],
       ),
       "Account": ("ld_oys_account", "AccountID", ["AccountID", "CustomerID", "Balance"]),
    "DebitCard": ("ld_oys_debitcard", "CardID", ["CardID", "AccountID", "CardTier", "IsActive"]),
       "Transaction_Ledger": (
           "ld_oys_transaction_ledger", "TransactionID",
           ["TransactionID", "AccountID", "Amount", "Timestamp"],
       ),
   }
   if p_in_table_name not in tables:
       raise ValueError(f"Unknown source entity: {p_in_table_name}")
   target, key, required_columns = tables[p_in_table_name]
   if p_target_table != target:
       raise ValueError(f"Expected target {target}, got {p_target_table}")
   if not re.fullmatch(r"[0-9]{14}", p_batch_folder):
       raise ValueError("p_batch_folder must be a 14-digit batch folder name")
   batch_time = datetime.strptime(p_batch_folder, "%Y%m%d%H%M%S")
   filename = f"{p_in_table_name}_{batch_time:%Y%m%dT%H%M%S}.csv"
   source_path = f"Files/landing/oyster/{p_batch_folder}/{filename}"

   df = (
       spark.read
       .option("header", "true")
       .option("inferSchema", "false")
       .option("mode", "FAILFAST")
       .csv(source_path)
   )
   missing = set(required_columns) - set(df.columns)
   if missing:
       raise ValueError(f"Missing columns in {source_path}: {sorted(missing)}")
   if df.limit(1).count() == 0:
       raise ValueError(f"No data rows in {source_path}")
   if df.filter(col(key).isNull() | (trim(col(key)) == "")).limit(1).count():
       raise ValueError(f"Missing {key} in {source_path}")
   if df.groupBy(key).count().filter(col("count") > 1).limit(1).count():
       raise ValueError(f"Duplicate {key} in {source_path}")

   df.write.format("delta").mode("overwrite").saveAsTable(target)
   print(f"Loaded {source_path} into {target}: {spark.table(target).count()} rows")
   ```

3. Save the notebook and select **Run all**. With the Customer defaults,
   confirm that it loads the same file and table as the earlier exercise.
   Change all three parameter values together to test another configured
   entity, then restore the Customer defaults.

This minimal notebook loads exactly one complete CSV per entity from the
selected batch and replaces the corresponding current-state table. It fails
on missing files, required columns, empty input, or missing/duplicate business
keys. Unlike the reference loader, it does not combine previous batches or
write its technical metadata columns; it is not an incremental ledger or a
history loader. A later batch must be a complete extract before it replaces an
earlier one.

The checked-in tutorial implementation explicitly writes to `dbo` and enables
schema replacement for existing development tables. The adapted
`pl_jb_landing_delta` uses the same tutorial configuration and requires an
explicit batch folder. `pl_fl_master` runs the generator and passes its
returned batch folder to that pipeline, then stops; refresh and manually
verify SQL endpoint metadata before running dbt separately. The legacy
`num_customers` and `p_load_date` master parameters are no longer supported.
Do not run the generator concurrently: its second-resolution batch names can
collide.

### [CORE] Day 2 Step 8: Create the configuration

1. On your computer, create a UTF-8 text file named
   `tutorial_load_config.csv` with these exact contents:

   ```csv
   source_object_name,target_table
   Customer,ld_oys_customer
    CustomerAddress,ld_oys_customeraddress
   Account,ld_oys_account
   DebitCard,ld_oys_debitcard
   Transaction_Ledger,ld_oys_transaction_ledger
   ```

2. In `lh_oyster_path` > **Files**, create `config/oyster_path_core` if it
   does not exist. Upload the file into that folder. This tutorial-specific
   configuration does not replace the checked-in loader's configuration.

### [CORE] Day 2 Step 9: Create the Landing Delta pipeline

1. In the workspace, select **New item** > **Data pipeline** and name it
   `pl_jb_landing_delta_tutorial`.
2. On the pipeline **Parameters** tab, add a String parameter named
   `p_batch_folder`. Set its default to the 14-digit batch folder you inspected.
   Use the same folder for all five entities.
3. Add a **Lookup** activity named `lkp_load_config`. In its source settings,
   choose the workspace Lakehouse `lh_oyster_path`, the **Files** root, folder
   `config/oyster_path_core`, and file `tutorial_load_config.csv`. Choose
   delimited text, comma separator, and **First row as header**. Turn off
   **First row only** so that Lookup returns all five configuration rows.
4. Add a **ForEach** activity named `foreach_tables`. Connect Lookup to it
   with a **Success** dependency. In ForEach **Settings**, set **Items** to:

   ```text
   @activity('lkp_load_config').output.value
   ```

   Select **Sequential** for the exercise.
5. Open the ForEach activity's inner canvas and add a **Notebook** activity.
   Select `nb_load_source_to_ld`, then add these String base parameters using
   **Add dynamic content**:

   | Notebook base parameter | Dynamic value |
   |---|---|
   | `p_batch_folder` | `@pipeline().parameters.p_batch_folder` |
   | `p_in_table_name` | `@item().source_object_name` |
   | `p_target_table` | `@item().target_table` |

6. Save and run the pipeline with the selected batch folder. Inspect Lookup's
   output and confirm it contains all five rows. Confirm each ForEach notebook
   activity succeeds; a failure can leave earlier tables updated, so fix the
   cause and rerun the same batch.
7. Refresh **Tables** and check that all five target tables in the
   configuration exist and contain data. Query each table and compare its
   row count with the corresponding CSV in the selected batch.

Day 3 enables the address source in the tutorial project configuration.

### [EXTENDED PROJECT]

### [CORE] Acceptance criteria

- All five entities—Customer, CustomerAddress, Account, DebitCard, and Transaction_Ledger—are available as nonempty, queryable Delta tables in the Lakehouse.

## [CORE] Day 3 — dbt and sources

### [CORE] MVP steps

1. Reuse or create an isolated Python environment with the project's
   compatible dbt Fabric dependencies.
2. Configure the dbt Fabric profile for an approved development Warehouse and
   confirm the executing identity has the required access.
3. Register all five Landing relations in dbt source YAML, including the
   canonical address table name.
4. Run `dbt debug` and `dbt parse`.
5. Refresh the Lakehouse SQL endpoint metadata after Landing writes; query the
   five sources and compare their counts with the Day 2 checks.
6. Cast and rename the selected Landing columns in all five Bronze models,
   build the models, and run their key and relationship tests.

### [CORE] Day 3 Step 1: Set up the environment and project

The following steps use the existing `dbt_oyster_path` project as the starting
point. Work on a training branch with an isolated development Warehouse; do
not run `dbt init` over the existing project or overwrite an existing
environment.

1. Open PowerShell at the repository root. Create a dedicated tutorial
   environment if it does not exist; do not modify an existing `.venv`.

   ```powershell
   if (-not (Test-Path .\.venv-dbt-tutorial)) {
       python -m venv .venv-dbt-tutorial
       if ($LASTEXITCODE -ne 0) { throw "Virtual environment creation failed" }
       .\.venv-dbt-tutorial\Scripts\python.exe -m pip install "dbt-fabric==1.11.1" "dbt-core<1.12"
       if ($LASTEXITCODE -ne 0) { throw "dbt installation failed" }
   }
   .\.venv-dbt-tutorial\Scripts\python.exe -m pip check
   if ($LASTEXITCODE -ne 0) { throw "Dependency check failed" }
   .\.venv-dbt-tutorial\Scripts\dbt.exe --version
   ```

   If the environment already exists, confirm that it has `dbt-fabric==1.11.1`
   and `dbt-core` below 1.12 before continuing.

2. Activate the environment and enter the project:

   ```powershell
   .\.venv-dbt-tutorial\Scripts\Activate.ps1
   Set-Location .\dbt_oyster_path
   ```

   If activation is blocked, use `..\.venv-dbt-tutorial\Scripts\dbt.exe` in
   place of `dbt` in the commands below; do not change the machine's execution
   policy.
3. Open [`dbt_project.yml`](../dbt_project.yml) in the training project. Keep
    the existing model, schema, and path settings, except defer the
    `030_gold` folder entry until Day 6. If it is already present in the
    starting project, remove only that entry in the training copy; Day 6 adds
    it back when Gold is introduced. Under the existing `vars:` section, set
    the following values. Replace the Warehouse placeholder with the actual
    development Warehouse name:

   ```yaml
   vars:
     target_snapshot_db: "<development Warehouse name>"
        target_snapshot_schema: core_silver
     include_address: true
   ```

     Replace the existing `vars:` section; do not add a second one. Also add
     the snapshot defaults at the top level of `dbt_project.yml`, using the
     project's `name` as the key. This repository's name is
     `dbt_oyster_demo_test_core`; use `dbt_jenei` only if that is the actual
     project name in your copy:

     ```yaml
     snapshots:
         dbt_oyster_demo_test_core:
             +schema: core_silver
             +dbt_valid_to_current: "cast('9999-12-31' as datetime2(6))"
     ```

     The project-level `include_address` setting enables address models and
        snapshots without a command-line variable. The checked-in customer and
        address SQL snapshots set `target_schema='core_bronze'` inline; change
        both to `target_schema='core_silver'` in the training copy. Their inline
        `dbt_valid_to_current` setting overrides the project default; retain the
        matching end-date sentinel. Do not move or delete existing snapshot tables.

### [CORE] Day 3 Step 2: Configure the development profile

1. Create or confirm an isolated Fabric Warehouse in the development
   workspace. Obtain its SQL endpoint hostname and ensure your identity can
   write to the Warehouse and read the Lakehouse SQL endpoint. Install ODBC
   Driver 18 for SQL Server if it is not already available.
2. In the training copy of [`profiles.yml`](../profiles.yml), use this profile.
   Replace the placeholders with the development Warehouse SQL endpoint and
   Warehouse name. The database must match `target_snapshot_db` in
   `dbt_project.yml`.

   ```yaml
   dbt_oyster_demo_test:
     target: dev
     outputs:
       dev:
         type: fabric
         driver: "ODBC Driver 18 for SQL Server"
         server: "<development Warehouse SQL endpoint hostname>"
         port: 1433
         database: "<development Warehouse name>"
         schema: oystr
         authentication: CLI
         threads: 1
   ```

3. Sign in using the organization's approved Azure CLI process. Do not put
   passwords or tokens into the profile. Run:

   ```powershell
   dbt debug --profiles-dir .
   ```

   Continue only if the connection succeeds.

### [CORE] Day 3 Step 3: Register and verify the Landing sources

1. Open [`src_landing_delta_core.yml`](../models/000_source/src_landing_delta_core.yml).
   The following shows how to register Customer and Account in a new source
   file. Replace `lh_oyster_path_<initials>` with the actual Lakehouse name:

   ```yaml
   version: 2

   sources:
     - name: landing_delta_core
       database: "lh_oyster_path_<initials>"
       schema: dbo
       tables:
         - name: customer
           identifier: ld_oys_customer
         - name: account
           identifier: ld_oys_account
   ```

   Add the remaining tables in the same way using the mappings below. The
   existing project already contains all five declarations; keep them rather
   than replacing the file with this incomplete example. In the training
   copy, replace its database expression with the actual Lakehouse name and
   set the `customeraddress` identifier directly to `ld_oys_customeraddress`.
   Keep its existing `enabled` setting, which uses the project-level
   `include_address` value.

   | dbt source | Lakehouse table |
   |---|---|
   | `customer` | `ld_oys_customer` |
   | `customeraddress` | `ld_oys_customeraddress` |
   | `account` | `ld_oys_account` |
   | `debitcard` | `ld_oys_debitcard` |
   | `transaction` | `ld_oys_transaction_ledger` |

   The SQL endpoint schema is `dbo`. `source()` references these tables; it
   does not load them.
2. Run:

   ```powershell
   dbt parse --profiles-dir .
   ```

   If parsing succeeds, list the sources:

   ```powershell
   dbt ls --resource-type source --profiles-dir .
   ```

3. Refresh the Lakehouse SQL endpoint metadata after the Day 2 writes. In the
   Warehouse query editor, query each of the five `dbo` Landing tables through
   the Lakehouse SQL endpoint and compare their counts to Day 2. A successful
   parse or `dbt ls` does not prove that the tables are visible or current.

### [CORE] Day 3 Step 4: Define the Bronze type contract

Landing business fields remain strings. In the Day 3 Bronze models, explicitly
cast each selected business column to its appropriate Warehouse type and use
snake_case aliases:

| Source columns | Bronze type |
|---|---|
| `CustomerID`, `AccountID`, `CardID`, `TransactionID` | `INT` |
| `AddressID` | `BIGINT` |
| `Balance`, `Amount` | `DECIMAL(18, 4)` |
| `Timestamp` | `DATETIME2(6)` |
| `IsActive` | `BIT` |
| `FirstName`, `LastName`, `City` | `VARCHAR(200)` |
| `AddressType`, `Country`, `CardTier` | `VARCHAR(100)` |
| `PostalCode`, `HouseNumber` | `VARCHAR(50)` |
| `Street` | `VARCHAR(300)` |

Keep identifiers such as postal codes and house numbers as text to preserve
leading zeros. Trim customer names and card tiers before casting. Check that
source text fits the chosen lengths and that numeric and timestamp values are
valid before building; resolve invalid values instead of silently discarding
them. The following examples implement this contract, including the card's
`IsActive` field as `is_active`.

### [CORE] Day 3 Step 5: Understand dbt model materializations

A dbt model is a SQL query saved in the `models` directory. Its
`materialized` configuration determines how dbt makes the query available:

| Value | What dbt does |
|---|---|
| `view` | Creates a view; the query runs when the view is read. |
| `table` | Builds a persisted table from the query on each model run. |
| `incremental` | Creates a table on the first run, then processes rows according to the model's incremental logic and adapter strategy. |
| `ephemeral` | Does not create a standalone relation; dbt includes the query in dependent models. |

Supported strategies and options depend on the adapter. A materialization
does not by itself provide history or prevent duplicates. Use `table` for the
four current-state entities and `incremental` for transactions in this
exercise; snapshots record observed entity changes separately.

The project-level `models` configuration in `dbt_project.yml` assigns each
introduced model folder its default materialization and schema. At this point
in the tutorial, Gold has not been introduced, so the Day 3 configuration is:

```yaml
    dbt_oyster_demo_test_core:
        "010_bronze":
            +materialized: table
            +schema: core_bronze
        "020_silver":
            +materialized: table
            +schema: core_silver
        "050_dq":
            +materialized: view
            +schema: core_dq
```
Place these entries under `models` and retain the other existing project
settings. Day 6 adds the Gold entry. The following steps show the SELECT first,
then the config to place **above** it. Do not run incomplete exercise versions
over accepted tables; use the isolated training Warehouse.

### [CORE] Day 3 Step 6: Define the current entity models

The existing files contain these definitions. In a training copy, write or
review the SELECT first; then add the indicated config as the first line.
`source()` refers to the Landing source registered on Day 3.
`invocation_id` and `GETDATE()` record the dbt run and ingestion time.

**Naming boundary:** Landing/Delta tables keep the generator's CamelCase
column names exactly as supplied. Bronze is the first transformation layer,
so every Bronze output column is snake_case. A source read such as
`[AccountID]` therefore becomes `[account_id]`; `CustomerID` becomes
`customer_id`; `Balance` becomes `balance_amt`; and `TransactionID` becomes
`transaction_id`. Do not rename the Landing tables or change their source
column names. Silver and Gold continue with snake_case column names.

#### [CORE] Day 3 Step 6.1: Customer

In [`b_oys_customer.sql`](../models/010_bronze/b_oys_customer.sql), start with:

```sql
SELECT
    CAST([CustomerID] AS INT) AS [customer_id],
    CAST(TRIM([FirstName]) AS VARCHAR(200)) AS [first_nm],
    CAST(TRIM([LastName]) AS VARCHAR(200)) AS [last_nm],
    CAST('{{ invocation_id }}' AS VARCHAR(36)) AS [batch_id],
    CAST(GETDATE() AS DATETIME2(6)) AS [ingested_dttm]
FROM {{ source('landing_delta_core', 'customer') }}
```

Add above the SELECT:

```sql
{{ config(materialized='table') }}
```

#### [CORE] Day 3 Step 6.2: CustomerAddress

In [`b_oys_customer_address.sql`](../models/010_bronze/b_oys_customer_address.sql),
start with:

```sql
SELECT
    CAST([AddressID] AS BIGINT) AS [address_id],
    CAST([CustomerID] AS INT) AS [customer_id],
    CAST([AddressType] AS VARCHAR(100)) AS [address_type],
    CAST([Country] AS VARCHAR(100)) AS [country],
    CAST([PostalCode] AS VARCHAR(50)) AS [postal_code],
    CAST([City] AS VARCHAR(200)) AS [city],
    CAST([Street] AS VARCHAR(300)) AS [street],
    CAST([HouseNumber] AS VARCHAR(50)) AS [house_number],
    CAST('{{ invocation_id }}' AS VARCHAR(36)) AS [batch_id],
    CAST(GETDATE() AS DATETIME2(6)) AS [ingested_dttm]
FROM {{ source('landing_delta_core', 'customeraddress') }}
```

Add above the SELECT. The existing project enables this model when Day 3's
`include_address` variable is true:

```sql
{{ config(enabled=var('include_address', false), materialized='table') }}
```

#### [CORE] Day 3 Step 6.3: Account

In [`b_oys_account.sql`](../models/010_bronze/b_oys_account.sql), start with:

```sql
SELECT
    CAST([AccountID] AS INT) AS [account_id],
    CAST([CustomerID] AS INT) AS [customer_id],
    CAST([Balance] AS DECIMAL(18, 4)) AS [balance_amt],
    CAST('{{ invocation_id }}' AS VARCHAR(36)) AS [batch_id],
    CAST(GETDATE() AS DATETIME2(6)) AS [ingested_dttm]
FROM {{ source('landing_delta_core', 'account') }}
```

Add above the SELECT:

```sql
{{ config(materialized='table') }}
```

#### [CORE] Day 3 Step 6.4: DebitCard

In [`b_oys_debit_card.sql`](../models/010_bronze/b_oys_debit_card.sql), start with:

```sql
SELECT
    CAST([CardID] AS INT) AS [card_id],
    CAST([AccountID] AS INT) AS [account_id],
    CAST(TRIM([CardTier]) AS VARCHAR(100)) AS [card_tier_nm],
    CAST([IsActive] AS BIT) AS [is_active],
    CAST('{{ invocation_id }}' AS VARCHAR(36)) AS [batch_id],
    CAST(GETDATE() AS DATETIME2(6)) AS [ingested_dttm]
FROM {{ source('landing_delta_core', 'debitcard') }}
```

Add above the SELECT:

```sql
{{ config(materialized='table') }}
```

### [CORE] Day 3 Step 7: Build the current entity models

From `dbt_oyster_path`, use the Day 3 profile and project configuration:

```powershell
dbt run --profiles-dir . --select b_oys_customer b_oys_customer_address b_oys_account b_oys_debit_card
```

Continue only if the build succeeds.

### [CORE] Day 3 Step 8: Build the incremental transaction model

The checked-in `b_oys_transaction` is a rebuilt table and the project also
contains a transaction snapshot. For this exercise, use an isolated training
branch and Warehouse: replace the content of
[`models/010_bronze/b_oys_transaction.sql`](../models/010_bronze/b_oys_transaction.sql)
with the following query first. Do not use an already populated transaction
table from the old materialization as the training ledger.

```sql
WITH incoming AS (
    SELECT
        CAST([TransactionID] AS INT) AS [transaction_id],
        CAST([AccountID] AS INT) AS [account_id],
        CAST([Amount] AS DECIMAL(18, 4)) AS [transaction_amt],
        CAST([Timestamp] AS DATETIME2(6)) AS [transaction_dttm],
        CAST('{{ invocation_id }}' AS VARCHAR(36)) AS [batch_id],
        CAST(GETDATE() AS DATETIME2(6)) AS [ingested_dttm]
    FROM {{ source('landing_delta_core', 'transaction') }}
)
SELECT incoming.*
FROM incoming
{% if is_incremental() %}
WHERE NOT EXISTS (
    SELECT 1
    FROM {{ this }} AS existing
    WHERE existing.transaction_id = incoming.transaction_id
)
{% endif %}
```

Then add this config **above** the query before running the model:

```sql
{{ config(
    materialized='incremental',
    incremental_strategy='append',
    full_refresh=false
) }}
```

This assumes immutable, stable transaction IDs; new events can arrive with
older timestamps. It does not update existing events or handle concurrent
writers. `full_refresh=false` prevents a dbt full refresh from rebuilding the
ledger from only the latest Landing batch.

#### [CORE] Day 3 Step 8.1: Alternative: retain Landing metadata

If your existing Landing transaction table already contains the seven
`m_*` metadata columns below, this alternative renames the business columns
to snake_case in Bronze while retaining the Landing metadata unchanged:

```sql
{{ config(
    materialized = 'incremental',
    incremental_strategy = 'append',
    schema = 'bronze',
    alias = 'b_oys_transaction',
    full_refresh = false
) }}

WITH source_transactions AS (
    SELECT
        CAST([TransactionID] AS INT) AS transaction_id,
        CAST([AccountID] AS INT) AS account_id,
        CAST([Amount] AS DECIMAL(18, 4)) AS transaction_amt,
        CAST([Timestamp] AS DATETIME2(6)) AS transaction_dttm,
        m_source_dttm,
        m_source_file,
        m_valid_dt,
        m_company_cd,
        m_source_system_cd,
        m_table_nm,
        m_loaded_at_dttm
    FROM {{ source('landing_delta_core', 'transaction') }}
)

SELECT
    source_transactions.*
FROM source_transactions

{% if is_incremental() %}

WHERE NOT EXISTS (
    SELECT 1
    FROM {{ this }} AS existing
    WHERE existing.transaction_id = source_transactions.transaction_id
)

{% endif %}
```

This is not a drop-in replacement for the main tutorial model:

- The Day 2 teaching loader does **not** create those `m_*` columns. Verify
  that all seven already exist in the SQL-visible Landing table before using
  this alternative. Do not rename or overwrite Landing to make them appear.
- Like the main tutorial model, this alternative casts business fields from
    Landing strings. Its existing metadata columns must already have suitable
    types; the integer-key pre-load test below assumes integer transaction IDs.
- The Day 5 transaction fact casts `transaction_dttm` and does not require
  `batch_id` or `ingested_dttm`. It still requires compatible ID and amount
  types; verify its acceptance tests before switching.
- `schema = 'bronze'` can produce a schema combining the target schema and
  `bronze`; check the actual dbt output. `alias` names the physical table,
  not the dbt model used in `ref()` and selectors.

Disable the existing
[`b_oys_transaction_history`](../snapshots/b_oys_transaction_history.sql)
snapshot by adding `enabled=false,` inside its existing `config(...)` block.
Do not delete an existing history table. In
[`models/core_schema.yml`](../models/core_schema.yml), update the
`b_oys_transaction` description to say it is an incremental immutable ledger,
not a current extract with snapshot history.

Before the first load, create `tests/assert_transaction_input_keys.sql`:

```sql
WITH incoming AS (
    SELECT TRY_CAST([TransactionID] AS INT) AS transaction_id
    FROM {{ source('landing_delta_core', 'transaction') }}
)
SELECT transaction_id
FROM incoming
GROUP BY transaction_id
HAVING transaction_id IS NULL OR COUNT(*) > 1
```

This test fails for null, invalid, or duplicate IDs after conversion to the
ledger's integer key. Run it before the initial build:

```powershell
dbt test --profiles-dir . --select assert_transaction_input_keys
```

Only if the test passes, run:

```powershell
dbt run --profiles-dir . --select b_oys_transaction
```

After the ledger exists, create
`tests/assert_transaction_events_immutable.sql` to detect an incoming
existing ID whose business values differ:

```sql
WITH incoming AS (
    SELECT
        CAST([TransactionID] AS INT) AS transaction_id,
        CAST([AccountID] AS INT) AS account_id,
        CAST([Amount] AS DECIMAL(18, 4)) AS transaction_amt,
        CAST([Timestamp] AS DATETIME2(6)) AS transaction_dttm
    FROM {{ source('landing_delta_core', 'transaction') }}
)
SELECT incoming.transaction_id
FROM incoming
INNER JOIN {{ ref('b_oys_transaction') }} AS stored
    ON incoming.transaction_id = stored.transaction_id
WHERE EXISTS (
    SELECT incoming.account_id, incoming.transaction_amt, incoming.transaction_dttm
    EXCEPT
    SELECT stored.account_id, stored.transaction_amt, stored.transaction_dttm
)
```

Before **every subsequent** incremental load, run both tests and stop on
failure, then run the model:

```powershell
dbt test --profiles-dir . --select assert_transaction_input_keys assert_transaction_events_immutable
```

Only if both tests pass, run:

```powershell
dbt run --profiles-dir . --select b_oys_transaction
```

Run these steps sequentially for each selected batch. An ordinary `dbt build`
does not automatically make the conflict test a pre-load gate. The later
master pipeline must preserve this order and stop before the transaction load
if either test fails.

Run the existing Bronze model key and relationship tests before taking
snapshots:

```powershell
dbt test --profiles-dir . --select "b_oys_customer,test_type:generic" "b_oys_customer_address,test_type:generic" "b_oys_account,test_type:generic" "b_oys_debit_card,test_type:generic" "b_oys_transaction,test_type:generic"
```

Continue only if the tests pass.

### [EXTENDED PROJECT]

### [CORE] Day 3 Acceptance criteria

- dbt connects to the intended development Warehouse; `dbt debug` and `dbt parse` pass.
- All five Landing sources resolve and are visible through the SQL endpoint.
- All five Bronze models build with the agreed types and snake_case output columns.
- Bronze key and relationship tests pass, including the transaction pre-load key test.

## [CORE] Day 4 — Silver SCD2 history

### [CORE] MVP steps

1. Reuse the five typed, snake_case Bronze models accepted on Day 3.
2. Build customer and address SCD2 snapshots and active-version views in Silver.
3. Verify active keys, unchanged snapshot reruns, and incremental replay.

### [CORE] Day 4 Step 1: Initialize customer and address history

The customer and address SQL snapshots read the snake_case `b_oys_customer` and
`b_oys_customer_address` Bronze tables and store observed SCD2 versions in the
Silver schema. Their existing `b_` names are retained for dbt compatibility;
the configured target schema, not the name prefix, determines their layer.
Do not overwrite or migrate pre-existing history tables in another schema.

#### [CORE] Day 4 Step 1.1: Optional: staging views for YAML snapshots

The following is an alternative if you want YAML-defined snapshots to read
staging views. A YAML snapshot's `relation` selects the input relation;
`unique_key` and `check_cols` do not rename its columns. These views read the
typed, snake_case Bronze models accepted on Day 3.

Create `models/010_bronze/stg_customer_address.sql`:

```sql
{{ config(
    materialized = 'view',
    schema = 'bronze'
) }}

SELECT
    address_id,
    customer_id,
    address_type,
    country,
    postal_code,
    city,
    street,
    house_number
FROM {{ ref('b_oys_customer_address') }}
```

Create `models/010_bronze/stg_customer.sql`:

```sql
{{ config(
    materialized = 'view',
    schema = 'bronze'
) }}

SELECT
    customer_id,
    first_nm,
    last_nm
FROM {{ ref('b_oys_customer') }}
```

These views select already typed business columns from the Bronze tables and
omit ingestion metadata. Under the default dbt schema naming convention,
`schema = 'bronze'` is combined with the target schema; verify the actual
relation names in the dbt output.

Build the views before running snapshots:

```powershell
dbt run --profiles-dir . --select stg_customer stg_customer_address
if ($LASTEXITCODE -ne 0) { throw "Stop: customer staging views failed" }
```

The corresponding YAML snapshot definitions have these core settings:

```yaml
snapshots:
  - name: b_oys_customer_history
    description: SCD2 history of Bronze Customer.
    relation: ref('stg_customer')
    config:
      unique_key: customer_id
      strategy: check
      check_cols:
        - first_nm
        - last_nm

  - name: b_oys_customer_address_history
    description: SCD2 history of Bronze Customer Address.
    relation: ref('stg_customer_address')
    config:
      unique_key: address_id
      strategy: check
      check_cols:
        - customer_id
        - address_type
        - country
        - postal_code
        - city
        - street
        - house_number
```

This YAML is an **illustration of the relation and change-detection settings**,
not a drop-in replacement for the existing SQL snapshots. The existing
snapshots also configure their target, hard-delete invalidation, renamed
metadata columns and the current-row end-date sentinel used by the Day 5
model. Preserve and validate those settings when migrating to YAML. Do not
register SQL and YAML snapshots with the same names at the same time. Migrate
in an isolated training project and plan any existing history-table migration
before switching; do not delete existing history tables.

If this alternative is used in the Fabric pipeline, build the Bronze models
and then both staging views before the snapshot activity. Keep the selected
batch unchanged through the snapshot run.

#### [CORE] Day 4 Step 1.2: Build the Silver SQL snapshots

The customer snapshot uses `customer_id` as its unique key and detects changes
only in `first_nm` and `last_nm`. The address snapshot uses `address_id` as
its unique key and detects changes in its customer reference and address
fields. Each snapshot records observed versions through SCD2 metadata. It
does not create versions merely because dbt load metadata changed.

Missing keys are invalidated, so run both snapshots only after a successful
**complete** batch load. Before the first run, verify both snapshot definitions
in the training copy use `target_schema='core_silver'`, retain the sentinel
`dbt_valid_to_current` value, and reference the Day 3 Bronze models. Verify
the actual target database and schema in dbt output.

| Entity | Snapshot | Relation | Key | Checked business columns |
|---|---|---|---|---|
| Customer | `b_oys_customer_history` | `b_oys_customer` | `customer_id` | `first_nm`, `last_nm` |
| CustomerAddress | `b_oys_customer_address_history` | `b_oys_customer_address` | `address_id` | `customer_id`, `address_type`, `country`, `postal_code`, `city`, `street`, `house_number` |

```powershell
dbt snapshot --profiles-dir . --threads 1 --select b_oys_customer_history b_oys_customer_address_history
```

Account and debit-card history snapshots remain in the project for other
workflows, but this MVP does not run or depend on them. The Silver card
dimension reads the current `b_oys_debit_card` model directly. Do not delete
existing snapshot definitions or tables.

#### [CORE] Day 4 Step 1.3: Expose Silver active-version flags

Create `models/020_silver/s_oys_customer_history.sql`:

```sql
{{ config(materialized='view') }}

SELECT
    customer_id, first_nm, last_nm,
    m_scd_id, m_valid_from_dttm, m_valid_to_dttm,
    CAST(CASE WHEN m_valid_to_dttm = CAST('9999-12-31' AS DATETIME2(6))
        THEN 1 ELSE 0 END AS BIT) AS is_active
FROM {{ ref('b_oys_customer_history') }}
```

Create `models/020_silver/s_oys_customer_address_history.sql`:

```sql
{{ config(materialized='view') }}

SELECT
    address_id, customer_id, address_type, country, postal_code, city,
    street, house_number, m_scd_id, m_valid_from_dttm, m_valid_to_dttm,
    CAST(CASE WHEN m_valid_to_dttm = CAST('9999-12-31' AS DATETIME2(6))
        THEN 1 ELSE 0 END AS BIT) AS is_active
FROM {{ ref('b_oys_customer_address_history') }}
```

Build these Silver views after the snapshots:

```powershell
dbt run --profiles-dir . --select s_oys_customer_history s_oys_customer_address_history
```

Here `is_active` means the SCD2 version is current, not that a customer or
address is operationally active. The Bronze debit-card `is_active` is a
separate source business field and is not an SCD2 version flag.

### [CORE] Day 4 Step 2: Verify the results

1. In the Warehouse, check that all four entity models, the transaction
    ledger, the Silver snapshots, and both Silver history views exist. Group
    rows with `is_active = 1` by each business key and confirm no key has more
    than one active version. Confirm active flags match the end-date sentinel,
    including invalidated keys that have no active version.
2. Run the project's relevant Bronze key and relationship tests and resolve
   any failures. Compare source keys and transaction counts with the persisted
   models.
3. Record the row counts of the customer/address snapshots and transaction
   ledger. Rerun the transaction pre-load tests, incremental model, and the
    snapshot and Silver history view commands above against the unchanged batch.
    Confirm counts do not increase and transaction IDs remain unique.
4. For a deliberate changed batch, run Landing Delta successfully for all
   five entities, validate transactions, then rerun the models and the
    customer/address snapshots and Silver history views. Confirm changed
    customer or address attributes produce an inactive old version and an
    active new version, and only new transaction IDs are appended. Account and
   card attributes are current-state only; existing transaction changes must
   fail the conflict test rather than be silently accepted.

### [EXTENDED PROJECT]

### [CORE] Acceptance criteria

- Four current-state Bronze entity models and the incremental transaction model are built.
- Silver customer and address SCD2 histories are initialized with correct `is_active` flags.
- Essential key and current-row checks pass.
- A repeat build does not corrupt the data or add unnecessary history versions.

## [CORE] Day 5 — Silver business model

### [CORE] Day 5 Step 1: Understand the Silver model

Silver brings the accepted Day 4 data together for analysis:

| Model | Purpose |
|---|---|
| `s_dim_customer` | Customer versions with Permanent, Mailing, and Billing address columns. |
| `s_dim_card` | Current card and tier for each card. |
| `s_dim_account` | One row per account with its current customer and optional card attributes. |
| `s_dim_date` | Calendar dates used by the fact and Gold. |
| `s_fct_transaction` | One row per transaction, with keys to the dimensions. |

Use the existing models except for the customer dimension below. The card
dimension reads the current Bronze card model. Only customer and address
history are required by Silver; account and debit-card history snapshots are
not consumed by these models. Account and card attributes remain current-state.
Keep the Day 3 profile and project configuration, and complete the Day 3
models and transaction checks and Day 4 customer/address snapshots before starting.

### [CORE] Day 5 Step 2: How does a customer have three historical addresses?

The generator supplies address rows with types such as `PERMANENT`, `MAILING`,
and `BILLING`. There can be several address rows for one customer, so a plain
join by customer ID alone would multiply customer rows and could attach
addresses from the wrong time.

The customer and address snapshots retain the separate source histories.
This tutorial replaces the extra combined customer snapshot with a temporal
join in Silver. That removes one snapshot run, although the join needs to
split customer versions whenever an address starts or ends. Joining only at
the start of a customer version would miss address-only changes.

The query below creates boundaries from both histories, selects addresses
valid at each boundary, and pivots the three address types into columns. The
interval is start-inclusive and end-exclusive. A missing type is NULL. If
multiple addresses of the same type match, the highest address ID wins.

Customer and address snapshots record **observed** changes, not
source-effective history; changes between runs cannot be reconstructed. Run
both snapshots and the Silver history views after each accepted batch and
before rebuilding the customer dimension. As in
the original model, the first customer version is extended back to 1900 for
earlier transactions, and uses the address observed at the original customer
snapshot start. That is a training assumption, not evidence of an earlier
address. Card tier and account attributes use the current Landing batch, not
historical versions.

### [CORE] Day 5 Step 3: Build customer versions from the two histories

In the training copy, replace
[`s_dim_customer.sql`](../models/020_silver/s_dim_customer.sql) with this
query. The project already materializes Silver models as tables.

```sql
WITH customer_history AS (
    SELECT
        customer_id, first_nm, last_nm,
        CAST(m_valid_from_dttm AS DATETIME2(6)) AS observed_from,
        CAST(m_valid_to_dttm AS DATETIME2(6)) AS valid_to,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id ORDER BY m_valid_from_dttm
        ) AS version_number
    FROM {{ ref('s_oys_customer_history') }}
),
customer_versions AS (
    SELECT
        customer_id, first_nm, last_nm, observed_from, valid_to,
        CASE WHEN version_number = 1
            THEN CAST('1900-01-01' AS DATETIME2(6))
            ELSE observed_from
        END AS valid_from
    FROM customer_history
),
addresses AS (
    SELECT
        customer_id, address_id, UPPER(TRIM(address_type)) AS address_type,
        m_valid_from_dttm AS valid_from,
        m_valid_to_dttm AS valid_to,
        m_scd_id,
        CAST(NULLIF(CONCAT_WS(', ',
            NULLIF(TRIM(CONCAT_WS(' ',
                NULLIF(TRIM(street), ''), NULLIF(TRIM(house_number), '')
            )), ''),
            NULLIF(TRIM(city), ''), NULLIF(TRIM(postal_code), ''),
            NULLIF(TRIM(country), '')
        ), '') AS VARCHAR(800)) AS formatted_address
    FROM {{ ref('s_oys_customer_address_history') }}
),
boundaries AS (
    SELECT customer_id, valid_from AS boundary FROM customer_versions
    UNION
    SELECT customer_id, valid_to FROM customer_versions
    UNION
    SELECT c.customer_id, a.valid_from
    FROM customer_versions AS c
    JOIN addresses AS a ON a.customer_id = c.customer_id
        AND a.valid_from > c.observed_from AND a.valid_from < c.valid_to
    UNION
    SELECT c.customer_id, a.valid_to
    FROM customer_versions AS c
    JOIN addresses AS a ON a.customer_id = c.customer_id
        AND a.valid_to > c.observed_from AND a.valid_to < c.valid_to
),
intervals AS (
    SELECT customer_id, boundary AS valid_from,
        LEAD(boundary) OVER (PARTITION BY customer_id ORDER BY boundary) AS valid_to
    FROM boundaries
),
versions AS (
    SELECT
        i.customer_id, c.first_nm, c.last_nm, i.valid_from, i.valid_to,
        CASE WHEN i.valid_from < c.observed_from
            THEN c.observed_from ELSE i.valid_from END AS address_as_of
    FROM intervals AS i
    JOIN customer_versions AS c ON c.customer_id = i.customer_id
        AND i.valid_from >= c.valid_from AND i.valid_from < c.valid_to
    WHERE i.valid_to IS NOT NULL AND i.valid_from < i.valid_to
),
address_candidates AS (
    SELECT
        v.customer_id, v.valid_from, a.address_type, a.formatted_address,
        ROW_NUMBER() OVER (
            PARTITION BY v.customer_id, v.valid_from, a.address_type
            ORDER BY a.address_id DESC, a.valid_from DESC, a.m_scd_id DESC
        ) AS address_rank
    FROM versions AS v
    LEFT JOIN addresses AS a ON a.customer_id = v.customer_id
        AND a.valid_from <= v.address_as_of AND a.valid_to > v.address_as_of
),
address_columns AS (
    SELECT customer_id, valid_from,
        MAX(CASE WHEN address_type = 'PERMANENT' THEN formatted_address END) AS permanent_address,
        MAX(CASE WHEN address_type = 'MAILING' THEN formatted_address END) AS mailing_address,
        MAX(CASE WHEN address_type = 'BILLING' THEN formatted_address END) AS billing_address
    FROM address_candidates
    WHERE address_rank = 1
    GROUP BY customer_id, valid_from
)
SELECT
    CONVERT(VARCHAR(64), HASHBYTES('SHA2_256',
        CONCAT(CAST(v.customer_id AS VARCHAR(50)), '|',
            CONVERT(VARCHAR(50), v.valid_from, 121))), 2) AS s_dim_customer_sk,
    v.customer_id, TRIM(v.first_nm) AS first_nm, TRIM(v.last_nm) AS last_nm,
    CONCAT(TRIM(v.first_nm), ' ', TRIM(v.last_nm)) AS full_nm,
    a.permanent_address, a.mailing_address, a.billing_address,
    v.valid_from AS valid_from_dttm, v.valid_to AS valid_to_dttm,
    CAST(CASE WHEN v.valid_to >= CAST('9999-12-31' AS DATETIME2(6))
        THEN 1 ELSE 0 END AS BIT) AS is_active,
    CASE WHEN v.valid_to >= CAST('9999-12-31' AS DATETIME2(6))
        THEN 1 ELSE 0 END AS is_current_version_flag
FROM versions AS v
LEFT JOIN address_columns AS a ON a.customer_id = v.customer_id
    AND a.valid_from = v.valid_from
```

For example, a Mailing address changing from A to B splits the customer's
interval at the observed change: the earlier row shows A and the later row B.
The query may also split an interval when a non-selected competing address
changes. Use a fresh training Warehouse: changing historical boundaries may
change surrogate keys, so an existing deployment needs a separate migration
and downstream rebuild.

### [CORE] Day 5 Step 4: Create the date dimension

The existing [`s_dim_date.sql`](../models/020_silver/s_dim_date.sql) generates
one row per calendar day from 2015 through 2035. The key uses `YYYYMMDD` so
the transaction fact can join by date.

```sql
WITH Digits AS (
    SELECT 0 AS Digit UNION ALL SELECT 1 UNION ALL SELECT 2
    UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5
    UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8
    UNION ALL SELECT 9
),
DayOffsets AS (
    SELECT
        ones.Digit + 10 * tens.Digit + 100 * hundreds.Digit
            + 1000 * thousands.Digit AS DayOffset
    FROM Digits AS ones
    CROSS JOIN Digits AS tens
    CROSS JOIN Digits AS hundreds
    CROSS JOIN Digits AS thousands
),
DateSpine AS (
    SELECT
        DATEADD(day, DayOffset, CAST('2015-01-01' AS DATE)) AS CalendarDate
    FROM DayOffsets
    WHERE DayOffset <= DATEDIFF(day, CAST('2015-01-01' AS DATE), CAST('2035-12-31' AS DATE))
)

SELECT
    -- Surrogate Key: Smart Date Key format (YYYYMMDD) as an integer
    CAST(FORMAT(CalendarDate, 'yyyyMMdd') AS INT) AS s_dim_date_sk,

    CalendarDate AS full_dt,
    DATEPART(year, CalendarDate) AS calendar_year_num,
    DATEPART(quarter, CalendarDate) AS calendar_quarter_num,
    CONCAT('Q', DATEPART(quarter, CalendarDate)) AS calendar_quarter_nm,
    DATEPART(month, CalendarDate) AS month_of_year_num,
    CAST(FORMAT(CalendarDate, 'MMMM') AS VARCHAR(50)) AS month_nm,
    CAST(FORMAT(CalendarDate, 'MMM') AS VARCHAR(50)) AS month_short_nm,
    DATEPART(week, CalendarDate) AS week_of_year_num,
    DATEPART(day, CalendarDate) AS day_of_month_num,
    DATEPART(dayofyear, CalendarDate) AS day_of_year_num,
    DATEPART(weekday, CalendarDate) AS day_of_week_num,
    CAST(FORMAT(CalendarDate, 'dddd') AS VARCHAR(50)) AS day_nm,
    CAST(FORMAT(CalendarDate, 'ddd') AS VARCHAR(50)) AS day_short_nm,

    -- Business Flags
    CASE
        WHEN DATEPART(weekday, CalendarDate) IN (1, 7) THEN 1
        ELSE 0
    END AS is_weekend_flag,

    -- Year-Month string identifier (YYYY-MM)
    CAST(FORMAT(CalendarDate, 'yyyy-MM') AS VARCHAR(7)) AS year_month_cd

FROM DateSpine
```

The project's `020_silver` configuration materializes this model as a table.
The complete SQL for the other Silver models follows; each block corresponds
to the linked model file.

### [CORE] Day 5 Step 5: Create the card dimension

[`s_dim_card.sql`](../models/020_silver/s_dim_card.sql) reads current cards
from Bronze and creates stable card and account keys.

```sql
SELECT
    CONVERT(VARCHAR(64), HASHBYTES('SHA2_256', CAST(card_id AS VARCHAR(50))), 2)
        AS s_dim_card_sk,
    CONVERT(VARCHAR(64), HASHBYTES('SHA2_256', CAST(account_id AS VARCHAR(50))), 2)
        AS s_dim_account_sk,
    card_id,
    account_id,
    TRIM(card_tier_nm) AS card_tier_nm
FROM {{ ref('b_oys_debit_card') }}
```

### [CORE] Day 5 Step 6: Create the account dimension

[`s_dim_account.sql`](../models/020_silver/s_dim_account.sql) keeps the latest
Bronze account row, selects the current customer version, and attaches the
account's current card when available.

```sql
WITH latest_accounts AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY account_id
        ORDER BY ingested_dttm DESC, batch_id DESC, customer_id, balance_amt DESC
    ) AS account_rank
    FROM {{ ref('b_oys_account') }}
),
latest_customers AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY customer_id
        ORDER BY is_current_version_flag DESC, valid_from_dttm DESC, s_dim_customer_sk
    ) AS customer_rank
    FROM {{ ref('s_dim_customer') }}
),
current_cards AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY account_id
        ORDER BY card_id DESC, s_dim_card_sk
    ) AS card_rank
    FROM {{ ref('s_dim_card') }}
)
SELECT
    CONVERT(VARCHAR(64), HASHBYTES('SHA2_256', CAST(a.[account_id] AS VARCHAR(50))), 2) AS [s_dim_account_sk],
    c.[s_dim_customer_sk],
    a.[account_id],
    a.[customer_id],
    a.[balance_amt] AS [current_balance_amt],
    dc.[card_id],
    dc.[card_tier_nm]
FROM latest_accounts a
LEFT JOIN latest_customers c
    ON a.[customer_id] = c.[customer_id]
    AND c.[customer_rank] = 1
LEFT JOIN current_cards dc
    ON a.[account_id] = dc.[account_id]
    AND dc.[card_rank] = 1
WHERE a.[account_rank] = 1
```

### [CORE] Day 5 Step 7: Create the transaction fact

[`s_fct_transaction.sql`](../models/020_silver/s_fct_transaction.sql)
deduplicates transactions, assigns the customer version valid at transaction
time, and attaches the account, current card, and transaction date keys. The
explicit timestamp cast occurs before ranking, customer-history comparisons,
and date-key conversion; invalid timestamps fail the build rather than being
silently treated as missing. Ranking no longer uses ingestion metadata, so
duplicate IDs are ordered by transaction time, account ID and amount. The
Bronze pre-load checks must reject duplicate or changed events rather than
relying on this ranking to resolve conflicting deliveries.

```sql
WITH typed_transactions AS (
    SELECT
        transaction_id,
        account_id,
        transaction_amt,
        CAST(transaction_dttm AS DATETIME2(6)) AS transaction_dttm
    FROM {{ ref('b_oys_transaction') }}
),
latest_transactions AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY transaction_id
        ORDER BY transaction_dttm DESC, account_id, transaction_amt DESC
    ) AS transaction_rank
    FROM typed_transactions
),
source_transactions AS (
    SELECT
        t.[transaction_id],
        t.[account_id],
        t.[transaction_amt],
        t.[transaction_dttm]
    FROM latest_transactions t
    WHERE t.transaction_rank = 1
),
accounts AS (
    SELECT
        [s_dim_account_sk],
        [account_id],
        [customer_id]
    FROM {{ ref('s_dim_account') }}
),
customer_history AS (
    SELECT
        [s_dim_customer_sk],
        [customer_id],
        [valid_from_dttm],
        [valid_to_dttm]
    FROM {{ ref('s_dim_customer') }}
),
current_cards AS (
    SELECT
        [s_dim_card_sk],
        [account_id]
    FROM {{ ref('s_dim_card') }}
)
SELECT
    CONVERT(VARCHAR(64), HASHBYTES('SHA2_256', CAST(st.[transaction_id] AS VARCHAR(50))), 2) AS [s_fct_transaction_sk],
    COALESCE(dc.[s_dim_card_sk], 'UNASSIGNED') AS [s_dim_card_sk],
    a.[s_dim_account_sk],
    cu.[s_dim_customer_sk],
    CONVERT(INT, CONVERT(CHAR(8), st.[transaction_dttm], 112)) AS [s_dim_date_sk],
    st.[transaction_id],
    st.[account_id],
    st.[transaction_amt],
    st.[transaction_dttm]
FROM source_transactions st
INNER JOIN accounts a
    ON st.[account_id] = a.[account_id]
INNER JOIN customer_history cu
    ON a.[customer_id] = cu.[customer_id]
   AND st.[transaction_dttm] >= cu.[valid_from_dttm]
   AND st.[transaction_dttm] < cu.[valid_to_dttm]
LEFT JOIN current_cards dc
    ON st.[account_id] = dc.[account_id]
```

### [CORE] Day 5 Step 8: Build dimensions and the transaction fact

The customer and date dimension SQL, plus the card and account dimensions and
transaction fact above, provide the full Silver model code in one place. From
`dbt_oyster_path`, run the Silver models. dbt uses their `ref()` dependencies
to order the selected models; the Day 4 inputs must already exist.

```powershell
dbt run --profiles-dir . --select s_dim_customer s_dim_card s_dim_account s_dim_date s_fct_transaction
```

Continue only if the models build successfully. The fact joins a transaction
to the customer version whose interval contains the transaction timestamp
and to the current card for its account; the account dimension is also
current-state.

### [CORE] Day 5 Step 9: Verify the Silver result

Run the existing Silver model tests and the two count-reconciliation tests:

```powershell
dbt test --profiles-dir . --select "s_dim_customer,test_type:generic" "s_dim_card,test_type:generic" "s_dim_account,test_type:generic" "s_dim_date,test_type:generic" "s_fct_transaction,test_type:generic" account_count_matches_bronze transaction_count_matches_bronze
```

All tests must pass. Inspect a customer with the three supplied address
types in `s_dim_customer`, including its validity dates. Verify the values
against the corresponding address history at each interval's start. For the
first backdated interval, use the customer snapshot's original start instead.
If a later changed batch is available, compare the old and new customer
versions as well.

In the Warehouse, also check that each transaction timestamp falls within its
joined customer version's interval. Use the actual Silver schema shown in
dbt's output:

```sql
SELECT f.transaction_id, f.transaction_dttm, c.valid_from_dttm, c.valid_to_dttm
FROM <silver_schema>.s_fct_transaction AS f
JOIN <silver_schema>.s_dim_customer AS c
    ON f.s_dim_customer_sk = c.s_dim_customer_sk
WHERE f.transaction_dttm < c.valid_from_dttm
   OR f.transaction_dttm >= c.valid_to_dttm;
```

Replace `<silver_schema>` in both places. The query must return no rows.
The uniqueness and reconciliation tests also check that transactions are not
lost or multiplied.

### [EXTENDED PROJECT]

### [CORE] Acceptance criteria

- The required Silver models, including the customer dimension and transaction fact, build successfully.
- Transaction grain, dimension relationships, and reconciliation checks pass.

## [CORE] Day 6 — Gold and end-to-end run

### [CORE] MVP steps

1. Build the Gold dimensions, transaction-grain fact, and account/day
   spending snapshot from accepted Silver models.
2. Verify rolling spend uses a 30-calendar-day window, including zero-spend
   days, and classifies tiers using the documented demo thresholds.
3. Independently recalculate account/day spend from Silver transactions and
   compare it with Gold; run the Gold and upstream reconciliation tests.
4. Create or verify a Power BI semantic model bound to the development
   Warehouse Gold tables. Use `g_fct_periodic_spend_snapshot` as the account/day
   fact, with the Gold account and date dimensions; check the key relationships
   and confirm the model refreshes from the intended development data.
5. Add measures for the latest snapshot date, account count, rolling 30-day
   spend, tier mismatch rate, and upgrade/downgrade candidates. Evaluate
   snapshot measures on the latest date in the selected date range: the rolling
   daily snapshot is semi-additive and must not be summed across dates. Create
   both `[Upgrade Candidates]` and `[Downgrade Candidates]` measures using
   their corresponding Gold candidate flags.
6. Create a report page with KPI cards, a tier-alignment visual, and a date
   range slicer. Validate the measures and visual totals against the selected
   Gold snapshot before treating the report as accepted.
7. Connect a Fabric dbt job directly to the Azure DevOps project and run the
   dbt/Warehouse steps from a pipeline in the required order.
8. Run the pipeline against a verified Landing batch and inspect the Gold
   output, pipeline results, semantic-model binding/refresh, and report values.

### [CORE] Day 6 Step 1: Keep transaction detail in Gold

The Gold area contains five analytical objects: two account dimensions, a
date dimension, a transaction-grain fact, and an account/day periodic snapshot.
After the accepted Silver run and before creating these files, update
`dbt_project.yml`. Under `models.dbt_oyster_demo_test_core`, add this entry;
keep the existing Bronze, Silver, and data-quality entries:

```yaml
        "030_gold":
            +materialized: table
            +schema: core_gold
```

Gold models now inherit the table materialization and `core_gold` schema.
Create the complete files below after this configuration change.

#### [CORE] Day 6 Step 1.1: `models/030_gold/ga_dim_account.sql`

```sql
SELECT
    [s_dim_account_sk] AS [ga_dim_account_sk],
    [s_dim_customer_sk],
    [account_id],
    [customer_id],
    [current_balance_amt],
    [card_id],
    [card_tier_nm]
FROM {{ ref('s_dim_account') }}
```

#### [CORE] Day 6 Step 1.2: `models/030_gold/ga_dim_customer.sql`

```sql
SELECT
    [s_dim_customer_sk] AS [ga_dim_customer_sk],
    [customer_id],
    [first_nm],
    [last_nm],
    [full_nm]
FROM {{ ref('s_dim_customer') }}
```

#### [CORE] Day 6 Step 1.3: `models/030_gold/g_dim_date.sql`

```sql
SELECT
    [s_dim_date_sk] AS [g_dim_date_sk],
    [full_dt],
    [calendar_year_num],
    [calendar_quarter_num],
    [calendar_quarter_nm],
    [month_of_year_num],
    [month_nm],
    [month_short_nm],
    [week_of_year_num],
    [day_of_month_num],
    [day_of_year_num],
    [day_of_week_num],
    [day_nm],
    [day_short_nm],
    [is_weekend_flag],
    [year_month_cd]
FROM {{ ref('s_dim_date') }}
```

#### [CORE] Day 6 Step 1.4: `models/030_gold/g_fct_transaction.sql`

This model copies the Silver transaction grain unchanged. The first column
renames the surrogate key for the Gold fact contract.

```sql
{{ config(materialized='table') }}

SELECT
    s_fct_transaction_sk AS [g_fct_transaction_sk],
    s_dim_account_sk,
    s_dim_customer_sk,
    s_dim_card_sk,
    s_dim_date_sk,
    transaction_id,
    account_id,
    transaction_amt,
    transaction_dttm
FROM {{ ref('s_fct_transaction') }}
```

The project's Gold folder materializes each model as a table. This fact retains
one row per transaction. `g_fct_periodic_spend_snapshot` is a separate
account/day fact and continues to calculate from the Silver transaction fact.
Do not join the two facts directly.

#### [CORE] Day 6 Step 1.5: `models/030_gold/g_fct_periodic_spend_snapshot.sql`

The snapshot creates a date/account spine, joins the current Silver account,
customer, and card states, calculates each account/day spend, and applies a
29-predecessor plus current-row window. It therefore covers 30 calendar days
and returns the 2026-09-15 demo snapshot, including accounts with zero spend.
The window covers 2026-08-17 through 2026-09-15, including all default
generator transaction dates.

```sql
WITH date_spine AS (
    SELECT [s_dim_date_sk] AS [date_sk], [full_dt] AS [full_date]
    FROM {{ ref('s_dim_date') }}
    WHERE [full_dt] BETWEEN
        DATEADD(day, -29, CAST('2025-01-01' AS DATE))
        AND CAST(GETDATE() AS DATE)
),
active_accounts AS (
    SELECT DISTINCT [account_id]
    FROM {{ ref('s_dim_account') }}
),
daily_account_spine AS (
    SELECT
        d.[date_sk],
        d.[full_date],
        a.[account_id],
        DATEADD(day, 1, CAST(d.[full_date] AS DATETIME2(6))) AS [next_day_start_ts]
    FROM date_spine d
    CROSS JOIN active_accounts a
),
accounts AS (
    SELECT
        [s_dim_account_sk] AS [account_sk],
        [account_id],
        [customer_id]
    FROM {{ ref('s_dim_account') }}
),
customer_history AS (
    SELECT
        [s_dim_customer_sk] AS [customer_sk],
        [customer_id],
        [valid_from_dttm] AS [valid_from_ts],
        [valid_to_dttm] AS [valid_to_ts]
    FROM {{ ref('s_dim_customer') }}
),
current_card_states AS (
    SELECT
        [s_dim_account_sk] AS [account_sk],
        [s_dim_card_sk] AS [card_sk],
        [card_id],
        [card_tier_nm] AS [card_tier]
    FROM {{ ref('s_dim_card') }}
),
daily_transactions AS (
    SELECT
        [s_dim_account_sk] AS [account_sk],
        CAST([transaction_dttm] AS DATE) AS [transaction_date],
        SUM([transaction_amt]) AS [daily_spend_amount]
    FROM {{ ref('s_fct_transaction') }}
    GROUP BY [s_dim_account_sk], CAST([transaction_dttm] AS DATE)
),
rolling_spend AS (
    SELECT
        s.[date_sk],
        s.[full_date],
        s.[account_id],
        da.[account_sk],
        cu.[customer_sk],
        dc.[card_sk],
        dc.[card_id],
        COALESCE(dc.[card_tier], 'Standard') AS [actual_card_tier],
        SUM(COALESCE(t.[daily_spend_amount], 0)) OVER (
            PARTITION BY s.[account_id]
            ORDER BY s.[full_date]
            ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
        ) AS [rolling_30_day_spend]
    FROM daily_account_spine s
    INNER JOIN accounts da
        ON s.[account_id] = da.[account_id]
    OUTER APPLY (
        SELECT TOP (1) ch.[customer_sk]
        FROM customer_history ch
        WHERE da.[customer_id] = ch.[customer_id]
          AND ch.[valid_from_ts] < s.[next_day_start_ts]
        ORDER BY ch.[valid_from_ts] DESC, ch.[customer_sk]
    ) cu
    LEFT JOIN daily_transactions t
        ON da.[account_sk] = t.[account_sk]
       AND s.[full_date] = t.[transaction_date]
    LEFT JOIN current_card_states dc
        ON da.[account_sk] = dc.[account_sk]
)
SELECT
    CONVERT(VARCHAR(64), HASHBYTES(
        'SHA2_256',
        CONCAT(CAST([date_sk] AS VARCHAR(20)), '_', CAST([account_id] AS VARCHAR(50)))
    ), 2) AS [g_fct_periodic_spend_snapshot_sk],
    [date_sk] AS [s_dim_date_sk],
    [full_date] AS [snapshot_dt],
    [account_sk] AS [s_dim_account_sk],
    [account_id],
    [customer_sk] AS [s_dim_customer_sk],
    [card_sk] AS [s_dim_card_sk],
    [card_id],
    [actual_card_tier] AS [actual_card_tier_nm],
    [rolling_30_day_spend] AS [rolling_30_day_spend_amt],
    CASE
        WHEN [rolling_30_day_spend] >= 5000.00 THEN 'Platinum'
        WHEN [rolling_30_day_spend] >= 2000.00 THEN 'Gold'
        ELSE 'Standard'
    END AS [calculated_spending_tier_nm],
    CASE
        WHEN [rolling_30_day_spend] >= 5000.00
             AND [actual_card_tier] IN ('Standard', 'Gold') THEN 1
        WHEN [rolling_30_day_spend] >= 2000.00
             AND [actual_card_tier] = 'Standard' THEN 1
        ELSE 0
    END AS [is_upgrade_candidate_flag],
    CASE
        WHEN [actual_card_tier] = 'Platinum'
             AND [rolling_30_day_spend] < 5000.00 THEN 1
        WHEN [actual_card_tier] = 'Gold'
             AND [rolling_30_day_spend] < 2000.00 THEN 1
        ELSE 0
    END AS [is_low_spend_premium_anomaly_flag],
    CASE
        WHEN [actual_card_tier] = 'Platinum'
             AND [rolling_30_day_spend] < 5000.00 THEN 1
        WHEN [actual_card_tier] = 'Gold'
             AND [rolling_30_day_spend] < 2000.00 THEN 1
        ELSE 0
    END AS [is_downgrade_candidate_flag],
    CASE
        WHEN [rolling_30_day_spend] >= 5000.00
             AND [actual_card_tier] = 'Platinum' THEN 'Aligned'
        WHEN [rolling_30_day_spend] >= 2000.00
             AND [rolling_30_day_spend] < 5000.00
             AND [actual_card_tier] = 'Gold' THEN 'Aligned'
        WHEN [rolling_30_day_spend] < 2000.00
             AND [actual_card_tier] = 'Standard' THEN 'Aligned'
        ELSE 'Misaligned'
    END AS [alignment_status_cd],
    CAST(GETDATE() AS DATETIME2(6)) AS [snapshot_materialized_dttm]
FROM rolling_spend
WHERE [full_date] = CAST('2026-09-15' AS DATE)
```

#### [CORE] Day 6 Step 1.6: Gold model contracts

Add the Gold entries to `models/core_schema.yml`. Keep the existing Silver and
Bronze entries, and append the following transaction-fact contract and
reconciliation columns:

```yaml
  - name: g_fct_transaction
    description: "One row per Silver transaction; no account/day aggregation."
    columns:
      - name: g_fct_transaction_sk
        data_tests: [not_null, unique]
      - name: transaction_id
        data_tests: [not_null, unique]
      - name: s_dim_account_sk
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('ga_dim_account')
                field: ga_dim_account_sk
      - name: s_dim_customer_sk
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('ga_dim_customer')
                field: ga_dim_customer_sk
      - name: s_dim_date_sk
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('g_dim_date')
                field: g_dim_date_sk
      - name: transaction_amt
        data_tests: [not_null]
      - name: transaction_dttm
        data_tests: [not_null]
```

The existing `g_fct_periodic_spend_snapshot` YAML entry should retain key,
relationship, accepted-value, and uniqueness tests. In particular, verify
`is_downgrade_candidate_flag` and add the flag to the snapshot contract if it
is not already present:

```yaml
      - name: is_downgrade_candidate_flag
        data_tests:
          - accepted_values:
              arguments:
                values: [0, 1]
```

#### [CORE] Day 6 Step 1.7: Transaction reconciliation test

Create `tests/gold_transaction_count_matches_silver.sql`:

```sql
WITH reconciliation AS (
    SELECT
        (SELECT COUNT_BIG(*) FROM {{ ref('g_fct_transaction') }}) AS [gold_row_count],
        (SELECT COUNT_BIG(DISTINCT [transaction_id]) FROM {{ ref('g_fct_transaction') }}) AS [gold_distinct_transaction_count],
        (SELECT COUNT_BIG(*) FROM {{ ref('s_fct_transaction') }}) AS [silver_row_count],
        (SELECT COUNT_BIG(DISTINCT [transaction_id]) FROM {{ ref('s_fct_transaction') }}) AS [silver_distinct_transaction_count],
        (SELECT COALESCE(SUM([transaction_amt]), 0) FROM {{ ref('g_fct_transaction') }}) AS [gold_transaction_amount],
        (SELECT COALESCE(SUM([transaction_amt]), 0) FROM {{ ref('s_fct_transaction') }}) AS [silver_transaction_amount]
)
SELECT *
FROM reconciliation
WHERE [gold_row_count] <> [silver_row_count]
   OR [gold_distinct_transaction_count] <> [silver_distinct_transaction_count]
   OR [gold_transaction_amount] <> [silver_transaction_amount]
```

The snapshot reconciliation test remains:

```sql
WITH expected_spend AS (
    SELECT
        g.[g_fct_periodic_spend_snapshot_sk],
        g.[rolling_30_day_spend_amt],
        g.[calculated_spending_tier_nm],
        COALESCE(SUM(t.[transaction_amt]), 0) AS [expected_spend_amt]
    FROM {{ ref('g_fct_periodic_spend_snapshot') }} g
    LEFT JOIN {{ ref('s_fct_transaction') }} t
        ON g.[s_dim_account_sk] = t.[s_dim_account_sk]
       AND t.[transaction_dttm] >= DATEADD(day, -29, CAST(g.[snapshot_dt] AS DATETIME2(6)))
       AND t.[transaction_dttm] < DATEADD(day, 1, CAST(g.[snapshot_dt] AS DATETIME2(6)))
    GROUP BY
        g.[g_fct_periodic_spend_snapshot_sk],
        g.[rolling_30_day_spend_amt],
        g.[calculated_spending_tier_nm]
)
SELECT *
FROM expected_spend
WHERE [rolling_30_day_spend_amt] <> [expected_spend_amt]
   OR [calculated_spending_tier_nm] <> CASE
       WHEN [expected_spend_amt] >= 5000.00 THEN 'Platinum'
       WHEN [expected_spend_amt] >= 2000.00 THEN 'Gold'
       ELSE 'Standard'
   END
```

Build both Gold facts and their dimensions after the accepted Silver run:

```powershell
dbt run --profiles-dir . --select ga_dim_account ga_dim_customer g_dim_date g_fct_transaction g_fct_periodic_spend_snapshot
```

Run the Gold contracts and reconciliation tests:

```powershell
dbt test --profiles-dir . --select "g_fct_transaction,test_type:generic" "g_fct_periodic_spend_snapshot,test_type:generic" gold_transaction_count_matches_silver spend_snapshot_matches_ledger
if ($LASTEXITCODE -ne 0) { throw "Stop: Gold acceptance tests failed" }
```

In the Warehouse, compare the Gold and Silver transaction fact row counts,
distinct transaction IDs, and total amounts; they must match. Also verify
that Gold has no duplicate or null transaction IDs. Reconcile the snapshot's
rolling amounts separately as described above.

```sql
-- Transaction fact reconciliation
SELECT
    (SELECT COUNT_BIG(*) FROM oystr.g_fct_transaction) AS [gold_rows],
    (SELECT COUNT_BIG(*) FROM oystr.s_fct_transaction) AS [silver_rows],
    (SELECT COUNT_BIG(DISTINCT transaction_id) FROM oystr.g_fct_transaction) AS [gold_distinct_ids],
    (SELECT COUNT_BIG(DISTINCT transaction_id) FROM oystr.s_fct_transaction) AS [silver_distinct_ids],
    (SELECT COALESCE(SUM(transaction_amt), 0) FROM oystr.g_fct_transaction) AS [gold_amount],
    (SELECT COALESCE(SUM(transaction_amt), 0) FROM oystr.s_fct_transaction) AS [silver_amount];

-- Gold must not introduce duplicate or null transaction IDs
SELECT transaction_id, COUNT_BIG(*) AS [row_count]
FROM oystr.g_fct_transaction
WHERE transaction_id IS NULL
GROUP BY transaction_id
UNION ALL
SELECT transaction_id, COUNT_BIG(*) AS [row_count]
FROM oystr.g_fct_transaction
GROUP BY transaction_id
HAVING COUNT_BIG(*) > 1;

-- Verify candidate counts on the latest snapshot date
DECLARE @LatestDate DATE = (
    SELECT CAST(MAX(snapshot_dt) AS DATE)
    FROM oystr.g_fct_periodic_spend_snapshot
);

SELECT
    @LatestDate AS [latest_snapshot_dt],
    SUM(is_upgrade_candidate_flag) AS [upgrade_candidates],
    SUM(is_downgrade_candidate_flag) AS [downgrade_candidates],
    SUM(CASE WHEN alignment_status_cd = 'Misaligned' THEN 1 ELSE 0 END) AS [misaligned_accounts],
    COUNT_BIG(*) AS [total_accounts]
FROM oystr.g_fct_periodic_spend_snapshot
WHERE snapshot_dt = @LatestDate;
```

### [CORE] Day 6 Step 2: Run the Azure DevOps dbt project from a Fabric pipeline

Use a **Fabric dbt job** and **dbt job activities**. The job reads the
project directly from an Azure DevOps branch; a notebook, project ZIP, or
personal access token is not needed for this path.

#### [CORE] Day 6 Step 2.1: Prepare the development project

1. Complete the Day 4 and Day 5 exercises once in the isolated development
   Warehouse, including the initial incremental transaction load. The
   subsequent pipeline runs the immutability test against that existing
   ledger; it cannot run that test before the ledger exists.
2. Commit and push the accepted training changes to the chosen Azure DevOps
    branch, including the Silver snapshot targets and history views, direct-join
    customer model, disabled customer business snapshot, card snapshot
    dependency change, incremental transaction model, both transaction tests,
    and `g_fct_transaction`. Do not commit passwords or tokens.
3. Ensure the committed `dbt_project.yml` contains `include_address: true`
   and the development snapshot database, and the source YAML names the
   development Lakehouse and address table. The dbt job's target connection
   must point to the same Warehouse as the snapshot database.

The job reads the latest commit on its configured branch for each activity
run. Keep that branch unchanged for the duration of a pipeline run; otherwise
different activities can execute different code. Record the branch and
commit used for the run.

#### [CORE] Day 6 Step 2.2: Create and test the dbt job

1. In the capacity-backed Fabric workspace, select **New item** > **dbt job**.
   Name it `dbt_oyster_path`.
2. Select **Connect to a Git project** > **Azure DevOps - Source control**.
   Enter the Azure DevOps repository URL and a connection name, choose
   **Organizational account**, sign in, and select **Next**.
3. Select the branch containing the accepted code. Set **Folder path** to
   `dbt_oyster_path`, the folder containing `dbt_project.yml`.
4. Choose the development Fabric Warehouse as the target and enter `oystr`
   as the schema. Clear **Seed data?** for this exercise, then select
   **Connect**. The target connection configured in Fabric is used by the
   job; do not assume the notebook's local CLI sign-in is available.
5. Do not run an unselected job: it could execute models outside the intended
   sequence. Validate the connection using the explicitly selected activities
   in the pipeline below, and confirm their output targets the intended
   development Warehouse.

You need Fabric workspace Contributor or higher, Azure DevOps repository
read access, Warehouse read/write access, and read access to the Lakehouse
SQL endpoint. Check the identities used by both the Git and target
connections. The managed dbt job runtime can use different dbt adapter
versions from the local tutorial environment; if the project does not parse
or run with that runtime, stop and resolve compatibility before proceeding.

#### [CORE] Day 6 Step 2.3: Create the dbt/Warehouse pipeline

1. In the workspace, create a **Data pipeline** named
   `pl_jb_dbt_warehouse_tutorial`.
2. Add a **dbt job** activity. In **Settings**, select or create a dbt job
   connection, then choose the workspace and `dbt_oyster_path`. For the
   development exercise, use an authorized organizational account.
3. Add the remaining dbt job activities and connect them in the order below
   with **Success** dependencies. For each activity, select the same job and
   set **Option** and **Select** as shown. Set **Thread** to `1` for the
   customer/address snapshot activity. Leave **Full refresh** off.

   | Activity | Option | Select |
   |---|---|---|
   | Validate transactions (initial load) | `test` | `assert_transaction_input_keys` |
   | Build Bronze | `run` | `b_oys_customer b_oys_customer_address b_oys_account b_oys_debit_card b_oys_transaction` |
   | Check Bronze | `test` | `b_oys_customer,test_type:generic b_oys_customer_address,test_type:generic b_oys_account,test_type:generic b_oys_debit_card,test_type:generic b_oys_transaction,test_type:generic` |
   | Snapshot customer/address history | `snapshot` | `b_oys_customer_history b_oys_customer_address_history` |
    | Build Silver history views | `run` | `s_oys_customer_history s_oys_customer_address_history` |
   | Build Silver | `run` | `s_dim_customer s_dim_card s_dim_account s_dim_date s_fct_transaction` |
   | Check Silver | `test` | `s_dim_customer,test_type:generic s_dim_card,test_type:generic s_dim_account,test_type:generic s_dim_date,test_type:generic s_fct_transaction,test_type:generic account_count_matches_bronze transaction_count_matches_bronze` |
   | Build Gold | `run` | `ga_dim_account ga_dim_customer g_dim_date g_fct_transaction g_fct_periodic_spend_snapshot` |

   Use the **Select** field, not a full command such as `dbt run`. Selectors
   are space-separated. A failed validation must prevent the Bronze load;
   do not replace this sequence with a single unchecked `dbt build`. After
   the transaction ledger exists, add `assert_transaction_events_immutable`
   to this validation activity for every subsequent batch.
4. Save the pipeline. After Landing Delta has completed for the selected
   batch, refresh the Lakehouse SQL analytics endpoint metadata and compare
   all five SQL-visible tables with the selected batch. Check row values or
   keys, not just counts: the tutorial loader does not add a batch identifier.
   Then run the dbt/Warehouse pipeline and inspect every activity and its dbt
   output.
   Reconcile the two Gold facts, then repeat against the unchanged batch and
   check the Day 4 rerun criteria.

The metadata refresh and batch-visibility check in this MVP are **manual
prerequisites**, not an automated pipeline activity. Do not connect this
pipeline immediately after Landing in an unattended master and assume the
SQL endpoint is current: the dbt job does not perform that refresh. For a
fully automated master, first add and verify an explicit metadata-refresh and
batch-visibility gate between Landing and this pipeline.

Microsoft references:
[Azure DevOps dbt job](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-run-azure-devops),
[dbt job activity](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-job-activity),
and [dbt job runtime](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-job-overview).

### [CORE] Day 6 Step 3: Create the semantic model and Power BI report

**Objective:** show account spending and tier alignment for the latest
available snapshot date in the selected date range. The result is a
development Direct Lake semantic model and a one-page Power BI report.

The transaction fact has **one row per transaction**; the snapshot fact has
**one row per account per day**. The snapshot's `Standard`, `Gold`, and
`Platinum` tiers use the training thresholds:
Gold at 2,000 and Platinum at 5,000. The Gold model uses `Standard` when no
card tier is available; therefore its account count is not a verified count
of active cardholders. Do not label it as such. Card tier is current-state
only and is applied to all snapshot dates; the MVP does not preserve
historical card-tier assignments.

#### [CORE] Day 6 Step 3.1: Create the model

1. Complete Gold reconciliation first. In the Fabric development workspace,
   open the development Warehouse and choose **New semantic model**. Select
   `g_fct_transaction`, `g_fct_periodic_spend_snapshot`, `ga_dim_account`,
   `ga_dim_customer`, and `g_dim_date`; name the model
   `sm_OysterBank_Analytics`.
2. Verify that the model uses Direct Lake and points to the intended
   development Warehouse. Refresh the model after the Gold build and verify
   that the latest Gold rows are visible. Direct Lake refresh reframes the
   model to the current Delta versions; it does not rerun dbt.
3. In model view, add or verify these active, one-to-many, single-direction
   relationships, from dimension to fact:

   | Dimension key (one) | Fact key (many) |
   |---|---|
   | `ga_dim_account[ga_dim_account_sk]` | `g_fct_periodic_spend_snapshot[s_dim_account_sk]` |
   | `ga_dim_customer[ga_dim_customer_sk]` | `g_fct_periodic_spend_snapshot[s_dim_customer_sk]` |
   | `g_dim_date[g_dim_date_sk]` | `g_fct_periodic_spend_snapshot[s_dim_date_sk]` |
   | `ga_dim_account[ga_dim_account_sk]` | `g_fct_transaction[s_dim_account_sk]` |
   | `ga_dim_customer[ga_dim_customer_sk]` | `g_fct_transaction[s_dim_customer_sk]` |
   | `g_dim_date[g_dim_date_sk]` | `g_fct_transaction[s_dim_date_sk]` |

   Confirm dimension keys are unique and fact keys resolve before accepting
   the relationships. Use `g_dim_date[full_dt]` for the date slicer. The
   snapshot already contains the actual card tier; a separate card
   relationship is not needed for this report. Both facts are filtered by the
   shared dimensions; do not create a relationship between the facts.

#### [CORE] Day 6 Step 3.2: Create measures

In the semantic model, add these measures. Use the date dimension for date
filtering. The latest date is selected across the chosen date range, not
separately for each tier or alignment segment. Each KPI is then evaluated
on that same date; rolling daily snapshots must not be summed across dates.
The transaction fact can instead be summed over the entire selected date
range:

```dax
Transaction Spend =
SUM ( 'g_fct_transaction'[transaction_amt] )
```

This is transaction spend in the selected range, not the snapshot's
30-day rolling amount.

```dax
Latest Snapshot Date =
VAR SelectedDates = VALUES ( 'g_dim_date'[full_dt] )
RETURN
    CALCULATE (
        MAX ( 'g_fct_periodic_spend_snapshot'[snapshot_dt] ),
        REMOVEFILTERS ( 'g_fct_periodic_spend_snapshot' ),
        TREATAS ( SelectedDates, 'g_fct_periodic_spend_snapshot'[snapshot_dt] )
    )
```

```dax
Total Accounts =
VAR AsOfDate = [Latest Snapshot Date]
RETURN
    IF (
        NOT ISBLANK ( AsOfDate ),
        CALCULATE (
            DISTINCTCOUNT ( 'g_fct_periodic_spend_snapshot'[account_id] ),
            REMOVEFILTERS ( 'g_dim_date' ),
            'g_fct_periodic_spend_snapshot'[snapshot_dt] = AsOfDate
        )
    )
```

```dax
Misaligned Accounts =
CALCULATE (
    [Total Accounts],
    KEEPFILTERS ( 'g_fct_periodic_spend_snapshot'[alignment_status_cd] = "Misaligned" )
)
```

```dax
Tier Mismatch Rate =
DIVIDE ( [Misaligned Accounts], [Total Accounts] )
```

```dax
Upgrade Candidates =
CALCULATE (
    [Total Accounts],
    KEEPFILTERS ( 'g_fct_periodic_spend_snapshot'[is_upgrade_candidate_flag] = 1 )
)
```

```dax
Downgrade Candidates =
CALCULATE (
    [Total Accounts],
    KEEPFILTERS ( 'g_fct_periodic_spend_snapshot'[is_downgrade_candidate_flag] = 1 )
)
```

```dax
Rolling 30-Day Spend =
VAR AsOfDate = [Latest Snapshot Date]
RETURN
    IF (
        NOT ISBLANK ( AsOfDate ),
        CALCULATE (
            SUM ( 'g_fct_periodic_spend_snapshot'[rolling_30_day_spend_amt] ),
            REMOVEFILTERS ( 'g_dim_date' ),
            'g_fct_periodic_spend_snapshot'[snapshot_dt] = AsOfDate
        )
    )
```

Format counts as whole numbers, the mismatch rate as a percentage, and spend
as a decimal amount. A blank date or an empty denominator should remain blank.

#### [CORE] Day 6 Step 3.3: Build the report page

1. From the semantic model, create a Power BI report. Add a date-range slicer
   using `g_dim_date[full_dt]` and a card showing `[Latest Snapshot Date]`.
2. Add cards for `[Total Accounts]`, `[Tier Mismatch Rate]`,
   `[Upgrade Candidates]`, `[Downgrade Candidates]`, and
   `[Rolling 30-Day Spend]`.
3. Add a matrix with actual tier as rows, calculated tier as columns, and
   `[Total Accounts]` as values. Use conditional formatting to highlight
   mismatches. Add a stacked bar chart with actual tier on the axis,
   `alignment_status_cd` as legend, and `[Total Accounts]` as values.
4. Add a donut chart with `actual_card_tier_nm` as legend and
   `[Total Accounts]` as values to show the Standard/Gold/Platinum split.
   The project does not define Regular/Premium segments; do not invent them.
5. Select a single date, then a multi-day range. For each, compare the cards,
   matrix, and chart totals with Gold rows on the displayed latest snapshot
   date. Check aligned plus misaligned equals total, and verify both upgrade
   and downgrade candidate counts against their Gold flags, as well as the
   spend totals independently. Confirm a tier with no rows on the latest date
   does not fall back to an earlier date.

#### [CORE] Day 6 Step 3.4: Access and security

Use the approved development workspace and synthetic data for this MVP.
Before sharing beyond the approved audience, define and test appropriate
workspace access and semantic-model security for each role. The current Gold
contract does not supply branch, region, TaxID, or an active-cardholder
status, so the proposed branch-manager and risk-officer restrictions cannot
be implemented or validated from these fields alone. Hiding fields is not a
security control; confirm the Direct Lake security behavior for the chosen
connection before granting access.

### [CORE] Day 6 Step 4: Security lab: Fabric Warehouse and Power BI

This lab reuses existing development Warehouse objects and the existing
semantic model; it does not create business-data tables or records. Use
synthetic data and the test identity `test@pulze.onmicrosoft.com` only in an
approved, isolated development environment.

**Before running anything:**

- An authorized administrator must approve each permission, mask, mapping,
  policy, and role change. These scripts change access for real identities.
  Record existing permissions and policies first; do not overwrite or revoke
  access belonging to another exercise.
- Replace `dbo.YourBusinessTable`, `dbo.YourConfidentialTable`,
  `dbo.YourTable`, and placeholder columns with actual **Warehouse** objects.
  Use the schemas printed by dbt; the example `dbo` schema is not necessarily
  the Gold schema. The scripts do not create the placeholder tables.
- Test each exercise with a separate approved object or a clean test principal.
  A table-wide or inherited `SELECT` grant can invalidate a column-level
  test; elevated roles or `UNMASK` can invalidate a masking test.
- Establish the required item/connection access without granting broader data
  access. Check effective permissions and group membership. The test user
  must not be a workspace Admin, Member, or Contributor for these restricted
  access tests. Run administration statements as an authorized administrator
  and test queries in a separate connection signed in as the test user.
- The checked-in `ga_dim_customer` has no country or email column. The
  country and email exercises below are **templates**, not runnable against
  that table as-is. Stop until an appropriate existing object and compatible
  column are identified. Do not invent a country relationship or assume
  that current addresses represent historical country assignments.
- Coordinate with the dbt owner: a table rebuild may replace objects or
  change security settings. Verify and reapply approved protections after
  deployment or rebuild, before allowing user access.

For SQL clients, `GO` separates batches; it is not T-SQL. Execute each batch
separately in clients or APIs that do not support `GO`.

#### [CORE] Day 6 Step 4.1: Object-level security

An administrator grants access to an approved object and denies access to a
separate confidential object:

```sql
GRANT SELECT ON OBJECT::dbo.YourBusinessTable
TO [test@pulze.onmicrosoft.com];

DENY SELECT ON OBJECT::dbo.YourConfidentialTable
TO [test@pulze.onmicrosoft.com];
```

In the test user's session, the first query should succeed and the second
should fail with a permission error:

```sql
SELECT TOP (10) * FROM dbo.YourBusinessTable;
SELECT TOP (10) * FROM dbo.YourConfidentialTable;
```

#### [CORE] Day 6 Step 4.2: Column-level security

Choose a different table, or first verify that the user has no table-wide
`SELECT` or broader access to this table. An administrator grants only the
approved columns:

```sql
GRANT SELECT ON OBJECT::dbo.YourTable (BusinessKey, Description)
TO [test@pulze.onmicrosoft.com];
```

In the test user's session, the first query should succeed and the second
should fail:

```sql
SELECT BusinessKey, Description FROM dbo.YourTable;
SELECT BusinessKey, SensitiveColumn FROM dbo.YourTable;
```

Confirm both the SQL permissions and the effects of inherited roles and
workspace access. Do not use a previous table-wide grant on the same table
and assume this column grant restricts it.

#### [CORE] Day 6 Step 4.3: Dynamic data masking

On an approved existing table with a compatible email column, an authorized
administrator can add a mask and grant `SELECT`:

```sql
ALTER TABLE dbo.YourTable
ALTER COLUMN CustomerEmail
ADD MASKED WITH (FUNCTION = 'email()');

GRANT SELECT ON OBJECT::dbo.YourTable
TO [test@pulze.onmicrosoft.com];
```

The test user should not have `UNMASK` or `CONTROL`. In the test user's
session, verify that the value is masked:

```sql
SELECT TOP (10) CustomerEmail FROM dbo.YourTable;
```

For an explicitly approved temporary demonstration, an administrator can
grant `UNMASK`, have the test user repeat the query to see the original
values, then revoke this lab's grant and retest masking:

```sql
GRANT UNMASK ON OBJECT::dbo.YourTable
TO [test@pulze.onmicrosoft.com];

-- After the test user verifies the unmasked result:
REVOKE UNMASK ON OBJECT::dbo.YourTable
FROM [test@pulze.onmicrosoft.com];
```

Revoke only a grant introduced for this exercise, not a pre-existing grant.
Masking is not a substitute for access control: users with query access may
infer masked values. Use it with appropriate object, column and row security.

#### [CORE] Day 6 Step 4.4: Warehouse row-level security

This template filters an existing table with a `Country` column according
to a user-to-country mapping. **The current Gold customer table has no such
column.** Replace the target and predicate argument with a reviewed,
compatible existing table and column; do not run the policy against
`ga_dim_customer` unchanged.

Create the schema and mapping table once in an isolated Warehouse. These
are security metadata, not demo business data. Verify names are unused and
restrict who can read or modify the mapping.

```sql
CREATE SCHEMA Security;
GO

CREATE TABLE Security.UserCountry
(
    UserEmail VARCHAR(150),
    Country VARCHAR(100)
);
GO

INSERT INTO Security.UserCountry (UserEmail, Country)
VALUES ('test@pulze.onmicrosoft.com', 'Hungary');
GO
```

Add a row for each approved user/country pair. From the actual test user's
Warehouse session, check the identity returned by the connection:

```sql
SELECT USER_NAME() AS CurrentWarehouseUser;
```

The returned value must match the mapping exactly. If it differs, an
administrator must use the observed identity in the mapping before enabling
the policy. Test for both a permitted country and a user or country without
a mapping.

An authorized administrator can then create the predicate and policy:

```sql
CREATE FUNCTION Security.fn_country_access
(
    @Country VARCHAR(100)
)
RETURNS TABLE
WITH SCHEMABINDING
AS
RETURN
(
    SELECT 1 AS access_result
    FROM Security.UserCountry AS UC
    WHERE UC.UserEmail = USER_NAME()
      AND UC.Country = @Country
);
GO

-- Replace both the placeholder table and Country with the verified target.
CREATE SECURITY POLICY Security.CountryFilter
ADD FILTER PREDICATE Security.fn_country_access(Country)
ON dbo.YourTable
WITH (STATE = ON);
GO
```

In the test user's session, verify the identity and query the protected
table. Only rows for assigned countries should appear:

```sql
SELECT USER_NAME() AS CurrentWarehouseUser;
SELECT TOP (100) * FROM dbo.YourTable;
```

The policy protects **only the table named in it**. A policy on a dimension
does not protect a direct SQL query against a fact table. If direct access to
facts is possible, secure each relevant fact with an appropriate predicate,
including a reviewed key-based mapping if country exists only in a dimension.
Validate each access path separately.

For approved cleanup, an administrator may disable this lab's policy:

```sql
ALTER SECURITY POLICY Security.CountryFilter
WITH (STATE = OFF);
GO

-- Alternatively, permanently remove this lab's policy after approval:
-- DROP SECURITY POLICY Security.CountryFilter;
```

Disabling or dropping a policy removes its filtering protection. Do not do
so on a shared or production object without explicit approval.

#### [CORE] Day 6 Step 4.5: Alternative: semantic-model row-level security

Semantic-model RLS can be used instead of or alongside Warehouse RLS. First
identify a country column in the **existing** model and verify that active
relationships propagate its filters to the relevant facts. The current
`ga_dim_customer` does not contain a country field, so the expressions below
require an approved model change or another existing country dimension.

If supported by the model's mode and authoring experience, add this small
security mapping table with **Modeling** > **New table**. It contains security
metadata, not business records:

```dax
UserCountry =
DATATABLE (
    "UserEmail", STRING,
    "Country", STRING,
    {
        { "test@pulze.onmicrosoft.com", "Hungary" }
    }
)
```

Create a `CountrySecurity` role with **Modeling** > **Manage roles**. Replace
the placeholder with the verified model table and country column:

```dax
VAR CurrentUser = USERPRINCIPALNAME()
RETURN
    'YourCountryDimension'[Country] IN
        CALCULATETABLE (
            VALUES ( UserCountry[Country] ),
            UserCountry[UserEmail] = CurrentUser
        )
```

Publish the changed model, assign the test user to the role in the semantic
model's **Security** settings, and test with the actual account. Check
permitted and unpermitted countries, report visuals, both fact tables, and
all other model access paths. If the model or authoring mode cannot create
the calculated mapping table, use an approved supported mapping source
instead and validate the role before sharing.

Semantic-model RLS does not protect direct Warehouse SQL access and does not
restrict workspace Admins, Members or Contributors. Warehouse RLS applies
to queries through the Warehouse or SQL analytics endpoint; Direct Lake
queries against a Warehouse fall back to DirectQuery when necessary to enforce
Warehouse RLS. Imported data does not automatically inherit Warehouse RLS.
Verify the actual connection mode, identity and effective permissions in the
target environment.

Microsoft references: [SQL granular permissions](https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-granular-permissions),
[column-level security](https://learn.microsoft.com/en-us/fabric/data-warehouse/tutorial-column-level-security),
[dynamic data masking](https://learn.microsoft.com/en-us/fabric/data-warehouse/dynamic-data-masking),
[Warehouse row-level security](https://learn.microsoft.com/en-us/fabric/data-warehouse/row-level-security),
and [Power BI RLS](https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security).

### [EXTENDED PROJECT]

### [CORE] Acceptance criteria

- Gold contains a transaction fact with one row per Silver transaction.
- Gold produces the account/day spending result, including a 30-calendar-day rolling calculation.
- Amounts reconcile independently to Silver transactions.
- Upgrade and downgrade candidate measures match their respective Gold flags on the selected latest snapshot date.
- The Landing steps and success-gated dbt/Warehouse pipeline reach verified Gold output, with a manual SQL metadata refresh and batch-visibility check between them.
- Repeating unchanged inputs does not duplicate business keys or snapshot versions.

## [CORE] Troubleshooting encountered during development

| Symptom | Interpretation/action |
|---|---|
| Wrong target principal | Re-copy and verify the SQL hostname |
| Named Pipes / host not found | Check spelling, including accidental double dots |
| Failed to invoke Azure CLI | Check CLI availability/login in that exact execution environment |
| Private-link/IP restriction | Use the approved network path; valid credentials alone are insufficient |
| Landing table not found | Check Lakehouse attachment, loader run, SQL endpoint visibility, database/schema/case |
| Files under a local driver path | Attach the Lakehouse; local `/lakehouse/default` assumptions are not proof of OneLake persistence |
| Unused `models.dbt_oyster_path.example` | Preserved starter configuration has no matching resource; unrelated to snapshot correctness |
| `dbt compile` needs a connection | Adapter introspection and `is_incremental()` can require live relation lookup; parse success is not a live SQL check |
| Transaction deadlocked, chosen as victim | Concurrent writes on Fabric Warehouse; the profile uses `threads: 1` (Iteration 59) |
| Invalid column on an append-only model | The protected table predates a source-contract change; migrate its schema (Iteration 57) |

## [CORE] Scope and known boundaries

- Use generated synthetic data, not live banking data.
- Retain generated raw batches without modifying or deleting their contents.
- The tutorial's Landing Delta notebook replaces each table from one selected
  complete batch; it does not accumulate previous deliveries.
- The account/day grain and demo tier thresholds are training assumptions,
  not approved banking policy.
- dbt snapshots record observed history, not every intermediate source event.
- Account and card attributes are current-state only; the tutorial does not
  retain their historical versions.
- A successful parse or pipeline activity alone is not proof of correct data;
  verify persisted outputs, reconciliation results, semantic-model binding,
  and report measures at each gate.
- Production readiness requires agreed history and lineage, access and network
  controls, monitoring, scheduled execution, deployment, and recovery; these
  are follow-up work beyond the training MVP.
