# GenSports
**Functional Specification Document**

| Field | Value |
|-------|-------|
| Version | 1.0 |
| Status | Active |
| Created | on December 05, 2025 at 11:39 AM |
| Updated | on December 05, 2025 at 11:39 AM |

---

## Actors & Personas

### 1. Venues Administrators

- **Role:** Primary User
- **Description:** Owner or operator of the facility
- **Responsibilities:** In charge of the operation, security, and maintenance of the facilities

#### Personas

**Pello, the Multi-Sport Facility Manager** - *Sports Complex Operations Manager*

- **Jobs to be Done:** Schedule and coordinate bookings across multiple courts/fields, manage facility maintenance and equipment inventory, oversee staff scheduling and assignments, process payments and memberships, communicate with leagues and individual renters, handle last-minute cancellations and rebookings
- **Pain Points:** Juggling phone calls, texts, and emails for booking requests while on-site managing operations; double-bookings and scheduling conflicts from manual calendar management; lost revenue from unutilized time slots and no-shows; difficulty tracking which teams have paid and which invoices are outstanding; spending evenings and weekends manually creating schedules instead of focusing on facility improvements
- **Desired Outcomes:** Automated booking system that runs 24/7 without manual intervention, real-time visibility of all facility usage and availability, reduced administrative time spent on scheduling and payments, maximized facility utilization and revenue, ability to manage operations from mobile device while on the facility floor, professional communication that enhances venue reputation

### 2. Government Comptroller

- **Role:** Decision Maker
- **Description:** Accounting and auditing responsible executive for the government
- **Responsibilities:** Person responsible for the financial stability of the government including its sports programs

#### Personas

**Jessica The Regional Comptroller** - *Regional Sports Authority Comptroller*

- **Jobs to be Done:** Oversee financial compliance and audit trails for public sports facilities and programs, approve budget allocations for recreational infrastructure, ensure taxpayer funds are properly accounted for across multiple municipal sports initiatives, and prepare financial reports for oversight committees
- **Pain Points:** Fragmented financial data across multiple departments and facilities, manual reconciliation of facility revenues and operating costs, pressure to demonstrate fiscal responsibility and ROI on public sports investments, complex compliance requirements with limited staff resources, difficulty tracking utilization metrics tied to financial performance
- **Desired Outcomes:** Automated consolidated financial reporting across all facilities, real-time visibility into budget vs. actual spending, clear audit trails that satisfy government accountability standards, data-driven insights that justify sports program funding to stakeholders, streamlined month-end and year-end closing processes

## Capabilities & Features

### 1. Inventory of Government Sports Venues

- **Priority:** Must Have
- **Actors:** Government Comptroller
- **Description:** List of all government sports facilities

#### Features

- **Geographic Visualization of Venues**: View venues in a map
- **Venue Description**: View venue specific information when clicking on the map

### 2. For each venue, list of sports played at the facilities

- **Priority:** Should Have
- **Actors:** Government Comptroller
- **Description:** Visualize and account for sports performed throught the goverment's jurisdiction

#### Features

- **Comprehensive List of Sports Available at Government Venues**: Visual representation of sports performed in the jurisdiction
- **Per Sport Type List of Government Venues**: Illustration of venues per sports

## User Stories & Scenarios

### Inventory of Government Sports Venues

#### Geographic Visualization of Venues

##### As a Government Comptroller, I want to view all government sports venues so that I can account for all the government assets

**Priority:** Must Have | **Status:** draft

**Acceptance Criteria:**

- [ ] For each venue, breakdown of buildings and fields

**Scenarios:**

**Scenario: User succesfully sees the log of all government sports venues**

```gherkin
Given that I am on the admin portal page
And that I am an accountant
When I open the page
Then a map of venues is displayed
```

**Scenario: No venues are displayed**

```gherkin
Given that I am on the admin portal page
And that I am an accountant
When I open the page
Then no venues are displayed
```

---

