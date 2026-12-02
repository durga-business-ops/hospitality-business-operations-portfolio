# Current-State Process Map
## Project 1: Café Operations Improvement

### 1. Purpose

The purpose of this process map is to document the proposed existing customer service workflow in the simulated café, from customer arrival to payment and departure.

The map provides a visual understanding of the activities, responsibilities and possible delay points across the service process.

It will help identify operational bottlenecks and areas requiring further investigation before recommending improvements.

### 2. Process Scope

**Process start:** Customer arrives at the café.

**Process end:** Customer completes payment and leaves the café.

**Departments involved:**
- Service team
- Kitchen team
- Cashier
- Shift supervisor

### 3. Current-State Workflow

The following diagram represents an illustrative workflow based on the simulated café scenario. It is a preliminary process model, not a verified observation of an actual café.

```mermaid
flowchart TD
    A([Customer arrives]) --> B[Service staff welcomes customer]
    B --> C{Table available?}
    C -->|Yes| D[Customer is seated]
    C -->|No| E[Customer waits for a table]
    E --> F[Table is cleared]
    F --> D
    D --> G[Menu provided]
    G --> H[Customer decides order]
    H --> I[Service staff records order]
    I --> J[Order sent to kitchen]
    J --> K[Kitchen receives and prepares order]
    K --> L{Order ready?}
    L -->|No| M[Preparation delay]
    M --> K
    L -->|Yes| N[Service staff delivers order]
    N --> O[Customer consumes food]
    O --> P[Customer requests bill]
    P --> Q[Cashier prepares bill]
    Q --> R[Customer makes payment]
    R --> S[Payment recorded]
    S --> T([Customer leaves])
```

### 4. Process Activities and Responsibilities

| Step | Activity | Responsible Team | Possible Operational Issue |
|---|---|---|---|
| 1 | Welcome customer | Service staff | Delayed acknowledgement |
| 2 | Check table availability | Service staff | Unclear table status |
| 3 | Seat customer | Service staff | Delay in table clearing |
| 4 | Provide menu | Service staff | Delay in taking orders |
| 5 | Record customer order | Service staff | Incorrect or delayed order entry |
| 6 | Send order to kitchen | Service staff | Communication gap |
| 7 | Prepare food | Kitchen staff | Preparation bottleneck |
| 8 | Deliver food | Service staff | Delay in food running |
| 9 | Prepare bill | Cashier | Billing queue |
| 10 | Process payment | Cashier | Payment system interruption |

### 5. Potential Bottlenecks to Investigate

The following are hypotheses that require evidence before they can be confirmed.

**A. Seating delays**
- Tables may not be cleared promptly.
- Staff may not have clear responsibility for table readiness.
- Customer waiting time may increase during peak periods.

**B. Order-taking delays**
- Service staff may be handling several tables simultaneously.
- Customer orders may not be communicated promptly to the kitchen.

**C. Kitchen preparation delays**
- Food preparation may take longer during busy periods.
- Workload may not be distributed evenly.
- Ingredients may be unavailable when required.

**D. Food delivery delays**
- Kitchen and service teams may lack a clear order handover process.
- Completed orders may remain waiting for collection.

**E. Billing delays**
- Cashier workload may increase during peak periods.
- Payment processing or bill preparation may take longer than expected.

### 6. Data Required to Validate the Process

To confirm where delays occur, the consultant would recommend collecting:

| Data Point | Measurement Method | Purpose |
|---|---|---|
| Customer arrival time | Observation or timestamp | Understand initial waiting |
| Seating time | Observation or timestamp | Measure seating delay |
| Order placement time | POS record or observation | Measure order-taking time |
| Kitchen order receipt | Kitchen timestamp | Identify order handover delay |
| Food-ready time | Kitchen timestamp | Measure preparation time |
| Food delivery time | Observation | Identify delivery delay |
| Bill request time | POS or observation | Understand billing wait |
| Payment completion time | POS record | Measure payment processing time |

### 7. Analysis Approach

The consultant would compare the time recorded at each stage to identify where the greatest delays occur.

For example, if the total customer waiting time is high, the investigation should establish whether the main delay occurs during seating, order-taking, food preparation, food delivery or billing.

No single cause should be confirmed without supporting operational evidence.

### 8. Expected Deliverable

A documented customer service workflow that:

- Shows the sequence of customer-facing activities.
- Identifies the teams involved at each stage.
- Highlights potential operational bottlenecks.
- Establishes the data required for further analysis.
- Provides a baseline for developing a future-state process map.

### 9. Project Status

Preliminary current-state process model prepared. The workflow and potential bottlenecks are illustrative assumptions for the simulated café scenario and require validation before being treated as actual findings.

---

### Disclaimer

This project is a simulated hospitality business operations case study developed for professional learning and portfolio demonstration. The café scenario, business information and proposed workflow are fictional. No real stakeholder interviews, client findings or implemented business improvements are claimed.
