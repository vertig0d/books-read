![Book Cover](https://learning.oreilly.com/covers/urn:orm:book:9781098165826/400w/)

## Index
1. [Introducing Data Engineering Design Patterns](#Ch-1-Introducing-Data-Engineering-Design-Patterns)
2. [Data Ingestion Design Patterns](#Ch-2-Data-Ingestion-Design-Patterns)
3. [Error Management Design Patterns](#Ch-3-Error-Management-Design-Patterns)
4. [Idempotency Design Patterns](#Ch-4-Idempotency-Design-Patterns)
5. [Data Value Design Pattern](#Ch-5-Data-Value-Design-Pattern)
6. [Data Flow Design Patterns](#Ch-6-Data-Flow-Design-Patterns)
7. [Data Security Design Patterns](#Ch-7-Data-Security-Design-Patterns)

## Ch 1 Introducing Data Engineering Design Patterns
#### What are Design Patterns
* a recipe is a great representation of what a design pattern should be: a predefined and customizable template for solving a problem.
* The ingredients and the list of preparation steps are the __predefined template__. They give you instructions but remain customizable.
* __contextualization of a design pattern__. Design patterns always respond to a specific problem, which in this example is the problem of how to share a pleasant dessert with friends or how to produce the dessert to generate business revenue.
* __reusability of the pattern__ You can decide to prepare this delicious dessert once or many times.
* __consequences of a pattern__ prepare it every day, you’ll maybe have less time for sports practice, and as a result, you might have some health issues in the long run.
* the recipe __saves you time__ as it has been tested by many other people before.

Example of the above:
* a continuously running job, might be processing a record with a completely invalid format that will throw an exception and stop your job. But you don’t want your whole job to fail because of that simple malformed record. This is our *contextualization*.
* To solve this  issue, you’ll apply a set of best practices to your data processing logic, such as wrapping the risky transformation with a try-catch block to capture bad records and write them to another destination for analysis. That’s the *predefined* template.
* while working on an ELT pipeline and performing the transformations in a data warehouse directly—you can apply the same logic. That’s the *reusability of the pattern*
*  the pattern has some *consequences* you should be aware of. Here, you add extra logic that adds some extra complexity to the codebase.

Note: 
* handling erroneous records without breaking the pipeline has a specific name, __dead-lettering__.
* Besides pure software aspects, you need to think about the data aspects, such as the aforementioned failure management, backfilling, idempotency, and data correctness aspects.

[Top](#Index)

## Ch 2 Data Ingestion Design Patterns
#### Full Load
* pattern refers to the data ingestion scenario that works on a complete dataset each time.
* Scenario where the dataset slowly evolving entity with the total number of rows not exceeding one million. Unfortunately, the data provider doesn’t define any attribute that could help you detect the rows that have changed since the last ingestion.
* simplest implementation relies on two steps, extract and load (EL). ideal for homogeneous data stores because it doesn’t require any data transformation. also known as __passthrough__ jobs because the data is simply passing through the pipeline, from the source to the destination.
* EL jobs are not always possible especially for heterogeneous databases, hence the pipeline becomes ETL. 
* __Challenges__ :
    1. *Data Volume*: example, if the dataset doubles in size from one day to another, the ingestion process will be slower and can even fail due to static hardware limitations.
    2. *Data Consistency*:  data consistency from the consumer’s perspective. What if your data ingestion process runs at the same time as the pipelines reading the dataset? Consumers might process partial data or even not see any data at all if the insert step doesn’t complete. If your data store doesn’t support transactions, you can rely on a *single data exposition abstraction*.
![Single Data Exposition](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781098165826/files/assets/dadp_0201.png)

#### Incremental Load
* can be implemented in 2 ways:
    1. *Delta Column*:  identify rows added since the last run. for event-driven data like immutable visits, this column will be ingestion time. needs to remember the last ingestion time value to incrementally process new rows.
    2. *Time-partitioned datasets*: the ingestion job uses time-based partitions to detect the whole new bunch of records to ingest. 
![Incremental Load Implementation](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781098165826/files/assets/dadp_0202.png)
* *Hard Deletes*: When a data provider deletes a row, the information physically disappears from the input dataset. However, it’s still present in your version of the dataset because the delta column doesn’t exist for a deleted row. To overcome this issue you can rely on soft deletes, where the producer, instead of physically removing the data, simply marks it as removed. Put differently, it uses the UPDATE operation instead of DELETE.
* *Backfilling*:  imagine a pipeline relying on the delta column implementation. After processing two months of data, you were asked to start a backfill. Now, when you launch the ingestion process, you’ll be doing the full load instead of the incremental one. Therefore, the job will need more resources to accommodate the extra rows. Mitigate the problem by limiting the ingestion window 

#### Change Data Capture
* When you need a lower ingestion latency or built-in support for the physical deletes (both not possible in Incremental load).
* A commit log is an append-only structure. It records any operations on the existing rows at the end of the logfile. The CDC consumer streams those changes and sends them to the streaming broker or any other configured output. From that point on, consumers can do whatever they want with the data, such as storing the whole history of changes or keeping the most recent value for each row.

##### Challenges

1. __Complexity__: Requires other teams involvement to implement the commit logs
2. __Data Scope__: you may be able to get the changes made only after starting the client process. If you are interested in the previous changes too, you will need to combine CDC with other data ingestion patterns
3. __Payload__: additional metadata with the records, such as the operation type (update, insert, delete), modification time, or column type.

#### Replication
* main goal of which is to copy data as is from one location to another.
* Replication is about moving data between the same type of storage and ideally preserving all its metadata attributes, such as primary keys in a database or event positions in a streaming broker. Loading is more flexible and doesn’t have this homogeneous environment constraint.

##### Passthrough Replicator
* A data provider which is not idempotent, plus the required consistency across environments, is a great reason to use the Passthrough Replicator pattern.
* Challenges: 
    1. *Security and isolation* During cross environment communication, there is a risk of negatively impacting the target environment, even to the point of making it unstable. You certainly don’t want to take that risk in production, so for that reason, you should implement the replication with the push approach instead of pull. This means that the environment owning the dataset will copy it to the others and thus control the process with its frequency and throughput.
    2. * PII Data*: replicated dataset stores personally identifiable information (PII), or any kind of information that cannot be propagated from the production environment, use the Transformation Replicator pattern, 
    3. *Latency*: infrastructure-based implementation often has some extra latency, and you should always check the service level agreement (SLA) of the cloud provider to see if it’s acceptable as the solution
    
##### Transformation Replicator
* replicated dataset contains PII data that is not accessible outside the production environment. As a result, you can’t use a simple Passthrough Replicator job. In that scenario, you should implement the Transformation Replicator pattern, which, in addition to the classical read and write parts from the Passthrough Replicator pattern, has a transformation layer in between.
* Challenges :
    1. *Transformation risk for text file formats*: example - the datetime format is different from the standard used by your data processing framework. instead of defining the timestamp columns as is, you can simply configure them as strings and not worry about any silent transformations.
    2. *Desynchronization*: Since data is evolving, the privacy fields you have today will still be valid in the future. New ones will appear or attributes that are not currently considered PII will be reclassified as PII. To avoid this one should rely on a data governance tool, such as a data catalog or a data contract in which the sensitive fields are tagged. With such a tool, you can automatize the transformation logic. Or implement the rules on your own. __Two  approaches__. First is a __data reduction approach__ that eliminates unnecessary fields.
    eg. ```SELECT * EXCEPT (ip, latitude, longitude)```
    Second, a __column-based transformation__ to alter the sensitive fields.

#### Data Compaction
Problem:
* after three months, all the batch jobs are suffering from the metadata overhead problem due to too many small files composing the dataset. As a result, they spend 70% of their execution time on listing files to process and only the remaining 30% on processing the data.

Solution
* Data Compaction solves this issue, Delta Lake employs the ```OPTIMIZE``` command. Basically runs a transactional distributed data processing job under the hood to merge smaller files into bigger ones as a part of the new commit



[Top](#Index)

## Ch 3 Error Management Design Patterns

#### Unprocessable Records
* They cause fatal failures that stop the data processing job. However, maintaining this fail-fast approach won’t always be possible, especially for long-running streaming jobs.

##### Dead-Letter
* you can skip the invalid events and thus lose them forever. Or you can save the bad records elsewhere for further investigation.
* The pattern starts by identifying places in the code where your job can fail. Next add some safety controls over the likely fail spots that have been identified
* Good candidates for the dead-letter stores are object stores in the cloud or streaming brokers since they’re highly available, fast, and easy to monitor.
* Dead-Letter pattern is often quoted in the context of stream processing because it allows the pipeline to run despite erroneous records
![Dead letter pattern](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781098165826/files/assets/dadp_0301.png)

Challenges:
* Snowball backfilling effect: consumers will continue processing data that might be partial. Snowball backfilling effect where backfilling Pipeline 1 triggers the same process for all downstream consumers.
![Snowball backfilling effect](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781098165826/files/assets/dadp_0302.png)
* Dead-lettered records identification: distinguish them from the rows added in the normal ingestion pipeline. useful to implement a filtering condition skipping replayed records in the downstream consumers or to simply track the origin of each row. add a boolean column or an attribute called was_dead_lettered to indicate each record produced by the Dead-Letter replay job.
* Error-safe functions: instead of throwing a runtime exception in case of an error, they return a NULL value. Moreover, all this logic is fully managed by your framework or database. However, these error-hiding functions make the Dead-Letter pattern implementation more challenging.

### Duplicate Records
#### Windowed Deduplicator

##### 1. Core Concepts & Scope
* **Goal:** Ensure data logic processes each unique record exactly once.
* **Step 1:** Identify deduplication attributes (unique keys).
* **Step 2:** Define the deduplication scope.
    * **Batch:** Typically limited to the currently processed dataset. Extending to past datasets requires more compute and slows down processing.
    * **Streaming:** Unbounded data is handled by creating **time-based windows**.

##### 2. Implementation Strategies
* **Batch Pipelines:** * Relies on standard SQL operations.
    * Uses `DISTINCT` expressions or `WINDOW` functions paired with `row_number()`.
* **Streaming Pipelines:** * More complex logic due to unbounded data.
    * Requires a **State Store** to remember previously processed records over a specific window duration.

##### 3. State Store Types (Streaming)
| Type | Location | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Local** | Memory-only | Fastest performance. | State is lost upon failure (not for production). |
| **Local + Fault-Tolerant** | Memory + Remote Backup | Fast access with fault tolerance. | Cost to processing time/consistency during persistence. |
| **Remote** | Remote DB/Store | Natively fault-tolerant. | Higher latency and overall pipeline cost. |

##### 4. Trade-offs & Limitations
* **Processing vs. Delivery:** Exactly-once *processing* does not guarantee exactly-once *delivery*. 
* **Space vs. Time Trade-off:** Keeping all data indefinitely is impossible. Systems use time-based windows to look for duplicates only within a specified period to save space.
* **Idempotent Producers:** Deduplication alone doesn't prevent downstream duplicates caused by transient errors or automatic retries.

##### 5. Tooling: Apache Spark & SQL
* **Batch:** Use Spark's `dropDuplicates` function or SQL `WINDOW` functions.
* **Streaming:** Use `dropDuplicates` mapped to a time-based column.
    * **Watermarks:** Crucial for streaming state management.
        * *Function 1:* Sets the late data boundary (ignores data older than the watermark).
        * *Function 2:* Clears old deduplication keys from the state store to free up memory.

---

##### Visual Flow Diagrams

**Batch Deduplication Flow**
```text
[Input Dataset] 
      │
      ▼
[Identify Keys] ──► (Compare against CURRENT dataset)
      │
      ▼
[Apply DISTINCT / WINDOW + row_number()]
      │
      ▼
[Output Unique Records]
```

**Streaming Deduplication Flow**
```text
[Continuous Input Stream] 
      │
      ▼
[Extract Key & Event Time]
      │
      ▼
[Check STATE STORE within Watermark Window]
      │
      ├─────► (If Key Exists) ──► [Drop Record]
      │
      ▼
[Record is New] ──► (Save Key to State Store)
      │
      ▼
[Process & Output]
```

### Late Data Detection

#### 1. Late Data Detection & Watermarks
* **Core Concept:** You must track **Event Time** (when the action happened), not processing time, to detect late data.
* **Tracking Strategies (Event Time):** The tracked time must be *monotonically increasing* (never go backward).
    * *Partition-Level:* Always use `MAX(event time)`. Using `MIN` causes infinite state growth ("stuck in the past") or forces reopening completed states ("open-close-open loop").
    * *Global-Level:* Use `MIN` to follow the slowest dependency (maximizes data, increases buffer size) or `MAX` to follow the fastest (reduces buffer, but risks dropping data in skewed networks).
* **Watermarks:** Defines the boundary for "on-time" data. 
    * *Formula:* `Watermark = MAX(event time) - allowed lateness`.
* **Tooling:** Apache Spark automatically ignores late events but makes capturing them hard. Apache Flink allows easy capture and redirection of late data using the current watermark and a timestamp assigner.

#### 2. Static Late Data Integrator
* **Concept:** Uses a fixed lookback window (e.g., last 14 days) to routinely reprocess past partitions alongside the current run.
* **Limitation:** Any late data arriving outside this fixed window is permanently ignored. Requires time-based partitions.
* **Execution:** Stateful pipelines must run sequentially (late data first). Stateless pipelines can run in parallel or prioritize current data.

#### 3. Dynamic Late Data Integrator
* **Concept:** Integrates *only* the specific partitions that actually received late data, using a state table to compare `Last update time` against `Last processed time`.
* **Metadata Sources:** Tools like BigQuery (`INFORMATION_SCHEMA.PARTITIONS`) or Iceberg natively provide these last-modified timestamps.
* **Concurrency Management (The Race Condition):**
    * *The Problem:* In concurrent systems, multiple pipelines might read the state table simultaneously and process the exact same late data.
    * *The Solution:* Add an `Is_processed` boolean flag to the state table as a lock (Pipeline only processes if `Update Time > Processed Time` AND `Is_processed = False`).

#### 4. Backfilling & The Snowball Effect
* **The Snowball Effect:** Reprocessing late data forces downstream consumers to also backfill, causing massive compute spikes. Best practice is to notify consumers and let them handle their own pipelines.
* **Backfill Rule:** Never replay all historical runs individually. Simply run the most recent execution that covers the lookback window to avoid overlapped, duplicated processing.
* **Pipeline Design:** Backfilling jobs must remain inside the main pipeline to prevent overlapping execution issues.

#### 5. Static vs. Dynamic Integration
| Feature | Static Integrator | Dynamic Integrator |
| :--- | :--- | :--- |
| **Trigger Mechanism** | Fixed lookback window (e.g., 14 days) | State table changes (Update Time > Processed Time) |
| **Efficiency** | Lower (reprocesses windowed partitions blindly) | Higher (targets only changed partitions/entities) |
| **Implementation** | Simple | Complex (requires state tables, metadata, and locks) |

---

#### Visual Flow Diagrams

**Late Data Detection & Watermark Flow**
```text
[Incoming Record] ──► Extract [Event Time]
      │
      ▼
[System Tracks Time] ──► Watermark = MAX(Event Time) - Allowed Lateness
      │
      ▼
[Compare] Is Record Event Time < Watermark?
      │
      ├─────► [YES: Late] ──► (Spark: Ignore / Flink: Capture)
      │
      ▼
[NO: On Time] ──► [Process Record & Update State]
```

**Dynamic Late Data Flow with Concurrency Lock**
```text
[Pipeline Wakes Up]
      │
      ▼
[Check State Table] ──► Update Time > Processed Time AND Is_processed = False?
      │
      ├─────► (NO / Locked) ──► [Skip Partition]
      │
      ▼
[YES: Target Identified]
      │
      ▼
[Lock Partition] ──► Update State Table: Set Is_processed = True
      │
      ▼
[Process Late Data] ──► Backfill or Overwrite impacted entities
      │
      ▼
[Unlock & Update] ──► Set Processed Time = NOW, Set Is_processed = False
```

### Fault Tolerance & Checkpointing Study Notes

#### 1. Core Concepts
* **Fault Tolerance:** Protection that ensures continuous data processing workflows (streaming) can recover from failures without data loss or duplication.
* **The Challenge:** Streaming data often arrives in an append-only log without the organizational structure of batch data. If a job stops, the system must know exactly where to resume to avoid reprocessing old data or missing new data.
* **The Checkpointer Pattern:** Solves this by persistently recording the job's progress (both the position in the data source and the computed state) outside of the job's transient environment.

#### 2. Where Checkpoints are Stored
Checkpoint data can be managed at two different levels, depending on your architecture:
| Storage Type | Description | Examples |
| :--- | :--- | :--- |
| **Framework-based** | Progress metadata is managed by the data processing framework and stored in a resilient object store. | Apache Spark Structured Streaming, Apache Flink |
| **Data store-based** | Progress is tracked by interacting directly with the data store's SDK and saved within the data store's ecosystem. | Apache Kafka (saves to `__consumer_offsets` topic), Amazon Kinesis (uses KCL to save to DynamoDB) |

#### 3. How Checkpoints are Executed
| Execution Type | Description |
| :--- | :--- |
| **Configuration-Driven** | You define the frequency, and the framework automatically handles the rest. (e.g., Spark, Flink). |
| **Intentional (Manual)** | Your code explicitly confirms/commits the checkpoint after successfully reading and processing records. |

#### 4. Trade-offs: Latency vs. Delivery Guarantee
The biggest drawback of checkpointing is the latency it introduces.
* **Position vs. State Tracking:** Tracking the *position* (a few numbers/offsets) is lightweight and fast. Tracking the *state* (e.g., complex user session data) is heavy and significantly impacts latency.
* **Frequency Trade-off:** You must balance your latency requirements against your recovery needs.

| Checkpoint Frequency | Pros | Cons |
| :--- | :--- | :--- |
| **High Frequency (More often)** | Less data to reprocess in the event of a failure. | Slower job performance due to constant metadata saving overhead. |
| **Low Frequency (Less often)** | Faster job performance (less overhead). | More data to reprocess if a failure occurs. |


[Top](#Index)

# Ch 4 Idempotency Design Patterns

* **Idempotency:** A guarantee that no matter how many times a data processing job is executed, the final output remains consistent (yielding zero duplicates, or at least clearly identifiable ones).

## OverWriting

### Fast Metadata Cleaner

* **Metadata Operations:** Operations that happen on the *logical* level rather than the *physical* level. Because they only modify the tiny layer describing the data files (rather than scanning the massive data files themselves), they are exceptionally fast.

#### 1. Data Removal Operations
When trying to achieve idempotency, the way you clear out old or failed data matters immensely for performance.

| Operation | Level | Description & Performance |
| :--- | :--- | :--- |
| **DELETE** | Physical | Slow on large volumes. It is a two-step action: it must scan to identify specific rows, then overwrite the actual data files. |
| **TRUNCATE TABLE** | Logical (Metadata) | Extremely fast. Removes all records exactly like a `DELETE` without conditions, but completely skips the expensive table scan. |
| **DROP TABLE** | Logical (Metadata) | Extremely fast. Completely removes the table definition and its data. |

#### 2. The Fast Metadata Cleaner Pattern
* **Concept:** Uses `DROP TABLE` or `TRUNCATE TABLE` as the foundational building blocks to rapidly clear out data before re-running a job, ensuring a clean, idempotent slate.
* **Mechanism:** Relies heavily on exact dataset partitioning and data orchestration to work correctly.

#### 3. Limitations & Challenges
* **Granularity Restraints:** The partitioning strategy directly locks in your idempotency and backfilling granularity. 
* **The "All-or-Nothing" Partition Rule:** If your data is partitioned weekly, but you only need to fix one broken day, you are forced to `TRUNCATE`/`DROP` and rerun the entire week. (Though you can optimize this by only re-running the heavy logic for the broken day, and just doing a lightweight data load for the remaining valid days).
* **No Fine-Grained Cleanups:** Because `TRUNCATE` and `DROP` operate on whole tables/partitions, you cannot use this pattern to backfill a single user or a specific data provider.
* **Schema Evolution:** If a new optional field is added to a table, using this pattern would force a full, resource-heavy data reprocessing just to update the schema. Schema updates are better handled by isolated, dedicated pipelines.


### Data Overwrite Pattern 

#### 1. Core Concept
* **When to use:** Use this pattern when metadata operations (like `TRUNCATE` or `DROP`) are unavailable—such as in certain object stores—or when using the metadata layer requires too much effort. 
* **Mechanism:** Instead of logical metadata manipulation, this pattern interacts directly with the physical data layer to clean out existing files before writing new ones.

#### 2. Implementation Strategies

**Framework-Based (Configuration-Driven)**
Data processing frameworks often handle the heavy lifting of cleaning before writing through simple configurations.
* **Apache Spark:** Controlled via `save mode` configurations.
* **Apache Flink:** Controlled via `write mode` properties.
* **Delta Lake:** Offers advanced *selective* overwriting. You can target specific parts of a dataset using the `replaceWhere` option.

**Direct SQL Approaches**
If you are interacting directly via SQL, you generally choose between two methods:
| Approach | Description | Flexibility |
| :--- | :--- | :--- |
| **`DELETE FROM` + `INSERT INTO`** | A classic two-step database operation. | **High:** Supports conditional filtering so you can select exact rows to overwrite. |
| **`INSERT OVERWRITE`** | A concise, single-command alternative to the above. | **Low:** Replaces the *entire* table blindly; lacks row-level selection support. |

#### 3. Drawbacks & Mitigations
* **Performance Degradation (The Scaling Problem):** Because this is a physical data operation, overwriting large, unpartitioned datasets becomes progressively slower over time as the data volume naturally grows.
    * *Mitigation:* Apply **partitioning** to your datasets. This isolates the replacement action to smaller, specific chunks of data rather than the entire historical volume.
* **"Dead Rows" & Storage Bloat:** In relational databases and modern table file formats, a `DELETE` operation doesn't usually wipe the data from the disk immediately. Instead, it marks the data blocks as inaccessible to `SELECT` queries, leaving "dead rows" behind.
    * *Mitigation:* You must schedule and run a **vacuum process** periodically to permanently delete these dead rows and actually reclaim the underlying disk space.

## Updates

### The Challenge with Updated Incremental Datasets

#### Why Full Replacement Doesn't Always Work

For some datasets, achieving idempotency by deleting and reloading the entire dataset is straightforward.

However, **updated incremental datasets** behave differently:

- Each delivery contains only the records that changed.
- The complete dataset is not available in every run.
- Rewriting the entire dataset requires reconstructing the latest version of every entity first.
- Backfills and reprocessing become more complex.

#### Example

| Run | Records Received |
|------|------|
| Day 1 | User 1, User 2, User 3 |
| Day 2 | User 2 updated |
| Day 3 | User 1 updated |

The source only sends changes, not the full dataset.

---

### Pattern: Merger

#### Purpose

The **Merger Pattern** is used when only incremental changes are available and must be combined with an existing dataset.

Instead of replacing the entire dataset:

1. Read incoming changes.
2. Match them against existing records.
3. Update existing rows.
4. Insert new rows.

This is commonly implemented using:

- **MERGE**
- **UPSERT**

operations.

---

#### How It Works

#### Step 1: Define Merge Keys

Identify attributes that uniquely identify a record.

Examples:

| Merge Key Type | Example |
|------|------|
| Single Column | User ID |
| Composite Key | Customer ID + Order ID |

The selected attributes must uniquely identify a row.

---

#### Step 2: Perform Merge

Incoming data is merged into the target dataset.

Pseudo Logic:

```sql
MERGE INTO target_table
USING source_table
ON target_table.user_id = source_table.user_id

WHEN MATCHED THEN
    UPDATE ...

WHEN NOT MATCHED THEN
    INSERT ...
```

---

#### Critical Requirement: Uniqueness

##### Why It Matters

The merge process depends entirely on stable and immutable identifiers.

Without uniqueness:

- Updates may become inserts.
- Duplicate records may appear.
- Backfills may create inconsistent data.

##### Good Candidate Keys

- User ID
- Customer ID
- Order ID
- Business-generated immutable identifiers

##### Bad Candidate Keys

- Name
- Email (can change)
- Address
- Mutable business attributes

---

#### Performance Characteristics

##### I/O Behavior

The Merger Pattern is:

- Data-driven
- Compute-intensive
- More expensive than metadata-only approaches

Since data must be inspected and updated, storage reads and writes increase.

##### Modern Optimizations

Modern systems reduce unnecessary reads by using metadata.

Examples:

- Delta Lake
- Apache Iceberg
- Apache Hudi
- Modern data warehouses

Optimization process:

1. Identify impacted records using metadata.
2. Read only relevant files.
3. Skip unaffected data blocks.

This significantly reduces I/O.

---

#### Merger Pattern Trade-Offs

| Advantage | Disadvantage |
|------------|------------|
| Supports incremental updates | Requires unique keys |
| Avoids full reloads | Higher I/O cost |
| Efficient for small changes | Backfills can become inconsistent |
| Widely supported | More complex than truncate-and-load |

---

### Pattern: Stateful Merger

#### Why Stateful Merger Exists

The standard Merger Pattern focuses only on applying updates.

Problem:

- Backfills may overwrite data incorrectly.
- Dataset consistency can be compromised.
- Previous states are not easily restored.

The **Stateful Merger Pattern** addresses this by maintaining additional state information.

---

#### Core Idea

A separate **state table** tracks dataset versions.

This allows:

- Detection of backfills
- Restoration of previous dataset versions
- Consistent reprocessing

---

#### High-Level Workflow

```text
Pipeline Start
      |
      v
Check State Table
      |
      v
Backfill?
  /      \
Yes       No
 |          |
Restore    Continue
Dataset    Normally
 |          |
 v          v
MERGE New Data
      |
      v
Update State Table
      |
      v
Pipeline End
```

[Image of Stateful Merger Workflow]

---

#### Additional Components

##### State Table

Stores metadata such as:

| Field | Purpose |
|---------|---------|
| Dataset Version | Current table version |
| Execution Time | Pipeline run timestamp |
| Previous Version | Version to restore if needed |

---

#### Backfill Detection Logic

##### Option 1: Orchestrator-Based Detection

If the orchestration platform exposes execution context:

- Read pipeline metadata.
- Determine whether execution is:
  - Normal run
  - Backfill run

Examples:

- Airflow
- Databricks Workflows
- Azure Data Factory
- Dagster

---

##### Option 2: State Table-Based Detection

If no execution context exists:

Use dataset versions stored in the state table.

---

#### Detection Scenario 1: First Execution

If no previous version exists:

```sql
TRUNCATE TABLE target_table;
```

Then:

- Load data normally.
- Update state table.

This occurs when:

- Pipeline runs for the first time.
- First execution is being backfilled.

---

#### Detection Scenario 2: Normal Run

Compare:

- Current version
- Previous execution version

Example:

| Execution | Version |
|------------|------------|
| Previous Run | 6 |
| Current Run | 6 |

Result:

- Versions match.
- No restoration required.
- Proceed directly to merge.

---

#### Detection Scenario 3: Backfill Run

Compare:

| Execution | Version |
|------------|------------|
| Previous Version | 4 |
| Latest Version | 6 |

Result:

- Versions differ.
- Indicates backfill execution.
- Dataset must be restored before merge.

---

#### Restore + Merge Process

```text
Detect Backfill
      |
      v
Restore Dataset
to Previous Version
      |
      v
Apply MERGE
      |
      v
Update State Table
```

This guarantees consistency during historical reprocessing.

---

#### Systems Without Table Versioning

Some storage systems do not support native table versioning.

Examples:

- Traditional databases
- Custom storage layers

##### Alternative Approach

Maintain a raw data table containing:

| Column | Purpose |
|----------|----------|
| Execution Time | Pipeline execution timestamp |
| Raw Data | Original records |

---

#### Alternative Backfill Detection

Instead of checking table versions:

Check whether future execution records already exist.

Example:

```text
Current execution = 09:00

Raw table contains:
10:00 data
11:00 data
12:00 data
```

This indicates:

- Data for future executions already exists.
- Current run is likely a backfill.

---

#### Stateful Merger Trade-Offs

| Advantage | Disadvantage |
|------------|------------|
| Handles backfills safely | Additional state table required |
| Supports restoration | More pipeline complexity |
| Maintains consistency | Extra storage overhead |
| Better historical correctness | Additional version management |

---

#### Interview Notes

##### When to Use Merger

Use when:

- Source provides incremental updates.
- Unique keys exist.
- Occasional inconsistency during backfills is acceptable.

##### When to Use Stateful Merger

Use when:

- Historical correctness is critical.
- Backfills are frequent.
- Dataset restoration is required.
- Regulatory or audit requirements exist.

##### Key Interview Question

**Why isn't MERGE alone sufficient for backfills?**

Answer:

A MERGE operation only applies incoming changes. It does not restore the dataset to the correct historical state before applying those changes. During backfills, this can lead to inconsistent results. A Stateful Merger solves this by restoring the appropriate dataset version before performing the merge.

## Keyed Idempotency

### Problem

A pipeline may retry due to:

- Failures
- Restarts
- Backfills
- Executor crashes

Without protection, the same logical record may be written multiple times, creating duplicates.

**Goal:**

> Multiple executions should produce the same final result.

---

### Core Idea

Use a database that supports keys and generate a **deterministic key** for every record.

If the same record is processed again:

- Same key is generated
- Same row is targeted
- Existing value is overwritten/replaced

```text
Same Input
    ↓
Same Key
    ↓
Same Row
```

---

### Mental Model

Instead of making the write operation idempotent:

Make the **key generation** idempotent.

```text
Idempotency = Deterministic Key Generation
```

---

### Example

User session generation:

```text
User A visits site
↓
Session created
↓
Write session to database
```

If the job retries:

```text
Generate same session key
↓
Write again
↓
Existing row replaced
```

Result:

```text
1 session
NOT 2 sessions
```

---

### Golden Rule

Use **immutable attributes** for key generation.

#### Good Candidates

- User ID
- Order ID
- Transaction ID
- Append Time / Ingestion Time

#### Bad Candidates

- Event Time
- Last Updated Time
- Any field affected by late-arriving data

---

### Why Event Time Is Dangerous

Suppose a session key is generated using:

```text
User ID + First Event Time
```

Original run:

```text
10:00
10:05
```

After restart, a late event arrives:

```text
09:55
10:00
10:05
```

Now the first event changes from:

```text
10:00
```

to:

```text
09:55
```

Result:

- New session key generated
- Existing record not found
- Duplicate session created
- Idempotency broken

---

### Interview Soundbite

> Event time is mutable from the pipeline's perspective because late-arriving data can change it. Prefer append time or ingestion time when generating idempotent keys.

---

### Where It Works Best

#### Key-Value Databases

Examples:

- Cassandra
- ScyllaDB
- HBase

Behavior:

```text
Write same key twice
↓
Latest value replaces old value
```

Perfect fit for Keyed Idempotency.

---

### Limitations / Gotchas

#### 1. Database Dependent

Relational databases do not automatically overwrite records with the same key.

This fails:

```sql
INSERT INTO table (...)
VALUES (...);
```

because it causes:

```text
Primary Key Violation
```

Instead use:

```sql
MERGE
UPSERT
ON CONFLICT
```

---

#### 2. Kafka Is Different

Kafka supports keys but is an append-only log.

```text
Kafka Key = Identifier
NOT Immediate Deduplication
```

Example:

```text
Key=A Value=1
Key=A Value=1
```

Both records may exist temporarily.

Log compaction later removes older versions.

Therefore:

```text
Kafka keys help identify duplicates
but do not prevent them immediately.
```

---

#### 3. Mutable Sources Can Break Idempotency

If key generation depends on values that can change:

- Late data
- Retention cleanup
- Compaction effects
- Reordered inputs

then the generated key may differ between runs.

Result:

```text
Different Key
↓
Different Row
↓
Duplicate Business Record
```

---

### When To Use

Use Keyed Idempotency when:

✅ Output store supports unique keys

✅ Stable deterministic keys can be generated

✅ Retries are common

✅ Backfills are common

✅ Latest-value semantics are acceptable

Typical use cases:

- User profiles
- Session tables
- Device status tables
- Customer state tables
- CDC state stores

---

### One-Line Summary

> Keyed Idempotency guarantees repeatable writes by generating the same deterministic key from immutable attributes, allowing key-based databases to overwrite the same logical record instead of creating duplicates.

---

### Interview Memory Hook

```text
Retry Safe =
Stable Key
+
Immutable Attributes
+
Key-Based Storage
```

## Transactional Writer

### Problem

A job may fail after writing only part of its output.

Example:

```text
Task writes 1,000 records
↓
Infrastructure failure
↓
Task retries
↓
Writes same 1,000 records again
```

Result:

- Duplicate records
- Partial datasets visible to consumers
- Inconsistent outputs

The challenge is not just duplicates.

The bigger problem is:

> Consumers can see incomplete data while the job is still running.

---

### Core Idea

Use database transactions so that data becomes visible only after the entire write succeeds.

```text
Begin Transaction
        ↓
Write Data
        ↓
Commit
        ↓
Consumers Can See Data
```

If anything fails:

```text
Begin Transaction
        ↓
Write Data
        ↓
Failure
        ↓
Rollback
        ↓
No Data Visible
```

---

### Mental Model

Think of a transaction as a **private workspace**.

```text
Without Transaction

Write Row 1 → Visible
Write Row 2 → Visible
Write Row 3 → Failure

Consumer sees:
Row 1
Row 2
```

```text
With Transaction

Write Row 1 → Hidden
Write Row 2 → Hidden
Write Row 3 → Hidden
Commit

Consumer sees:
Row 1
Row 2
Row 3
```

Everything appears together.

Or nothing appears at all.

---

### Why It Helps Idempotency

Retries become safer.

Without transactions:

```text
Attempt 1
---------
Write A
Write B
Failure

Attempt 2
---------
Write A
Write B
Write C
```

Final output:

```text
A
B
A
B
C
```

Possible duplicates.

With transactions:

```text
Attempt 1
---------
Write A
Write B
Failure
Rollback

Attempt 2
---------
Write A
Write B
Write C
Commit
```

Final output:

```text
A
B
C
```

Only the successful transaction becomes visible.

---

### High-Level Workflow

```text
START TRANSACTION
        ↓
Write Data
        ↓
Success?
   /        \
 Yes         No
  ↓           ↓
COMMIT    ROLLBACK
```

---

### Key Principle

Transactions provide:

**All-or-Nothing Semantics**

```text
100% Success → Publish Everything

Anything Fails → Publish Nothing
```

---

### Interview Soundbite

> Transactional Writer achieves idempotency by ensuring partial writes are never exposed. Consumers see either the entire successful output or no output at all.

---

### Where It Works Best

Databases with transaction support:

- PostgreSQL
- MySQL
- SQL Server
- Oracle
- Snowflake
- BigQuery
- Redshift
- Delta Lake
- Apache Iceberg

---

### Typical Use Cases

#### Batch Loads

```text
Load 100 million records
↓
Expose only when complete
```

---

#### ELT Pipelines

```text
Transform data in warehouse
↓
Commit results atomically
```

---

#### Incremental Loads

```text
Apply updates
Apply inserts
Apply deletes
↓
Commit together
```

---

### Limitations / Gotchas

#### 1. Database Support Required

Not every storage system supports transactions.

Works well:

- Delta Lake
- PostgreSQL
- Snowflake

Less suitable:

- Raw CSV files
- Plain object storage
- Traditional append-only logs

---

#### 2. Transactions Do Not Eliminate Duplicate Logic

Transaction:

```text
Protects Visibility
```

Not:

```text
Business Deduplication
```

If the same business record is written twice in two separate successful transactions:

```text
Transaction #1 → Commit
Transaction #2 → Commit
```

Duplicates can still exist.

You often combine:

- Transactional Writer
- MERGE / UPSERT
- Keyed Idempotency

---

#### 3. Long Transactions Can Be Expensive

Large transactions may:

- Hold locks
- Consume memory
- Increase contention
- Reduce concurrency

Example:

```text
1 minute transaction → Fine

3 hour transaction → Risky
```

---

### Comparison With Keyed Idempotency

| Aspect | Keyed Idempotency | Transactional Writer |
|----------|----------|----------|
| Main Goal | Prevent duplicate business records | Prevent partial writes |
| Relies On | Deterministic keys | Database transactions |
| Protects Against | Retries creating duplicates | Failures during writes |
| Typical Storage | Cassandra, HBase, ScyllaDB | PostgreSQL, Delta Lake, Snowflake |
| Guarantees | Same record targets same key | All-or-nothing visibility |

---

### Real-World Analogy

Online Banking Transfer:

```text
Debit Account A
Credit Account B
```

Without transaction:

```text
Debit succeeds
Credit fails
```

Money disappears.

With transaction:

```text
Debit succeeds
Credit succeeds
COMMIT
```

or

```text
Debit succeeds
Credit fails
ROLLBACK
```

No inconsistent state.

A Transactional Writer applies the same idea to data pipelines.

---

### One-Line Summary

> Transactional Writer uses database transactions to guarantee that consumers never see partial results, exposing data only after a successful commit.

---

### Interview Memory Hook

```text
Transactional Writer =
BEGIN
+
WRITE
+
COMMIT

Failure
↓
ROLLBACK
```

Remember:

```text
Keyed Idempotency → Same Record

Transactional Writer → Same Transaction
```

[Top](#Index)

# Ch 5 Data Value Design Pattern

## Data Enrichment

Often, raw data will be poor because of technical constraints. they’ll rarely be capable of providing extra information, such as the last connection date or a user profile score in the context of our visits example. Data enrichment patterns overcome this limitation and make data more useful for different stakeholders.

### Static Joiner

#### Problem

Raw data often lacks sufficient business context.

Example:

| user_id | page |
|----------|----------|
| 101 | /products |
| 102 | /cart |

This data alone can answer only limited questions.

To generate meaningful insights, we often need additional context:

| user_id | country |
|----------|----------|
| 101 | India |
| 102 | Germany |

After enrichment:

| user_id | page | country |
|----------|----------|----------|
| 101 | /products | India |
| 102 | /cart | Germany |

Now we can answer:

- Which countries visit product pages most?
- Which customer segments generate the most revenue?
- Which device types produce the highest engagement?

---

#### Core Idea

A Static Joiner enriches data using a **preloaded reference dataset**.

```text
Raw Data
    +
Reference Dataset
    ↓
Enriched Dataset
```

The reference dataset is loaded before processing begins and is treated as a stable snapshot during the execution.

---

#### Mental Model

Think:

```text
Fact Data
+
Reference Data
=
Enriched Data
```

Examples:

| Fact Data | Reference Data |
|------------|------------|
| Website visits | Country lookup |
| Orders | Product catalog |
| Transactions | Customer master |
| Device events | Device metadata |

The join itself is not the goal.

The goal is:

```text
Data Enrichment
```

---

#### Why Not Use APIs?

Instead of:

```text
Event
↓
API Call
↓
Get Metadata
```

for every record,

we load the enrichment dataset once and perform a local join.

Bad:

```text
100M Events
↓
100M API Calls
```

Good:

```text
Load Lookup Table Once
↓
Local Join
↓
Process 100M Events
```

Benefits:

- Lower latency
- Lower operational cost
- Reduced dependency on external services
- Better scalability

---

#### What Makes It "Static"?

Static does **not** mean:

❌ Data never changes

❌ Timestamps are immutable

❌ Table is read-only

Static means:

> The enrichment dataset is relatively stable and available before processing begins.

Example:

```text
Customer Table Snapshot

101 → Gold
102 → Silver
```

Job starts at:

```text
10:00 AM
```

The job uses that version throughout processing, even if the customer status changes later.

The reference dataset is treated as a snapshot for that execution.

---

#### Historical Consistency Problem

Reference data often changes over time.

Example:

```text
January  → Silver
February → Gold
March    → Platinum
```

A late-arriving January event appears in March.

Question:

```text
Which customer status should be attached?
```

Wrong:

```text
Current Status = Platinum
```

Correct:

```text
Historical Status = Silver
```

This is where Slowly Changing Dimensions (SCD) become important.

---

#### SCD Type 2 Solution

Store the history of changes.

Instead of:

| customer_id | status |
|-------------|---------|
| 101 | Platinum |

Store:

| customer_id | status | valid_from | valid_to |
|-------------|---------|------------|-----------|
| 101 | Silver | Jan | Feb |
| 101 | Gold | Feb | Mar |
| 101 | Platinum | Mar | NULL |

Now enrichment can use:

```sql
event_time BETWEEN valid_from AND valid_to
```

to retrieve the historically correct version.

---

#### Why Idempotency Matters

Suppose:

Run #1:

```text
Customer 101 = Gold
```

Output generated.

Months later:

```text
Customer 101 = Platinum
```

You backfill old events.

Without historical tracking:

```text
Old Events
↓
Join Current Data
↓
Different Results
```

Output changes.

Idempotency is broken.

With SCD Type 2:

```text
Old Events
↓
Join Historical Version
↓
Same Results
```

Backfills remain consistent.

---

#### Benefits

✅ Fast enrichment

✅ Eliminates excessive API calls

✅ Scales well for large datasets

✅ Enables historical analysis

✅ Supports reproducible backfills

---

#### Limitations / Gotchas

##### 1. Late Arriving Data

Late events may require historical versions of lookup data.

Without versioning, enrichment can be incorrect.

---

##### 2. Changing Reference Data

Customer attributes, product catalogs, device metadata, etc. evolve over time.

Historical tracking may be required.

---

##### 3. Idempotency Concerns

Reprocessing old events using current lookup values can produce different results.

SCD Type 2 helps preserve consistency.

---

#### Static Joiner vs Dynamic Joiner

| Static Joiner | Dynamic Joiner |
|---------------|---------------|
| Reference data loaded beforehand | Reference data fetched during processing |
| Low latency | Higher latency |
| Suitable for relatively stable datasets | Suitable for frequently changing datasets |
| Local joins | External lookups or continuously refreshed joins |
| Easier to scale | More operational complexity |

---

#### One-Line Summary

> A Static Joiner enriches data by joining it with a preloaded, relatively stable reference dataset, often using SCD Type 2 history tracking to ensure correctness for late-arriving data and backfills.

---

#### Interview Memory Hook

```text
Static Joiner =
Preloaded Lookup
+
Local Join
+
(Optional) SCD Type 2
=
Fast & Historically Correct Enrichment
```

### Dynamic Joiner

#### Problem

A Static Joiner works well when the enrichment dataset changes slowly and can be treated as a snapshot.

Example:

```text
Orders Stream
+
Country Lookup Table
```

However, some enrichment datasets change continuously.

Examples:

```text
Orders Stream
+
Customer Status Stream
```

```text
Transactions Stream
+
Account Updates Stream
```

```text
Device Events Stream
+
Device Configuration Updates Stream
```

In these scenarios, a snapshot quickly becomes stale and may produce incorrect enrichment results.

---

#### Core Idea

A Dynamic Joiner enriches data using a continuously changing enrichment source.

```text
Main Stream
+
Live Enrichment Stream
↓
Enriched Output
```

Unlike a Static Joiner, the enrichment side is continuously updated during processing.

---

#### Mental Model

Think:

```text
Static Joiner
=
Snapshot Lookup
```

```text
Dynamic Joiner
=
Live Lookup
```

The goal is to always enrich records using the most recent available information.

---

#### Why Static Joiner Becomes Insufficient

Suppose customer status changes frequently:

```text
Customer 101

10:00 → Silver
10:05 → Gold
10:10 → Platinum
```

If the lookup table was loaded at:

```text
10:00
```

all events processed afterward may still be enriched with:

```text
Silver
```

which is no longer accurate.

Dynamic Joiner solves this by continuously incorporating updates from the enrichment source.

---

#### Typical Architecture

```text
Orders Stream
        +
Customer Updates Stream
        ↓
Dynamic Join
        ↓
Enriched Orders
```

Both sides may be:

- Streaming datasets
- Near real-time feeds
- Frequently changing tables

---

#### The State Problem

To perform a dynamic join, the framework must temporarily remember records from both streams.

```text
Orders State
+
Customer State
```

This state is required because matching records may not arrive at the same time.

Example:

```text
Order Event
10:00:05
```

```text
Customer Update
10:00:30
```

The framework must retain the first record while waiting for the second.

---

#### Why Watermarks Are Needed

Without cleanup:

```text
State Store
↓
Keeps Growing Forever
```

Result:

- Excessive memory usage
- Larger checkpoints
- Slower processing
- Potential OOM failures

To prevent this, frameworks use watermarks.

---

#### Garbage Collection Watermark

A garbage collection watermark determines how long the framework should retain state while waiting for matching records.

Example:

```text
Allowed Lateness = 10 Minutes
```

Current Event Time:

```text
12:30
```

Watermark:

```text
12:20
```

State older than:

```text
12:20
```

can be safely removed.

---

#### Mental Model for Watermarks

Watermark is NOT:

```text
A Join Mechanism
```

Watermark IS:

```text
Late Data Tolerance
+
State Cleanup Trigger
```

or simply:

```text
How Long Should I Keep Waiting?
```

---

#### Watermark Trade-Off

##### Small Watermark

```text
1 Minute
```

Pros:

- Lower memory usage
- Smaller state store
- Faster checkpoints

Cons:

- More late records discarded
- More missed joins

---

##### Large Watermark

```text
1 Hour
```

Pros:

- Better join completeness
- Handles more late data

Cons:

- Larger state store
- Higher memory usage
- Slower checkpoints

---

#### Benefits

✅ Real-time enrichment

✅ Uses latest available reference data

✅ Suitable for continuously changing datasets

✅ Better freshness than Static Joiner

---

#### Limitations / Gotchas

##### 1. Stateful Operation

The framework must maintain state for both sides of the join.

This increases:

- Memory usage
- Checkpoint size
- Operational complexity

---

##### 2. Watermark Tuning

Choosing the wrong watermark can result in:

- Missed joins
- Excessive memory usage

---

##### 3. Late Arriving Data

Very late records may arrive after state has already been removed.

Result:

```text
Record Arrives
↓
Matching State Gone
↓
Join Missed
```

---

##### 4. Scalability Cost

Dynamic joins are typically more expensive than static joins because both sides continuously change.

---

#### Static Joiner vs Dynamic Joiner

| Static Joiner | Dynamic Joiner |
|---------------|---------------|
| Uses snapshot lookup data | Uses continuously changing lookup data |
| Simple implementation | Stateful implementation |
| Lower memory usage | Higher memory usage |
| No state retention required | State retention required |
| Best for slowly changing datasets | Best for frequently changing datasets |
| Usually stream-table join | Often stream-stream join |

---

#### One-Line Summary

> A Dynamic Joiner enriches data using a continuously changing enrichment source, typically requiring state management and watermarks to handle out-of-order and late-arriving records.

---

#### Interview Memory Hook

```text
Dynamic Joiner =
Live Enrichment
+
State Management
+
Watermarks
=
Real-Time Context
```

Remember:

```text
Static Joiner
=
Snapshot Lookup

Dynamic Joiner
=
Live Lookup
```

## Data Decoration

### Wrapper Pattern

#### Problem

As data moves through multiple stages of a pipeline, additional attributes are often added through:

- Enrichment
- Transformations
- Aggregations
- Business logic

Over time, the dataset becomes difficult to understand:

```text
Raw Data
↓
Enrichment
↓
Transformation
↓
More Enrichment
↓
Final Dataset
```

Questions become harder to answer:

- Which fields came from the source?
- Which fields were derived?
- Which fields were added later?
- Can the original payload be reconstructed?

---

#### Core Idea

The Wrapper pattern preserves a clear separation between:

```text
Original Data
+
Decorated / Derived Data
```

Instead of mixing everything together, the original payload is kept intact and wrapped with additional information.

---

#### Mental Model

Think of an Amazon package:

```text
Original Product
+
Shipping Label
+
Tracking Information
+
Barcode
```

The product itself is unchanged.

It is simply wrapped with additional information.

Similarly:

```text
Original Event
↓
Wrap
↓
Original Event
+
Additional Context
```

---

#### Example

Without Wrapper:

```json
{
  "user_id": 101,
  "page": "/home",
  "country": "India",
  "session_id": "S123"
}
```

Problem:

```text
Which fields were original?
Which fields were derived?
```

Not obvious.

---

With Wrapper:

```json
{
  "original": {
    "user_id": 101,
    "page": "/home"
  },
  "derived": {
    "country": "India",
    "session_id": "S123"
  }
}
```

Now the separation is explicit.

---

#### Implementation Approaches

##### Option 1: Original Fields Flat, Derived Fields Nested

```json
{
  "user_id": 101,
  "page": "/home",
  "derived": {
    "country": "India",
    "session_id": "S123"
  }
}
```

Best when consumers primarily access source fields.

---

##### Option 2: Derived Fields Flat, Original Fields Nested

```json
{
  "country": "India",
  "session_id": "S123",
  "source": {
    "user_id": 101,
    "page": "/home"
  }
}
```

Best when consumers mainly care about enriched fields.

---

##### Option 3: Everything Flattened with Naming Convention

```json
{
  "src_user_id": 101,
  "src_page": "/home",
  "derived_country": "India",
  "derived_session_id": "S123"
}
```

Best for SQL-heavy environments where nested structures are inconvenient.

---

##### Option 4: Separate Source and Derived Datasets

```text
Source Table
------------
user_id
page
```

```text
Derived Table
-------------
user_id
country
session_id
```

Joined only when needed.

Provides the strongest separation between source and derived data.

---

#### Benefits

✅ Clear separation between source and derived attributes

✅ Improved lineage and traceability

✅ Easier debugging

✅ Easier auditing

✅ Original payload remains recoverable

✅ Reduces schema confusion in complex pipelines

---

#### Limitations / Gotchas

##### 1. Increased Schema Complexity

Nested structures can make querying more difficult.

---

##### 2. Additional Storage Overhead

Keeping both original and derived representations may increase storage requirements.

---

##### 3. Consumer Adaptation

Consumers must understand the wrapper structure to access the correct fields.

---

#### Where It Fits

```text
Data Enrichment
↓
Data Decoration
↓
Wrapper Pattern
```

Static Joiner and Dynamic Joiner focus on:

```text
Adding Business Context
```

Wrapper focuses on:

```text
Preserving Structure and Lineage
While Adding Context
```

---

#### One-Line Summary

> The Wrapper pattern decorates data by attaching additional attributes while preserving a clear separation between the original payload and the derived or enriched information.

---

#### Interview Memory Hook

```text
Wrapper =
Original Data
+
Additional Context
+
Clear Separation
```

Remember:

```text
Wrapper
≠ Transformation

Wrapper
=
Preserve Original Data
While Adding New Information
```


### Metadata Decorator Pattern

#### Problem

Business datasets often require additional information for:

- Auditing
- Debugging
- Monitoring
- Lineage tracking
- Troubleshooting

Examples:

- Ingestion timestamp
- Source file
- Batch ID
- Pipeline version
- Retry count

These fields are useful for engineers but usually irrelevant to business users.

If metadata is added directly to the business dataset, the schema becomes cluttered and harder to understand.

---

#### Core Idea

A Metadata Decorator enriches a dataset with **technical and operational information about the data**, while keeping business data clean and easy to consume.

Think:

```text
Business Data
+
Metadata About The Data
```

Unlike business enrichment, metadata does not describe the business entity itself.

It describes:

```text
Where the data came from
How it was processed
When it was processed
Which pipeline processed it
```

---

#### Mental Model

Metadata Decorator deals with:

```text
Data About Data
```

Example:

Business Data:

```json
{
  "order_id": 1001,
  "customer_id": 123,
  "amount": 500
}
```

Metadata:

```json
{
  "ingestion_time": "2025-01-01 10:00:00",
  "source_file": "orders_01.csv",
  "batch_id": 55,
  "pipeline_version": "v2.1"
}
```

Notice:

```text
amount
```

describes the order.

```text
batch_id
```

describes the processing of the order.

---

#### Why Not Store Metadata in the Main Dataset?

Suppose a business table contains:

```text
order_id
customer_id
amount
batch_id
source_file
pipeline_version
retry_count
checkpoint_version
job_name
```

Business users typically care about:

```text
order_id
customer_id
amount
```

The remaining columns add noise and increase schema complexity.

The Metadata Decorator pattern helps separate business concerns from operational concerns.

---

#### Common Metadata Examples

##### Lineage Metadata

```text
source_system
source_file
producer_id
topic_name
```

---

##### Processing Metadata

```text
batch_id
pipeline_version
job_id
run_id
```

---

##### Timing Metadata

```text
ingestion_time
processing_time
load_time
```

---

##### Operational Metadata

```text
retry_count
processing_status
checkpoint_version
```

---

#### Implementation Approaches

##### Option 1: Metadata Embedded in the Main Dataset

```json
{
  "order_id": 1001,
  "amount": 500,
  "ingestion_time": "2025-01-01",
  "batch_id": 55
}
```

Simple but can clutter business-facing schemas.

---

##### Option 2: Nested Metadata Structure

```json
{
  "order_id": 1001,
  "amount": 500,
  "metadata": {
    "batch_id": 55,
    "source_file": "orders.csv"
  }
}
```

Provides logical separation while remaining in a single dataset.

---

##### Option 3: Separate Metadata Dataset

Business Table:

```text
order_id
customer_id
amount
```

Metadata Table:

```text
order_id
batch_id
source_file
ingestion_time
pipeline_version
```

Provides the cleanest separation and is often preferred when metadata is primarily used by engineering teams.

---

#### Metadata Decorator vs Wrapper

| Wrapper | Metadata Decorator |
|----------|----------|
| Adds business context | Adds technical context |
| Focuses on business enrichment | Focuses on operational enrichment |
| Consumer-facing attributes | Engineering-facing attributes |
| Example: customer_tier, country, device_type | Example: batch_id, source_file, ingestion_time |
| Helps explain the business entity | Helps explain the data's origin and processing |

---

#### Benefits

✅ Improved data lineage

✅ Easier auditing

✅ Easier debugging

✅ Better observability

✅ Cleaner business-facing schemas

✅ Supports operational monitoring

---

#### Limitations / Gotchas

##### 1. Additional Storage

Metadata increases dataset size.

---

##### 2. Additional Maintenance

Metadata must remain accurate throughout the pipeline.

Incorrect metadata can be more harmful than missing metadata.

---

##### 3. Join Overhead

If metadata is stored separately, additional joins may be required during investigations or audits.

---

#### Where It Fits

```text
Data Enrichment
↓
Data Decoration
├── Wrapper
└── Metadata Decorator
```

Wrapper focuses on:

```text
Business Meaning
```

Metadata Decorator focuses on:

```text
Operational Meaning
```

---

#### One-Line Summary

> A Metadata Decorator enriches data with technical and operational metadata such as lineage, processing, and audit information while keeping business-facing datasets clean and focused on business attributes.

---

#### Interview Memory Hook

```text
Wrapper
=
Business Context
```

```text
Metadata Decorator
=
Data About Data
```

Remember:

```text
Business Data
+
Operational Metadata
=
Metadata Decorator
```

## Data Aggregations

### Local Aggregator Pattern

#### Problem

Aggregating large distributed datasets can require significant network transfer.

Without optimization:

```text
All Records
↓
Shuffle Across Network
↓
Aggregate
```

Large shuffles increase:

- Network traffic
- Execution time
- Resource consumption

---

#### Core Idea

Perform aggregation locally on each worker before shuffling data.

```text
Local Aggregation
↓
Shuffle Partial Results
↓
Final Aggregation
```

Instead of transferring every row, only partial aggregate results are transferred.

---

#### Example

Input:

```text
Executor 1
India
India
India
US
```

Local aggregation:

```text
Executor 1
India → 3
US → 1
```

Instead of shuffling four records, only two aggregated records are transferred.

---

#### Mental Model

Think:

```text
Aggregate Early
Move Less Data
```

or

```text
Local Reduce
↓
Shuffle
↓
Global Reduce
```

---

#### Benefits

✅ Reduced shuffle volume

✅ Lower network traffic

✅ Faster execution

✅ Better scalability

---

#### Limitations / Gotchas

##### 1. Not Applicable To Every Operation

Works best for:

- COUNT
- SUM
- MIN
- MAX
- AVG (partial aggregates)

Less useful when operations require the complete dataset.

---

##### 2. Does Not Eliminate Shuffle

Local aggregation reduces shuffle volume but cannot completely remove shuffle.

Records with the same key must still meet for final aggregation.

---

##### 3. Data Skew Still Exists

Example:

```text
India → 900M rows
US → 50M rows
```

Even after local aggregation, skewed keys may overload a small number of partitions.

Common mitigation:

```text
Salting
```

---

#### Relationship To Spark

Spark automatically applies local aggregation for many aggregate operations.

Typical execution pattern:

```text
Partial Aggregate
↓
Shuffle
↓
Final Aggregate
```

This is conceptually similar to:

```text
Map
↓
Combine
↓
Reduce
```

from MapReduce.

---

#### One-Line Summary

> A Local Aggregator performs partial aggregation close to the data source before shuffling, reducing network traffic and improving distributed aggregation performance.

---

#### Interview Memory Hook

```text
Local Aggregator =
Aggregate Early
+
Shuffle Less
+
Aggregate Again
```

Remember:

```text
Goal:
Reduce Shuffle

Not:
Eliminate Shuffle
```

### Distributed Aggregator Pattern

#### Problem

Aggregating large datasets on a single machine does not scale.

Example:

```sql
SELECT country, COUNT(*)
FROM visits
GROUP BY country
```

For billions of records, sending all data to one machine creates:

- Network bottlenecks
- Memory pressure
- Poor scalability
- Slow execution

---

#### Core Idea

Perform aggregation in multiple stages across a distributed cluster.

```text
Local Aggregation
↓
Shuffle
↓
Final Aggregation
```

Instead of moving every record across the network, partial aggregate results are exchanged and combined.

---

#### Mental Model

Think:

```text
Aggregate Early
↓
Move Less Data
↓
Aggregate Again
```

or:

```text
Map
↓
Combine
↓
Reduce
```

This is the same principle used by MapReduce.

---

#### Example

Input Data:

```text
Executor 1
India
India
US

Executor 2
India
US
US
```

Local Aggregation:

```text
Executor 1
India → 2
US → 1

Executor 2
India → 1
US → 2
```

Shuffle:

```text
India Aggregates → Same Executor
US Aggregates → Same Executor
```

Final Aggregation:

```text
India → 3
US → 3
```

Instead of shuffling six records, only four aggregate records are shuffled.

---

#### Why Shuffle Is Required

For a final aggregate:

```sql
GROUP BY country
```

all records belonging to the same key must eventually meet.

Example:

```text
India records
```

may initially exist on:

```text
Executor 1
Executor 5
Executor 8
Executor 20
```

To calculate:

```text
India → Total Count
```

all India-related partial results must be brought together.

This data movement is called:

```text
Shuffle
```

---

#### Why Shuffle Is Expensive

Shuffle requires:

- Network transfer
- Disk I/O
- Serialization
- Deserialization

Example:

```text
Executor 1
↓
Executor 10

Executor 2
↓
Executor 10

Executor 3
↓
Executor 10
```

Large shuffles are often the most expensive part of a Spark job.

---

#### Local Aggregation Optimization

Instead of shuffling:

```text
India
India
India
India
India
```

local aggregation produces:

```text
India → 5
```

Only the aggregate result is shuffled.

Benefits:

- Less network traffic
- Smaller shuffle volume
- Faster execution

---

#### Data Skew Problem

Aggregation does not automatically eliminate skew.

Example:

```text
India → 900M rows
US → 50M rows
Germany → 50M rows
```

After shuffle:

```text
Executor A → India
Executor B → US
Executor C → Germany
```

Workload becomes:

```text
Executor A → 900M rows
Executor B → 50M rows
Executor C → 50M rows
```

Most tasks finish quickly.

One task becomes a straggler.

This is called:

```text
Data Skew
```

---

#### Salting Solution

Instead of:

```text
India
```

introduce artificial keys:

```text
India_1
India_2
India_3
India_4
India_5
```

Now the workload can be distributed:

```text
India_1 → Executor A
India_2 → Executor B
India_3 → Executor C
India_4 → Executor D
India_5 → Executor E
```

After aggregation:

```text
India_1
India_2
India_3
India_4
India_5
```

are combined into:

```text
India
```

This reduces skew and improves parallelism.

---

#### Benefits

✅ Scales to very large datasets

✅ Reduces network traffic through partial aggregation

✅ Improves cluster utilization

✅ Supports parallel processing

---

#### Limitations / Gotchas

##### 1. Shuffle Is Unavoidable

Aggregation can reduce shuffle volume but cannot eliminate shuffle entirely.

Records belonging to the same key must still be combined.

---

##### 2. Data Skew

Hot keys can overload a small number of partitions.

Symptoms:

- Long-running tasks
- Shuffle spills
- Executor OOMs
- Stragglers

---

##### 3. Network Cost

Large aggregations still require significant network movement.

Poor partitioning can increase shuffle costs.

---

#### Relationship To Spark

Spark automatically applies distributed aggregation for many aggregate operations.

Typical execution plan:

```text
Partial Aggregate
↓
Shuffle Exchange
↓
Final Aggregate
```

Common examples:

```sql
COUNT(*)
SUM()
AVG()
MIN()
MAX()
GROUP BY
```

---

#### Distributed Aggregator vs Local Aggregator

| Local Aggregator | Distributed Aggregator |
|------------------|-----------------------|
| Performs aggregation within a partition | Aggregates across the entire cluster |
| Reduces shuffle volume | Produces final global result |
| Optimization technique | Full aggregation strategy |
| No network communication required | Requires shuffle |

In practice:

```text
Distributed Aggregator
=
Local Aggregator
+
Shuffle
+
Final Aggregator
```

---

#### One-Line Summary

> A Distributed Aggregator performs aggregation across multiple machines by combining local aggregation, shuffle, and final aggregation, enabling scalable processing of large datasets while minimizing data movement.

---

#### Interview Memory Hook

```text
Distributed Aggregator =
Local Aggregate
+
Shuffle
+
Final Aggregate
```

Remember:

```text
Goal:
Scale Aggregation

Main Challenge:
Data Skew

Common Solution:
Salting
```

## Sessionization

### Incremental Sessionizer Pattern

#### Problem

Sessionization groups related events into user sessions based on periods of activity and inactivity.

Example:

| user_id | event_time |
|----------|----------|
| 101 | 10:00 |
| 101 | 10:05 |
| 101 | 10:10 |
| 101 | 11:30 |

Using a 30-minute inactivity threshold:

```text
10:00
10:05
10:10
```

becomes:

```text
Session 1
```

and:

```text
11:30
```

becomes:

```text
Session 2
```

A naive implementation recalculates all sessions whenever new events arrive.

```text
Read Entire History
↓
Rebuild All Sessions
↓
Write Results
```

This becomes expensive as data volume grows.

---

#### Core Idea

Update only the sessions affected by newly arrived events.

```text
Existing Sessions
+
New Events
↓
Updated Sessions
```

Instead of rebuilding all historical sessions, only incremental changes are processed.

---

#### Mental Model

Think:

```text
CDC For Sessions
```

or:

```text
Existing Session State
+
New Events
=
Updated Session State
```

The goal is to apply changes rather than recompute everything.

---

#### Example

Existing Session:

```text
User 101

10:00
10:05
10:10
```

Current Output:

```text
Session A
```

New Event Arrives:

```text
10:15
```

Instead of:

```text
Recompute Entire Session History
```

simply:

```text
Add Event To Session A
```

and update the session.

---

#### Why It Exists

Suppose:

```text
100 Million Historical Events
+
1,000 New Events
```

A full rebuild processes:

```text
100,001,000 Events
```

An incremental approach processes:

```text
1,000 New Events
```

This significantly reduces computation and latency.

---

#### Benefits

✅ Lower processing cost

✅ Faster updates

✅ Reduced recomputation

✅ Better scalability

✅ Suitable for continuously arriving data

---

#### The Hard Part: Late Data

Example:

Existing Session:

```text
10:00
10:05
10:10
```

Late Event Arrives:

```text
10:03
```

The session may need to be updated.

More challenging:

```text
10:25
```

A late event may:

- Extend an existing session
- Merge two sessions
- Change session boundaries

This makes sessionization more complex than simple aggregation.

---

#### Common Techniques Used With Incremental Sessionization

- Stateful processing
- Watermarks
- Event-time processing
- Session windows
- Late-data handling

These help determine when a session is considered complete.

---

#### Common Use Cases

##### Web Analytics

```text
User Browsing Sessions
```

Examples:

- Google Analytics
- Adobe Analytics

---

##### E-Commerce

```text
Shopping Sessions
```

Track user journeys and purchase behavior.

---

##### Streaming Platforms

```text
Viewing Sessions
```

Examples:

- Netflix
- YouTube
- Spotify

---

##### Gaming

```text
Player Activity Sessions
```

Track gameplay behavior and engagement.

---

#### Relationship To Spark

Spark provides built-in support through:

```python
session_window()
```

which handles much of the sessionization logic automatically.

Session windows are essentially a managed implementation of the sessionization concept.

---

#### Incremental Sessionizer vs Stateful Sessionizer

| Incremental Sessionizer | Stateful Sessionizer |
|-------------------------|---------------------|
| Focuses on processing only new events | Focuses on storing active session state |
| Optimization strategy | Implementation technique |
| Avoids recomputation | Maintains session information in memory/state |
| Updates existing sessions | Tracks session lifecycle |

Many real-world systems use both together.

---

#### Limitations / Gotchas

##### 1. Late Arriving Data

Late events can modify existing sessions or merge sessions.

---

##### 2. Session Boundary Changes

A newly arrived event may force recalculation of nearby sessions.

---

##### 3. State Management Complexity

Incremental updates often require maintaining session state across processing runs.

---

#### One-Line Summary

> An Incremental Sessionizer updates only the sessions affected by newly arriving events, avoiding expensive recomputation of all historical sessions.

---

#### Interview Memory Hook

```text
Incremental Sessionizer =
Existing Sessions
+
New Events
↓
Update Only What Changed
```

Remember:

```text
Goal:
Avoid Recomputing History

Main Challenge:
Late Data
```

### Stateful Sessionizer Pattern

#### Problem

Sessionization requires determining whether a new event belongs to an existing session or starts a new one.

Without maintaining state, every incoming event may require re-reading historical data.

```text
New Event
↓
Read Historical Events
↓
Recalculate Session
↓
Update Output
```

As event volumes grow, this becomes expensive and inefficient.

---

#### Core Idea

Maintain active session information in state and update it as new events arrive.

```text
Current Session State
+
New Event
↓
Updated Session State
```

Instead of rebuilding sessions from history, the system continuously updates the current session.

---

#### Mental Model

Think:

```text
Stateful Sessionizer
=
Current Session Cache
```

Store only the information needed to maintain active sessions:

- Session start time
- Last activity time
- Session attributes
- Event counts
- Running metrics

and update them incrementally.

---

#### Example

Current State:

```text
User 101

Session Start = 10:00
Last Activity = 10:10
Pages Visited = 5
```

New Event:

```text
10:15
```

Assume inactivity threshold:

```text
30 Minutes
```

Since:

```text
10:15 - 10:10 = 5 Minutes
```

the session remains active.

Updated State:

```text
User 101

Session Start = 10:00
Last Activity = 10:15
Pages Visited = 6
```

No historical events need to be reprocessed.

---

#### Why It Exists

Without state:

```text
Event
↓
Query Historical Data
↓
Rebuild Session
```

With state:

```text
Event
↓
Update Existing Session State
```

This significantly reduces processing overhead and enables real-time sessionization.

---

#### Session Lifecycle

```text
New Event
↓
Lookup Session State
↓
Session Exists?
```

If yes:

```text
Update Session
```

If no:

```text
Create New Session
```

Eventually:

```text
Session Inactive
↓
Emit Final Session
↓
Remove State
```

---

#### Why Watermarks Matter

Session state cannot be stored forever.

Without cleanup:

```text
More Users
↓
More Sessions
↓
More State
↓
Memory Growth
```

Watermarks help determine when a session is considered complete.

```text
Session Expired
↓
Output Session
↓
Delete State
```

This prevents unbounded state growth.

---

#### Benefits

✅ Real-time session tracking

✅ Avoids repeated processing of historical data

✅ Lower latency

✅ Better scalability

✅ Efficient handling of continuous event streams

---

#### Common Use Cases

##### Web Analytics

```text
User Browsing Sessions
```

---

##### E-Commerce

```text
Shopping Sessions
```

---

##### Streaming Platforms

```text
Viewing Sessions
```

Examples:

- Netflix
- YouTube
- Spotify

---

##### Gaming

```text
Player Activity Sessions
```

---

#### Relationship To Spark

Common Spark implementations include:

```python
session_window()
```

and stateful APIs such as:

```python
mapGroupsWithState()
flatMapGroupsWithState()
```

Spark maintains state for active sessions and updates it as new events arrive.

---

#### Stateful Sessionizer vs Incremental Sessionizer

| Stateful Sessionizer | Incremental Sessionizer |
|---------------------|-------------------------|
| Maintains active session state | Processes only new events |
| Focuses on storing session information | Focuses on avoiding recomputation |
| Implementation technique | Optimization strategy |
| Requires state management | Requires change-aware processing |

Many real-world systems use both patterns together.

---

#### Limitations / Gotchas

##### 1. State Management Overhead

Maintaining state consumes:

- Memory
- Storage
- Checkpoint resources

---

##### 2. Watermark Configuration

Watermarks that are too small:

```text
State Removed Too Early
```

Watermarks that are too large:

```text
State Retained Too Long
```

Both can cause operational issues.

---

##### 3. Late Arriving Data

Late events may arrive after session state has already been removed.

Result:

```text
Missing Session Updates
```

or

```text
New Session Created Incorrectly
```

---

#### One-Line Summary

> A Stateful Sessionizer maintains active session information in state and continuously updates sessions as new events arrive, enabling efficient real-time sessionization without repeatedly processing historical data.

---

#### Interview Memory Hook

```text
Stateful Sessionizer =
Session State
+
New Events
+
Watermarks
=
Real-Time Session Tracking
```

Remember:

```text
Incremental Sessionizer
=
Update Only What Changed

Stateful Sessionizer
=
Remember Current Session State
```

## Data Ordering

### Bin Pack Orderer Pattern

#### Problem

In distributed systems, workloads are often unevenly distributed.

Example:

```text
File A = 1 MB
File B = 2 MB
File C = 500 MB
File D = 700 MB
File E = 3 MB
```

If work is assigned naively:

```text
Worker 1 → 1 MB
Worker 2 → 2 MB
Worker 3 → 500 MB
Worker 4 → 700 MB
```

some workers finish quickly while others continue processing.

Result:

- Poor resource utilization
- Straggler tasks
- Longer job completion times

---

#### Core Idea

Group records, files, or tasks into balanced "bins" so that each worker receives a similar amount of work.

```text
Input Workload
↓
Bin Packing
↓
Balanced Work Units
↓
Parallel Processing
```

The goal is not to sort data.

The goal is to balance workload.

---

#### Mental Model

Think of loading packages into delivery trucks.

Bad:

```text
Truck 1 → 5 kg
Truck 2 → 10 kg
Truck 3 → 500 kg
Truck 4 → 600 kg
```

Good:

```text
Truck 1 → 280 kg
Truck 2 → 285 kg
Truck 3 → 275 kg
Truck 4 → 275 kg
```

All trucks finish their deliveries around the same time.

---

#### Example

Input Files:

```text
A = 100 MB
B = 90 MB
C = 80 MB
D = 20 MB
E = 10 MB
```

Naive Assignment:

```text
Worker 1 → A
Worker 2 → B
Worker 3 → C
Worker 4 → D + E
```

Workload:

```text
100 MB
90 MB
80 MB
30 MB
```

Uneven distribution.

---

Bin-Packed Assignment:

```text
Worker 1 → A
Worker 2 → B + E
Worker 3 → C + D
```

Workload:

```text
100 MB
100 MB
100 MB
```

Balanced distribution.

---

#### Why It Exists

In distributed systems:

```text
Slowest Task
↓
Determines Job Completion Time
```

Even if most tasks finish quickly, one oversized task can delay the entire job.

Bin packing reduces these imbalances.

---

#### Common Use Cases

##### File Processing

```text
Many Files
Different Sizes
```

Distribute files evenly across workers.

---

##### Data Lake Compaction

```text
Thousands Of Small Files
```

Group files into balanced compaction tasks.

---

##### Distributed Batch Processing

```text
Uneven Workloads
```

Balance work across executors or workers.

---

##### Storage Optimization

Combine small files into larger, more efficient units.

---

#### Benefits

✅ Better resource utilization

✅ Improved parallelism

✅ Reduced straggler tasks

✅ Faster overall execution

✅ More predictable workloads

---

#### Relationship To Spark

Spark does not expose a specific "Bin Pack Orderer" operator.

However, similar ideas appear in:

- Delta Lake OPTIMIZE
- File compaction
- AQE partition coalescing
- Task scheduling
- Workload planning

The underlying principle is:

```text
Balance Workload Across Workers
```

---

#### Repartition vs Bin Pack Orderer

| Repartition | Bin Pack Orderer |
|-------------|------------------|
| Balances rows across partitions | Balances workload across workers |
| Uses partitioning logic (hash/range) | Uses workload size or cost estimates |
| Focuses on data distribution | Focuses on work distribution |
| Equal rows may still mean unequal work | Attempts to equalize actual work |

Remember:

```text
Equal Rows
≠
Equal Work
```

---

#### Limitations / Gotchas

##### 1. Perfect Balance Is Rare

Most implementations use heuristics.

Goal:

```text
Good Enough Balance
```

rather than mathematically perfect distribution.

---

##### 2. Requires Size Estimation

The system must estimate:

- File size
- Record count
- Processing cost

before work can be balanced.

---

##### 3. Does Not Solve Data Skew

Bin packing balances workload size.

It does not solve:

```text
Hot Keys
```

or

```text
Aggregation Skew
```

which often require techniques such as salting.

---

#### Bin Pack Orderer vs Data Skew

| Bin Pack Orderer | Data Skew |
|------------------|-----------|
| Balances workload size | Balances key distribution |
| Focuses on task sizes | Focuses on record distribution |
| Prevents stragglers | Prevents overloaded partitions |
| Common in file processing | Common in joins and aggregations |

---

#### One-Line Summary

> A Bin Pack Orderer organizes files, records, or tasks into balanced groups so that distributed workers receive similar workloads, improving parallelism and reducing straggler tasks.

---

#### Interview Memory Hook

```text
Bin Pack Orderer =
Balance Work
Not Data
```

Remember:

```text
Goal:
Equal Workload Per Worker

Not:
Sort Data
```

### FIFO Orderer Pattern (First-In, First-Out)

#### Problem

Some systems require records to be processed in the exact order they arrive.

Example:

```text
Account Updates

Deposit +100
Withdraw -50
Deposit +200
```

Correct processing order:

```text
+100
↓
-50
↓
+200
```

If processed out of order:

```text
-50
↓
+100
↓
+200
```

the resulting state may be incorrect.

---

#### Core Idea

Process records in the same order they were received.

```text
First In
↓
First Out
```

The earliest record is always processed before later records.

---

#### Mental Model

Think of a supermarket queue.

```text
Person A Arrives
Person B Arrives
Person C Arrives
```

Service order:

```text
A
↓
B
↓
C
```

not:

```text
C
↓
A
↓
B
```

Arrival order determines processing order.

---

#### Example

Incoming Events:

```text
Event 1 → 10:00
Event 2 → 10:01
Event 3 → 10:02
```

FIFO Processing:

```text
Process Event 1
↓
Process Event 2
↓
Process Event 3
```

The order is preserved.

---

#### Why It Exists

Many systems contain state transitions that depend on event ordering.

Example:

```text
Order Created
↓
Order Approved
↓
Order Shipped
↓
Order Delivered
```

If events arrive or are processed out of order:

```text
Order Delivered
↓
Order Created
```

the system enters an invalid state.

FIFO ensures state changes occur in the intended sequence.

---

#### Common Use Cases

##### Financial Systems

```text
Deposits
Withdrawals
Transfers
```

Processing order directly affects balances.

---

##### Inventory Systems

```text
Stock Added
Stock Reserved
Stock Shipped
```

Incorrect ordering can produce invalid inventory counts.

---

##### Workflow Engines

```text
Created
Approved
Completed
```

Events must follow a valid lifecycle.

---

##### Messaging Systems

Examples:

- Kafka
- RabbitMQ
- AWS SQS FIFO

---

#### Benefits

✅ Predictable processing

✅ Correct state transitions

✅ Easier auditing

✅ Easier debugging

✅ Simpler reasoning about event flows

---

#### The Trade-Off

FIFO provides correctness but often reduces parallelism.

Example:

```text
Event 1
↓
Must Finish
↓
Process Event 2
```

Compared to:

```text
Event 1
Event 2
Event 3
↓
Process In Parallel
```

Strict ordering typically reduces throughput.

---

#### Distributed Systems Challenge

Global FIFO is difficult in distributed systems.

Example:

```text
Machine A
Machine B
Machine C
```

Network delays and parallel processing can cause events to arrive in different orders.

As a result, many systems provide:

```text
FIFO Within A Partition
```

instead of:

```text
FIFO Across The Entire System
```

---

#### Relationship To Kafka

Kafka is one of the most common FIFO examples.

Guarantee:

```text
Ordering Within A Partition
```

Example:

```text
Partition 1

A
↓
B
↓
C
```

Order is preserved.

```text
Partition 2

X
↓
Y
↓
Z
```

Order is preserved.

However:

```text
A, B, C
```

and

```text
X, Y, Z
```

have no guaranteed ordering relative to each other.

---

#### Relationship To Spark

Spark generally does not guarantee global ordering.

Example:

```python
df.orderBy("event_time")
```

may produce sorted output, but subsequent distributed operations can still execute in parallel.

Strict ordering usually requires additional coordination and often reduces scalability.

---

#### FIFO Orderer vs Bin Pack Orderer

| FIFO Orderer | Bin Pack Orderer |
|-------------|------------------|
| Optimizes for correct ordering | Optimizes for balanced workload |
| Prioritizes correctness | Prioritizes parallelism |
| Often reduces throughput | Often improves throughput |
| Common in event processing | Common in workload distribution |

---

#### Limitations / Gotchas

##### 1. Reduced Parallelism

Maintaining order often prevents maximum parallel execution.

---

##### 2. Lower Throughput

Higher ordering guarantees usually come at the cost of performance.

---

##### 3. Difficult To Scale Globally

Global ordering becomes increasingly expensive as systems become more distributed.

---

#### One-Line Summary

> A FIFO Orderer processes records in the same order they were received, ensuring correct state transitions and predictable behavior when event ordering matters.

---

#### Interview Memory Hook

```text
FIFO Orderer =
Arrival Order
=
Processing Order
```

Remember:

```text
FIFO Gives Correctness

Parallelism Gives Throughput

Distributed Systems Usually Trade
One For The Other
```

# Ch 6 Data Flow Design Patterns

## Sequence

### Local Sequencer Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**Medium**

#### Technical Complexity
**Low**

#### Typical Stakeholders
- Data Engineers
- Senior Data Engineers
- Data Architects
- Workflow Owners

---

#### Problem

Over time, a data pipeline can become a large monolithic process containing multiple responsibilities:

- Data ingestion
- Validation
- Transformation
- Aggregation
- Publishing

As the pipeline grows:

- Debugging becomes difficult
- Failures are harder to isolate
- Maintenance becomes expensive
- Reprocessing often requires rerunning the entire workflow

The challenge is to simplify the workflow without changing the underlying business logic.

---

#### Solution

Break a large pipeline into multiple smaller sequential steps, where each step has a single responsibility and executes only after the previous step succeeds.

Instead of:

```text
One Large Pipeline
```

Use:

```text
Validation
    ↓
Transformation
    ↓
Aggregation
    ↓
Publishing
```

Each stage performs a clearly defined task and passes its output to the next stage.

The sequencing can be implemented:

- Inside the processing framework
- Inside the orchestration layer (Airflow, Databricks Workflows, etc.)

---

#### Key Benefits

##### Separation of Concerns

Each task focuses on one responsibility.

```text
Validate Data
    ↓
Transform Data
    ↓
Publish Data
```

instead of:

```text
Validate + Transform + Aggregate + Publish
```

inside one large job.

##### Easier Maintenance

Smaller tasks are easier to:

- Understand
- Modify
- Test
- Troubleshoot

##### Better Failure Isolation

Failures can be isolated to a specific stage.

Example:

```text
Validation ✔
Transformation ✔
Publishing ✖
```

Only the publishing step may need attention instead of debugging the entire workflow.

##### Leverages Existing Orchestration Tools

Most workflow engines already support sequential execution and dependency management.

Examples:

- Apache Airflow
- Databricks Workflows
- AWS Step Functions
- Azure Data Factory

---

#### Tradeoffs

##### Too Few Steps

Results in:

- Monolithic workflows
- Difficult debugging
- Reduced maintainability

##### Too Many Steps

Results in:

- Excessive orchestration complexity
- More operational overhead
- Larger dependency graphs

The challenge is finding meaningful boundaries between tasks.

---

#### Data Architect Perspective

The Local Sequencer pattern is less about distributed systems and more about workflow design.

The key architectural question is:

> "Where should the workflow be divided so that each stage has a clear responsibility and can be maintained independently?"

This pattern improves:

- Workflow readability
- Operational supportability
- Long-term maintainability

without changing the ownership model.

Typically, the entire workflow remains under the responsibility of a single team.

---

#### Local Sequencer vs Isolated Sequencer

| Local Sequencer | Isolated Sequencer |
|----------------|-------------------|
| One team owns the workflow | Multiple teams own different workflow segments |
| Focuses on maintainability | Focuses on ownership isolation |
| Sequential tasks inside one workflow | Sequential execution across independently owned systems |
| Internal workflow organization | Cross-team coordination pattern |

---

#### Real-World Example

A daily sales pipeline initially contains:

```text
Read Sales Data
Validate Records
Join Product Data
Aggregate Metrics
Publish Dashboard Tables
```

As the codebase grows, the team restructures it into:

```text
Task 1: Validate Sales Data
        ↓
Task 2: Enrich Product Information
        ↓
Task 3: Generate Aggregations
        ↓
Task 4: Publish Reporting Tables
```

The business outcome remains identical, but the workflow becomes easier to operate and maintain.

---

#### Key Takeaway

**Local Sequencer organizes a large workflow into smaller sequential stages to improve maintainability, troubleshooting, and operational clarity while keeping ownership within a single team.**


### Isolated Sequencer Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**High**

#### Technical Complexity
**Low-Medium**

#### Typical Stakeholders
- Data Architects
- Platform Teams
- Data Engineering Teams
- Analytics Teams
- Multiple Independent Teams

---

#### Problem

As organizations grow, a single end-to-end data workflow often spans multiple teams.

Examples:

```text
Source Team
      ↓
Data Engineering Team
      ↓
Analytics Team
      ↓
Reporting Team
```

Each team owns a different part of the data flow and should be able to operate independently.

The challenge is:

- Maintaining ownership boundaries
- Reducing cross-team dependencies
- Coordinating execution between teams
- Allowing teams to evolve independently

without creating a tightly coupled ecosystem.

---

#### Solution

Split the workflow into independently owned components where each team is responsible only for its portion of the process.

Instead of one team orchestrating everything:

```text
Team A
 ├─ Ingest
 ├─ Transform
 ├─ Aggregate
 └─ Publish
```

use:

```text
Team A
   ↓
Team B
   ↓
Team C
```

Each team owns:

- Its code
- Its infrastructure
- Its deployment process
- Its SLAs

while participating in a larger sequential workflow.

---

#### Implementation Approaches

##### Data-Based Sequencing (Preferred)

The producer publishes data and the consumer independently detects and processes it.

```text
Producer Team
      ↓
Dataset/File/Table
      ↓
Consumer Team
```

Examples:

- File drop in cloud storage
- Delta table publication
- Kafka topic publication
- Database table exposure

The producer does not need to know:

- Who consumes the data
- How many consumers exist
- When consumers execute

This provides the highest level of isolation.

---

##### Task-Based Sequencing

The producer explicitly triggers the consumer's workflow.

```text
Producer Team
      ↓
Trigger Workflow
      ↓
Consumer Team
```

Examples:

- Airflow DAG triggers
- Databricks Workflow triggers
- API-based job execution
- Event-driven orchestration

This simplifies execution coordination but increases coupling.

The producer must know:

- Which workflow to trigger
- How to authenticate
- Where the workflow exists

---

#### Key Benefits

##### Strong Ownership Boundaries

Each team owns its portion of the workflow and can operate independently.

##### Independent Evolution

Teams can modify internal implementations without impacting upstream systems.

##### Scalability of Organization

As the organization grows, responsibilities remain clearly separated.

##### Reduced Operational Dependency

Consumers manage their own schedules, retries, and processing logic.

---

#### Tradeoffs

##### Data-Based Approach

Advantages:

- Loose coupling
- Better team autonomy
- Easier onboarding of new consumers

Disadvantages:

- Consumers must detect data availability
- Additional coordination mechanisms may be required

---

##### Task-Based Approach

Advantages:

- Simpler execution flow
- Immediate downstream processing

Disadvantages:

- Stronger coupling
- Producer gains knowledge of consumer internals
- Harder to evolve independently

---

#### Communication Is Critical

Isolation does not eliminate the need for coordination.

Teams must communicate changes such as:

- Column additions
- Column removals
- Column renames
- Data type changes
- Semantic meaning changes

For example:

```text
Customer_ID (STRING)
        ↓
Customer_ID (INTEGER)
```

can break downstream consumers even though ownership remains isolated.

Common mitigation strategies include:

- Data contracts
- Schema registries
- Compatibility checks
- Dataset versioning

---

#### Data Architect Perspective

The key architectural question is:

> "How can multiple teams participate in the same business workflow while remaining operationally independent?"

The pattern is fundamentally about balancing:

```text
Autonomy
    vs
Coordination
```

A well-designed isolated sequencer minimizes coupling while preserving reliable communication between teams.

---

#### Local Sequencer vs Isolated Sequencer

| Local Sequencer | Isolated Sequencer |
|----------------|-------------------|
| Single team ownership | Multiple team ownership |
| Workflow decomposition | Organizational decomposition |
| Focus on maintainability | Focus on autonomy and ownership |
| Internal pipeline structure | Cross-team workflow structure |
| Sequential tasks within one workflow | Sequential execution across independent systems |

---

#### Real-World Example

A retail company has three teams:

```text
Order Processing Team
        ↓
Customer Analytics Team
        ↓
Dashboard Team
```

The Order Processing Team publishes enriched order datasets.

```text
orders_enriched
```

The Customer Analytics Team independently consumes the dataset and generates customer metrics.

```text
customer_metrics
```

The Dashboard Team consumes the metrics and builds executive dashboards.

Each team owns its own code, schedules, and infrastructure while participating in a larger business workflow.

---

#### Key Takeaway

**Isolated Sequencer enables multiple independently owned systems or teams to participate in a sequential workflow while preserving ownership boundaries, autonomy, and loose coupling through well-defined interfaces and communication contracts.**


## Fan-In

### Aligned Fan-In Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**High**

#### Technical Complexity
**Low-Medium**

#### Typical Stakeholders
- Data Architects
- Data Engineering Teams
- Platform Teams

---

#### Problem

A downstream process depends on multiple upstream datasets, but it can only execute when **all required inputs for the same processing period are available**.

Example:

```text
Orders Data ──┐
              ├── Daily Sales Report
Customers ────┤
              │
Products ─────┘
```

If one dataset is missing or delayed, the report should not run.

---

#### Solution

Wait until all required inputs are available and aligned before starting downstream processing.

```text
Orders (2025-06-01) ──┐
Customers (2025-06-01)├── Process
Products (2025-06-01) ┘
```

Only when all datasets for the same business window arrive does the pipeline proceed.

---

#### Key Benefits

- Prevents partial or inconsistent outputs
- Guarantees data completeness
- Simplifies downstream logic
- Easier data quality validation

---

#### Tradeoffs

- Entire workflow waits for the slowest dependency
- Increased latency
- More dependency management
- Requires readiness detection mechanisms

---

#### Data Architect Perspective

The key question is:

> "Should downstream processing prioritize completeness or speed?"

Aligned Fan-In chooses **completeness and consistency** over low latency.

---

#### Real-World Examples

- Daily finance reporting
- Regulatory reporting
- Customer 360 generation
- Sales reporting requiring all source systems
- End-of-day reconciliation

---

#### Key Takeaway

**Aligned Fan-In ensures downstream processing starts only when all required upstream datasets for the same processing window are available, prioritizing consistency and completeness over latency.**


### Unaligned Fan-In Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**High**

#### Technical Complexity
**Medium**

#### Typical Stakeholders
- Data Architects
- Data Engineering Teams
- Platform Teams
- Analytics Teams

---

#### Problem

A downstream process depends on multiple upstream datasets, but waiting for every input can introduce excessive latency or cause SLA violations.

Example:

```text
Orders Data ──┐
              ├── Daily Sales Dashboard
Customers ────┤
              │
Returns ──────┘
```

If one upstream dataset is delayed, the business may still require the dashboard to be generated on time.

The challenge is balancing:

```text
Completeness
      vs
Timeliness
```

---

#### Solution

Allow downstream processing to begin even when some upstream inputs are unavailable.

Instead of:

```text
Orders     ✔
Customers  ✔
Returns    ✖

WAIT
```

Use:

```text
Orders     ✔
Customers  ✔
Returns    ✖

PROCESS ANYWAY
```

The pipeline proceeds when a predefined condition is met, such as:

- Minimum number of inputs available
- Critical datasets available
- Data completeness threshold reached
- SLA deadline reached

---

#### Common Trigger Conditions

##### Availability Threshold

```text
3 of 4 inputs available
```

##### Percentage Threshold

```text
90% of expected records received
```

##### Deadline-Based

```text
Run at 08:00 regardless of missing inputs
```

##### Priority-Based

```text
Orders + Customers available
Returns optional
```

---

#### Key Benefits

##### Lower Latency

Results are available sooner without waiting for slow dependencies.

##### Improved SLA Compliance

Downstream consumers receive data on time even if some upstream systems are delayed.

##### Better Fault Tolerance

A single delayed source does not block the entire workflow.

##### Increased System Availability

Critical business processes can continue operating despite upstream issues.

---

#### Tradeoffs

##### Incomplete Results

Outputs may initially be missing information from late-arriving sources.

##### Increased Complexity

Additional logic is needed to handle late data and corrections.

##### Reprocessing Requirements

When missing inputs arrive later, outputs may need:

- Reprocessing
- Corrections
- Incremental updates

##### More Operational Overhead

Monitoring and reconciliation become more important.

---

#### Relationship to Earlier Patterns

Unaligned Fan-In often relies on patterns discussed earlier in the book:

- Late Data Integrator
- Keyed Idempotency
- Merger
- Stateful Merger

These patterns help safely incorporate late-arriving data without producing duplicates or inconsistent results.

---

#### Data Architect Perspective

The key architectural question is:

> "Is it more important to have complete data or timely data?"

Choose **Aligned Fan-In** when:

- Accuracy is critical
- Regulatory requirements exist
- Partial results are unacceptable

Choose **Unaligned Fan-In** when:

- Low latency is important
- Business can tolerate temporary incompleteness
- A correction strategy exists for late data

---

#### Aligned Fan-In vs Unaligned Fan-In

| Aligned Fan-In | Unaligned Fan-In |
|---------------|------------------|
| Waits for all inputs | Processes with partial inputs |
| Prioritizes completeness | Prioritizes timeliness |
| Simpler downstream logic | Requires late-data handling |
| Higher latency | Lower latency |
| Easier consistency guarantees | Requires correction mechanisms |

---

#### Real-World Example

A sales dashboard depends on:

```text
Orders
Customers
Returns
```

At 08:00:

```text
Orders     ✔
Customers  ✔
Returns    ✖
```

The dashboard is generated using available data to meet the business SLA.

At 09:00:

```text
Returns    ✔
```

The system performs a correction or reprocessing step to incorporate the missing data and produce a fully accurate result.

---

#### Key Takeaway

**Unaligned Fan-In allows downstream processing to begin before all upstream inputs are available, prioritizing timeliness over completeness. Successful implementations require a strategy for handling late-arriving data and maintaining idempotent corrections.**


## Fan-out

### Parallel Split Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**Medium-High**

#### Technical Complexity
**Low**

#### Typical Stakeholders
- Data Architects
- Data Engineering Teams
- Workflow Owners
- Platform Teams

---

#### Problem

A single upstream task produces data that must be processed by multiple independent downstream tasks.

Executing these tasks sequentially increases the overall workflow duration, even though they have no dependency on one another.

Example:

```text
Customer Data
      ↓
Fraud Detection
      ↓
Marketing Analytics
      ↓
Reporting
```

Each task waits unnecessarily for the previous one to complete.

---

#### Solution

Split the workflow into multiple parallel branches so independent tasks can execute simultaneously.

Instead of:

```text
Customer Data
      ↓
Fraud Detection
      ↓
Marketing Analytics
      ↓
Reporting
```

Use:

```text
           Customer Data
          /      |       \
         ↓       ↓        ↓
   Fraud     Marketing   Reporting
```

Each branch processes the same input independently and concurrently.

---

#### Key Benefits

##### Reduced Execution Time

Independent tasks execute simultaneously, reducing the total workflow duration.

##### Better Resource Utilization

Available compute resources can be used more efficiently instead of remaining idle.

##### Independent Processing

Each downstream task can evolve, scale, and fail independently.

##### Improved Scalability

New consumers can often be added without affecting existing processing branches.

---

#### Tradeoffs

##### Increased Resource Consumption

Multiple parallel jobs may increase:

- CPU usage
- Memory usage
- Storage I/O
- Network traffic

##### Shared Resource Contention

Concurrent tasks may compete for:

- Shared files
- Tables
- APIs
- Compute resources

##### More Complex Failure Handling

Some branches may succeed while others fail, requiring clear retry and recovery strategies.

##### Dependency Management

Downstream workflows must define whether they depend on:

- One branch
- Multiple branches
- All branches (Fan-In)

---

#### Data Architect Perspective

The key architectural question is:

> "Can these downstream tasks execute independently?"

If the answer is **yes**, they are good candidates for a Parallel Split.

The pattern optimizes for:

```text
Performance
Scalability
Throughput
```

by removing unnecessary sequential execution.

---

#### Parallel Split vs Exclusive Choice

| Parallel Split | Exclusive Choice |
|---------------|------------------|
| Executes all branches | Executes only one branch |
| Used for independent parallel work | Used for conditional routing |
| Improves throughput | Implements business decision logic |
| One input → Many outputs | One input → One selected output |

---

#### Relationship to Fan-In

Parallel Split is often paired with a Fan-In pattern.

Example:

```text
       A
      / \
     B   C
      \ /
       D
```

- **Parallel Split** at **A** distributes work.
- **Fan-In** at **D** combines the results.

Together they form a common workflow pattern in data pipelines.

---

#### Real-World Example

A daily customer dataset is published.

Multiple independent workflows consume it simultaneously:

```text
Customer Dataset
      │
      ├─ Fraud Detection
      ├─ Customer 360
      ├─ Marketing Analytics
      └─ Executive Reporting
```

Each workflow performs its own processing without waiting for the others.

---

#### Key Takeaway

**Parallel Split distributes work from one upstream task to multiple independent downstream tasks that execute concurrently, improving throughput and reducing overall workflow execution time.**


### Exclusive Choice Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**Medium-High**

#### Technical Complexity
**Low**

#### Typical Stakeholders
- Data Architects
- Data Engineering Teams
- Workflow Owners
- Business Analysts

---

#### Problem

A workflow must decide **which one** of several possible processing paths to execute based on business rules.

Executing every branch would waste compute resources because only one branch is applicable.

Example:

```text
Incoming Transaction

Is Amount > ₹50,000?

      Yes ──► Fraud Investigation

      No  ──► Standard Processing
```

Only one path should execute.

---

#### Solution

Introduce a decision point that evaluates predefined conditions and routes the workflow to **exactly one** downstream branch.

Example:

```text
                Order
                  │
          Is International?
             /           \
           Yes           No
           │              │
   International     Domestic
     Pipeline         Pipeline
```

The workflow follows only the branch whose condition evaluates to true.

---

#### Key Benefits

##### Efficient Resource Usage

Only the required processing path is executed, avoiding unnecessary computation.

##### Flexible Business Logic

Routing rules can be modified without redesigning the entire workflow.

##### Clear Separation of Responsibilities

Each branch implements a specific business scenario independently.

##### Easier Maintenance

Individual branches can evolve without affecting unrelated processing paths.

---

#### Tradeoffs

##### Growing Decision Complexity

As business rules increase, routing logic can become difficult to understand and maintain.

##### Rule Management

Conflicting or overlapping conditions may lead to incorrect routing if not carefully designed.

##### Testing Overhead

Each possible branch and routing condition must be validated independently.

##### Uneven Workloads

Some branches may execute much more frequently than others, leading to resource imbalance.

---

#### Data Architect Perspective

The key architectural question is:

> "Does every consumer need this data, or should processing depend on business conditions?"

Exclusive Choice optimizes for:

```text
Efficiency
Business Flexibility
Workflow Simplicity
```

rather than maximum parallelism.

It represents **business-driven routing**, not technical optimization.

---

#### Exclusive Choice vs Parallel Split

| Exclusive Choice | Parallel Split |
|-----------------|----------------|
| Executes one branch | Executes all branches |
| Condition-driven | Independence-driven |
| Business decision | Performance optimization |
| One input → One output path | One input → Multiple output paths |

---

#### Relationship to Workflow Design

Exclusive Choice is often followed by a merge point where different processing paths eventually converge.

Example:

```text
            Order
              │
      Is Premium Customer?
         /            \
       Yes            No
       │               │
 Premium Flow    Standard Flow
       \               /
        ─────► Merge ◄─────
```

Only one branch executes, but both eventually produce a common output.

---

#### Real-World Example

A customer places an order.

Depending on the payment method:

```text
Order
  │
  ├── Credit Card → Card Validation
  ├── UPI         → UPI Validation
  └── COD         → COD Verification
```

Only the workflow corresponding to the selected payment method is executed.

---

#### Key Takeaway

**Exclusive Choice introduces conditional routing into a workflow, ensuring that only the branch matching the business rules executes, improving efficiency and keeping processing logic focused.**



## Orchestration

### Single Runner Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**Medium**

#### Technical Complexity
**Low**

#### Problem

A workflow consists of multiple tasks, but allowing them to execute concurrently could cause:

- Duplicate processing
- Data corruption
- Race conditions
- Resource contention

The challenge is ensuring only one execution path operates at a time.

---

#### Solution

Execute workflow tasks sequentially through a single orchestrator or runner.

```text
Task A
   ↓
Task B
   ↓
Task C
```

Only one task progresses at a time.

---

#### Key Benefits

- Simpler execution model
- Easier debugging
- Predictable workflow behavior
- Avoids concurrency issues

---

#### Tradeoffs

- Longer overall execution time
- Reduced throughput
- Poor resource utilization for independent tasks

---

#### Data Architect Perspective

The key question is:

> "Do I value simplicity and predictability more than parallelism?"

Single Runner chooses:

```text
Reliability
     over
Parallelism
```

It is often the preferred option when:
- Data correctness is critical
- Tasks have strong dependencies
- Concurrency introduces significant risk

---

#### Single Runner vs Concurrent Runner

| Single Runner | Concurrent Runner |
|--------------|------------------|
| Sequential execution | Parallel execution |
| Simpler orchestration | More complex orchestration |
| Lower throughput | Higher throughput |
| Easier debugging | Harder debugging |
| Lower concurrency risk | Higher concurrency risk |

---

#### Real-World Example

```text
Validate Data
      ↓
Transform Data
      ↓
Publish Data
```

Each step waits for the previous one to finish before starting.

---

#### Key Takeaway

**Single Runner executes workflow tasks sequentially through a single orchestration path, prioritizing simplicity, predictability, and safety over maximum throughput.**



### Concurrent Runner Pattern

#### Category
**Organizational Pattern**

#### Architectural Importance
**Medium-High**

#### Technical Complexity
**Medium**

#### Typical Stakeholders
- Data Architects
- Data Engineering Teams
- Platform Teams
- Workflow Owners

---

#### Problem

A workflow contains multiple tasks that are independent of one another, but a sequential execution model forces them to wait unnecessarily.

Example:

```text
Task A
   ↓
Task B
   ↓
Task C
```

Even though Task B and Task C have no dependency between them, they are executed one after another, increasing overall processing time and reducing resource utilization.

---

#### Solution

Allow independent tasks to execute concurrently instead of forcing sequential execution.

Instead of:

```text
A
↓
B
↓
C
↓
D
```

Use:

```text
      A
     / \
    B   C
     \ /
      D
```

Tasks B and C execute simultaneously and only synchronize when required by downstream dependencies.

---

#### Key Benefits

##### Reduced Execution Time

Independent tasks run in parallel, decreasing overall workflow duration.

##### Better Resource Utilization

Available compute resources are used more efficiently.

##### Higher Throughput

More work can be completed within the same time window.

##### Removal of Artificial Dependencies

Tasks only wait for dependencies that are truly required.

---

#### Tradeoffs

##### Shared Resource Conflicts

Concurrent tasks may attempt to access:

- The same files
- The same tables
- The same APIs
- The same storage locations

which can introduce race conditions and contention.

##### Increased Operational Complexity

Parallel execution is harder to:

- Debug
- Monitor
- Troubleshoot

than sequential execution.

##### Resource Contention

Multiple concurrent jobs may compete for:

- CPU
- Memory
- Executors
- Network bandwidth

leading to reduced performance.

##### More Complex Failure Handling

Failures become harder to reason about when multiple tasks execute simultaneously.

---

#### Data Architect Perspective

The key architectural question is:

> "Which dependencies are truly required, and which ones exist only because of historical implementation choices?"

Concurrent Runner encourages architects to identify and remove unnecessary workflow dependencies.

The pattern optimizes for:

```text
Performance
Throughput
Resource Utilization
```

while accepting increased coordination complexity.

---

#### Concurrent Runner vs Single Runner

| Concurrent Runner | Single Runner |
|------------------|--------------|
| Parallel execution | Sequential execution |
| Higher throughput | Lower throughput |
| Better resource utilization | Simpler execution model |
| Faster completion time | Easier troubleshooting |
| More coordination required | More predictable behavior |

---

#### Relationship to Fan-Out and Fan-In

Concurrent Runner often appears together with Fan-Out and Fan-In patterns.

Example:

```text
       A
      / \
     B   C
      \ /
       D
```

- Fan-Out at **A**
- Fan-In at **D**
- Concurrent Runner when **B** and **C** execute simultaneously

The patterns describe different aspects of the same workflow graph.

---

#### Real-World Example

A customer dataset is published daily.

```text
Customer Data
      │
      ├─ Fraud Detection
      ├─ Customer 360
      ├─ Marketing Analytics
      └─ Reporting
```

Since these processes are independent, they execute concurrently instead of waiting for one another, reducing overall processing time.

---

#### Key Takeaway

**Concurrent Runner allows independent workflow tasks to execute simultaneously, improving throughput and reducing execution time by removing unnecessary dependencies while introducing additional coordination and resource management challenges.**


# Ch 7 Data Security Design Patterns

## Data Removal

### Vertical Partitioner Pattern (Security)

#### Category
**Security Pattern**

#### Architectural Importance
**High**

#### Technical Complexity
**Medium**

#### Typical Stakeholders
- Data Architects
- Data Engineers
- Security Engineers
- Data Governance Teams
- Compliance Teams (GDPR/CCPA)

---

#### Problem

Privacy regulations such as **GDPR** and **CCPA** require organizations to remove a user's personal data upon request.

In many datasets, immutable and personally identifiable information (PII)—such as date of birth, personal ID, or IP address—is duplicated across every event or transaction.

Deleting these repeated values from every record is computationally expensive and operationally complex.

---

#### Solution

Split each record **vertically** by grouping related columns into separate storage locations.

Typically:

- **Mutable, event-specific attributes** remain in one dataset.
- **Immutable and PII attributes** are stored separately.
- A shared identifier (for example, `user_id` or `visit_id`) links the split datasets together when required.

Unlike **Horizontal Partitioning**, which moves entire rows based on a partition key, **Vertical Partitioning** separates columns based on their characteristics and purpose.

The split can be implemented using simple column projections (for example, `SELECT` statements) during ingestion.

---

#### Key Benefits

##### Cheaper Data Removal

PII is stored only once instead of being repeated across every event, significantly reducing the amount of data that must be deleted.

##### Lower Storage Overhead

Immutable attributes are no longer duplicated in every record.

##### Flexible Data Governance

Different portions of the same logical record can have:

- Different retention periods
- Different access permissions
- Different storage technologies

##### Better Security

Sensitive information is isolated from operational event data, making it easier to protect and govern.

---

#### Tradeoffs

##### Slower Reads

Consumers must reconstruct complete records by joining the split datasets.

##### Increased Query Complexity

Developers need to understand where each attribute is stored.

The author suggests mitigating this with views (for example, using the **Dataset Materializer** pattern), data catalogs, or clear lineage documentation.

##### More Complex Producers

Instead of writing one record, ingestion pipelines must split rows and perform multiple writes.

##### Polyglot Persistence Complexity

If different parts of a record are stored in different technologies (for example, relational databases, lakehouses, or search engines), deletion workflows become more complex because every storage system must participate.

##### Raw Data Considerations

If an undivided raw dataset is retained for backfilling or auditing, additional deletion logic is still required because the Vertical Partitioner only applies after the first transformation step.

---

#### Data Architect Perspective

The key architectural question is:

> **"Can sensitive and immutable attributes have a different lifecycle than operational event data?"**

If the answer is **yes**, Vertical Partitioner allows each group of attributes to be managed independently.

This enables:

- Cheaper GDPR/CCPA compliance
- Different retention policies
- Different security policies
- Storage optimization
- Technology specialization

The pattern is less about partitioning itself and more about **designing data storage around governance requirements**.

---

#### Vertical Partitioner vs Horizontal Partitioner

| Vertical Partitioner | Horizontal Partitioner |
|----------------------|------------------------|
| Splits columns | Splits rows |
| Attribute-based partitioning | Key-based partitioning (commonly date) |
| Optimizes security and governance | Optimizes storage organization and processing |
| Requires joins to reconstruct records | Entire rows remain together |
| Best suited for PII isolation | Best suited for incremental processing |

---

#### Real-World Example

A website records customer visits.

Instead of storing:

```text
visit_id | user_id | DOB | IP | page | timestamp
```

every time a user visits,

store:

**User Dataset**

```text
user_id | DOB | IP
```

and

**Visit Dataset**

```text
visit_id | user_id | page | timestamp
```

When a customer requests deletion under GDPR, only the user dataset needs to remove the PII record, rather than scanning every visit containing duplicated personal information.

---

#### Key Takeaway

**Vertical Partitioner separates immutable and sensitive attributes from operational data so they can be managed independently, making GDPR/CCPA data removal cheaper while enabling finer control over retention, security, and storage strategies.**


### In-Place Overwriter Pattern

#### Category
**Security Pattern**

#### Architectural Importance
**High**

#### Technical Complexity
**Low-Medium**

#### Typical Stakeholders
- Data Architects
- Data Engineers
- Compliance Teams
- Data Governance Teams

---

#### Problem

Legacy systems often store PII together with operational data without any prior organization strategy.

When regulations such as **GDPR** or **CCPA** require personal data removal, redesigning the storage layout (for example, using Vertical Partitioner) may be too expensive or impractical.

A deletion mechanism is therefore needed without restructuring the entire platform.

---

#### Solution

Delete personal data directly from the existing storage by filtering the affected records and overwriting the dataset.

Depending on the storage technology, this may involve:

- Executing a native `DELETE` statement.
- Reading the dataset, filtering out the deleted entities, and rewriting the cleaned dataset.
- Using **Deletion Vectors**, where deleted rows are tracked separately and filtered during reads instead of immediately rewriting data.

When the storage system does not support transactional overwrites (such as raw JSON or CSV files), write the filtered dataset to a **staging area** first and only promote it to production after successful completion.

If the storage supports **time travel**, additional cleanup operations (for example, vacuum or compaction) may be required to permanently remove deleted data.

---

#### Key Benefits

##### Works with Existing Systems

Can be implemented without redesigning the data model.

##### Broad Compatibility

Applicable to a wide range of storage technologies, including legacy systems.

##### Regulatory Compliance

Provides a practical way to satisfy GDPR/CCPA deletion requests even when the data was not originally designed for easy removal.

##### Safer Deployment

Using a staging area prevents exposing partially overwritten datasets in case of failures.

---

#### Tradeoffs

##### High I/O Overhead

Large portions of the dataset may need to be read and rewritten.

##### Higher Cost

Much more computationally expensive than the Vertical Partitioner because every occurrence of the user's data must be processed.

##### Time Travel Considerations

Older table versions may still retain deleted data until cleanup operations are performed.

##### Longer Processing Time

Large datasets make deletion jobs slower, especially when handling requests individually.

##### Additional Operational Complexity

Staging areas and promotion workflows are required for storage systems without transactional guarantees.

---

#### Data Architect Perspective

The key architectural question is:

> **"Can the storage layout be redesigned, or must we work within an existing system?"**

If redesign is impossible, the In-Place Overwriter becomes the practical solution despite its higher operational cost.

This pattern prioritizes **compatibility and universality** over performance.

---

#### In-Place Overwriter vs Vertical Partitioner

| In-Place Overwriter | Vertical Partitioner |
|---------------------|----------------------|
| Reactive solution | Proactive solution |
| Works with existing storage | Requires storage redesign |
| Deletes every occurrence of PII | Deletes only centralized PII records |
| Higher I/O and compute cost | Lower deletion cost |
| Easier to adopt | Better long-term architecture |

---

#### Real-World Example

A legacy data lake stores customer activity in raw JSON files.

When a GDPR deletion request arrives:

1. Read the existing dataset.
2. Filter out all records belonging to the requested user.
3. Write the cleaned dataset to a staging location.
4. After successful completion, replace the production dataset with the staged version.

This avoids exposing partially updated data while satisfying the deletion request.

---

#### Key Takeaway

**In-Place Overwriter removes personal data directly from existing datasets without changing the storage design, making it the practical choice for legacy systems at the cost of significantly higher I/O, compute, and operational complexity.**


## Access Control 

### Fine-Grained Accessor for Tables Pattern

#### Category
**Security Pattern**

#### Architectural Importance
**High**

#### Technical Complexity
**Low**

#### Typical Stakeholders
- Data Architects
- Data Engineers
- Security Engineers
- Data Governance Teams
- Platform Administrators

---

#### Problem

Different users or applications require different levels of access to the same dataset.

Traditional table-level permissions are often too coarse because authorized users may still need restrictions on:

- Specific columns (PII)
- Specific rows (department, region, ownership)
- Sensitive values (IP addresses, salaries, SSNs)

A more granular authorization mechanism is required without duplicating datasets.

---

#### Solution

Leverage the native fine-grained access control capabilities provided by modern databases, data warehouses, and lakehouses.

Typical implementations include:

##### Column-Level Security

Restrict access to selected columns.

Example:

```sql
GRANT SELECT(col_A, col_B)
ON my_table
TO analyst_user;
```

Only the authorized columns are visible to the user.

---

##### Column Masking

Users can query the column, but unauthorized users see masked values instead of the original data.

Example:

```text
Engineer:
IP = 192.168.10.25

Analyst:
IP = ****
```

---

##### Row-Level Security

Restrict which rows a user can access by dynamically applying filtering conditions.

Example:

```text
Sales Manager (US)
        ↓
Only US customer records

Sales Manager (EU)
        ↓
Only EU customer records
```

Modern platforms automatically apply these filters during query execution.

---

#### Key Benefits

##### Centralized Security

One physical dataset can securely serve multiple users with different authorization levels.

##### Reduced Data Duplication

Avoids creating multiple copies of the same dataset for different user groups.

##### Easier Governance

Security policies are managed centrally instead of being embedded in application code.

##### Native Platform Support

Most modern platforms provide built-in implementations, including:

- Databricks Unity Catalog
- Snowflake
- BigQuery
- PostgreSQL
- Amazon Redshift

---

#### Tradeoffs

##### Limited Row-Level Context

Row-level policies typically rely on session information such as:

- User
- Group
- IP Address

Complex authorization logic may require additional implementation.

##### Complex Data Types

Nested or complex columns may require flattening before column-level policies can be applied.

##### Query Overhead

Row filters and masking functions may introduce additional query latency because extra logic is evaluated during query execution.

##### Materialization Tradeoff

To improve performance, organizations may create dedicated views or materialized datasets for specific user groups, trading query performance for additional storage and governance effort.

---

#### Data Architect Perspective

The key architectural question is:

> **"Should access restrictions be enforced by duplicating data, or by dynamically controlling access to a single source of truth?"**

The Fine-Grained Accessor for Tables pattern chooses:

```text
One Dataset
        +
Dynamic Authorization
```

instead of maintaining multiple physical copies of the same data.

This improves governance, reduces duplication, and simplifies long-term maintenance.

---

#### Fine-Grained Access vs Table-Level Permissions

| Fine-Grained Access | Traditional Table Permissions |
|---------------------|-------------------------------|
| Controls rows and columns | Controls entire tables |
| One dataset serves many users | Often requires separate datasets |
| Dynamic authorization | Coarse-grained authorization |
| Better governance | Simpler but less flexible |
| Native support in modern lakehouses | Available in virtually all databases |

---

#### Real-World Example

A `customers` table contains:

```text
customer_id
name
email
salary
country
```

Different users receive different views of the same table:

- **Finance Team** – Full access.
- **Marketing Team** – Cannot view salary.
- **Regional Managers** – Can only view customers from their assigned country.

The table remains physically unchanged while access policies dynamically determine what each user can see.

---

#### Key Takeaway

**Fine-Grained Accessor for Tables uses native database and lakehouse capabilities to enforce row-level, column-level, and masking policies, allowing multiple users to securely share a single dataset without creating duplicate copies or embedding authorization logic in application code.**








