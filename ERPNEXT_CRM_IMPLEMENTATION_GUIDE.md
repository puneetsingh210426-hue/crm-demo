# Professional ERPNext CRM Implementation Guide
## Portfolio-Ready Setup | 1-2 Day Timeline

---

## EXECUTIVE SUMMARY
This guide builds a complete CRM system covering Lead Management → Sales Pipeline → Invoicing with GPS field integration, custom workflows, and enterprise-level reporting.

**Total Implementation Time:** 6-8 hours (Day 1: Setup + Data, Day 2: Polish + Screenshots)

---

## SECTION 1: PRE-IMPLEMENTATION CHECKLIST

### 1.1 Verify ERPNext Version
- Login to your ERPNext instance
- **Help → About** to confirm v14+ (recommended v15+)
- Ensure developer mode is ON: **Developer Console → Check "Set User Defaults" is visible**

### 1.2 Backup & Sandbox
- Take full backup before modifications
- Create test user accounts (don't modify `Administrator`)
- Document all changes for rollback

---

## SECTION 2: MODULE CONFIGURATION

### 2.1 Enable Required Modules
**Path:** Setup → Modules

1. **Check these modules are ENABLED:**
   - ✅ CRM
   - ✅ Selling
   - ✅ Accounts
   - ✅ Utilities
   - ✅ HR (for employee performance tracking)

2. **Disable unnecessary modules** (clean dashboard):
   - ❌ Manufacturing
   - ❌ Stock/Inventory (unless needed)
   - ❌ Buying
   - ❌ Quality Management

### 2.2 Module Permissions
**Path:** Setup → User and Permissions → Role Profile

- Create Role Profile: `CRM Manager`
  - Enable: CRM, Selling, Accounts read/write
  - Disable: Manufacturing, Stock

---

## SECTION 3: ROLES & PERMISSIONS STRUCTURE

### 3.1 Create Three Core Roles
**Path:** Setup → User and Permissions → Role

#### Role 1: CRM Admin
| DocType | Read | Write | Submit | Amend |
|---------|------|-------|--------|-------|
| Lead | ✅ | ✅ | ✅ | ✅ |
| Opportunity | ✅ | ✅ | ✅ | ✅ |
| Quotation | ✅ | ✅ | ✅ | ✅ |
| Sales Invoice | ✅ | ✅ | ✅ | ✅ |
| Payment Entry | ✅ | ✅ | ✅ | ✅ |
| Customer | ✅ | ✅ | ✅ | ✅ |
| Setup access | ✅ | ✅ | ✅ | ✅ |

**Steps:**
1. Setup → Role
2. Create new role: `CRM Admin`
3. Grant permissions for all CRM doctypes
4. Save

#### Role 2: Sales Executive
| DocType | Read | Write | Submit |
|---------|------|-------|--------|
| Lead | ✅ | ✅ | ✅ |
| Opportunity | ✅ | ✅ | ✅ |
| Quotation | ✅ | ✅ | ❌ |
| Sales Invoice | ✅ | ❌ | ❌ |
| Customer | ✅ | ✅ | ❌ |

**Steps:**
1. Create role: `Sales Executive`
2. Restrict: Can submit Quotations only after CRM Admin approval
3. Cannot create Invoices directly

#### Role 3: Accounts Manager
| DocType | Read | Write | Submit |
|---------|------|-------|--------|
| Sales Invoice | ✅ | ✅ | ✅ |
| Payment Entry | ✅ | ✅ | ✅ |
| Lead | ✅ | ❌ | ❌ |
| Opportunity | ✅ | ❌ | ❌ |

### 3.2 Assign Users to Roles
**Path:** Setup → User and Permissions → User

1. **Administrator** → CRM Admin + System Manager
2. **Sales Rep 1** → Sales Executive
3. **Sales Rep 2** → Sales Executive
4. **Finance User** → Accounts Manager

---

## SECTION 4: CUSTOM FIELDS CONFIGURATION

### 4.1 Add GPS Fields to Lead
**Path:** CRM → Lead → Customize Form

**Add these custom fields:**

#### Field 1: GPS Latitude
- **Label:** GPS Latitude
- **Field Type:** Float
- **Read Only:** Yes (system updates via browser)
- **Precision:** 8
- **Section:** Location Details

#### Field 2: GPS Longitude
- **Label:** GPS Longitude
- **Field Type:** Float
- **Read Only:** Yes
- **Precision:** 8
- **Section:** Location Details

#### Field 3: Visit Timestamp
- **Label:** Last Visit Time
- **Field Type:** Datetime
- **Read Only:** Yes
- **Section:** Location Details

#### Field 4: Follow-up Date
- **Label:** Next Follow-up Date
- **Field Type:** Date
- **Required:** No
- **Section:** Follow-up Details

#### Field 5: Visit Count
- **Label:** Visit Count
- **Field Type:** Int
- **Read Only:** Yes (auto-increment)
- **Section:** Location Details

#### Field 6: Lead Source Classification
- **Label:** Lead Category
- **Field Type:** Select
- **Options:** 
  ```
  Cold Lead
  Warm Lead
  Hot Lead
  Existing Lead
  Referral
  ```
- **Section:** Classification

### 4.2 Save Custom Fields
1. Click **Save** at top
2. Go back to Lead form
3. **Customize Form** → Fields tab should show all 6 new fields

### 4.3 Repeat for Opportunity
**Path:** CRM → Opportunity → Customize Form

Add these fields:
- GPS Latitude (Float)
- GPS Longitude (Float)
- Visit Timestamp (Datetime)
- Expected Close Date (Date)
- Opportunity Source (Select: Direct, Referral, Website, Event)

---

## SECTION 5: WORKFLOW CONFIGURATION

### 5.1 Lead Workflow Design
**Path:** Workflow → New

**Workflow Name:** Lead Lifecycle Workflow

#### States to Create:
1. **New Lead** (State 1)
2. **Contacted** (State 2)
3. **Qualified** (State 3)
4. **Lost** (State 4)
5. **Converted to Opportunity** (State 5)

#### Transitions:
- New Lead → Contacted (On button click: "Mark Contacted")
- Contacted → Qualified (On button click: "Qualify Lead")
- Contacted → Lost (On button click: "Mark Lost")
- Qualified → Converted to Opportunity (On button click: "Create Opportunity")
- Lost → New Lead (On button click: "Reopen")

**Document Type:** Lead
**Is Active:** Yes

### 5.2 Opportunity Workflow Design
**Workflow Name:** Opportunity-to-Invoice Workflow

#### States:
1. **New Opportunity**
2. **Under Discussion**
3. **Quotation Sent**
4. **Won**
5. **Lost**
6. **Invoiced**

#### Transitions:
- New → Under Discussion (Automatic after creation)
- Under Discussion → Quotation Sent → Won → Invoiced
- Won → Lost (Reconsideration)

**Documentation:** Each transition should show date-time stamp

---

## SECTION 6: BUSINESS PROCESS WORKFLOW (Optional Polish)
**Path:** Customize Form → CRM → Lead → Process Field

Set process field as: `status`
Order: New → Contacted → Qualified → Converted to Opportunity

This displays visual pipeline in list view.

---

## SECTION 7: GPS CHECK-IN IMPLEMENTATION (Browser Geolocation)

### 7.1 Create Custom Button Script
**Path:** CRM → Lead → Customize Form → Custom Scripts

Add this JavaScript:

```javascript
frappe.ui.form.on("Lead", {
    refresh(frm) {
        // Add GPS Check-in Button
        frm.add_custom_button(__("📍 Check-in GPS Location"), function() {
            if (navigator.geolocation) {
                frappe.call({
                    method: "frappe.client.set_value",
                    args: {
                        doctype: "Lead",
                        name: frm.doc.name,
                        fieldname: {
                            gps_latitude: "Calculating...",
                            gps_longitude: "Calculating..."
                        }
                    }
                });

                navigator.geolocation.getCurrentPosition(
                    function(position) {
                        let lat = parseFloat(position.coords.latitude).toFixed(8);
                        let lon = parseFloat(position.coords.longitude).toFixed(8);
                        let timestamp = frappe.datetime.now_datetime();

                        frappe.call({
                            method: "frappe.client.set_value",
                            args: {
                                doctype: "Lead",
                                name: frm.doc.name,
                                fieldname: {
                                    gps_latitude: lat,
                                    gps_longitude: lon,
                                    visit_timestamp: timestamp
                                }
                            },
                            callback: function(r) {
                                frm.reload_doc();
                                frappe.msgprint({
                                    title: __("Location Saved"),
                                    indicator: "green",
                                    message: `Latitude: ${lat}<br/>Longitude: ${lon}<br/>Time: ${timestamp}`
                                });
                            }
                        });
                    },
                    function(error) {
                        frappe.msgprint({
                            title: __("Error"),
                            indicator: "red",
                            message: "Please enable location access for your browser"
                        });
                    }
                );
            } else {
                frappe.msgprint("Geolocation not supported by your browser");
            }
        }, "🎯 Sales Actions");

        // Auto-increment Visit Count
        frm.add_custom_button(__("Mark Visit"), function() {
            let current_count = frm.doc.visit_count || 0;
            frm.set_value("visit_count", current_count + 1);
            frm.set_value("visit_timestamp", frappe.datetime.now_datetime());
        }, "🎯 Sales Actions");
    }
});
```

### 7.2 Copy same script to Opportunity
**Path:** CRM → Opportunity → Customize Form → Custom Scripts

---

## SECTION 8: REPORTS CONFIGURATION

### 8.1 Lead Conversion Report
**Path:** CRM → Reports → New

**Report Name:** Lead Conversion Funnel
**Report Type:** Script Report

**SQL/Python Script:**
```python
# Lead Conversion Analysis
def execute(filters=None):
    columns = [
        {"label": "Lead Name", "fieldname": "name", "fieldtype": "Link", "options": "Lead"},
        {"label": "Lead Source", "fieldname": "source", "fieldtype": "Data"},
        {"label": "Status", "fieldname": "status", "fieldtype": "Data"},
        {"label": "Opportunities Created", "fieldname": "opps", "fieldtype": "Int"},
        {"label": "Quotations Sent", "fieldname": "quotes", "fieldtype": "Int"},
        {"label": "Conversion Rate %", "fieldname": "conversion", "fieldtype": "Percent"},
        {"label": "Created Date", "fieldname": "created", "fieldtype": "Date"}
    ]
    
    data = frappe.db.get_list("Lead", 
        fields=["name", "source", "status", "creation"],
        order_by="creation desc"
    )
    
    return columns, data
```

### 8.2 Sales Performance Report
**Path:** Selling → Sales Pipeline (Built-in)

Configure:
- Filter by: Sales Group, Territory, Due Date
- Show: Lead Status, Conversion Metrics
- Export to Excel enabled

### 8.3 Employee Performance Metrics
**Path:** Setup → Report → New

**Report Name:** Sales Team Performance Dashboard

**Metrics to include:**
- No. of Leads assigned
- No. of Leads converted
- No. of Quotations sent
- No. of Invoices generated
- Total Sales Value
- Conversion Rate
- Avg. Time to Close

### 8.4 Dashboard Reports
**Path:** Selling → Dashboard → Customize

Add cards for:
1. **Leads This Month**
2. **Quotations Pending**
3. **Invoices Pending Payment**
4. **Revenue (YTD)**
5. **Top Performers**

---

## SECTION 9: DEMO DATA STRUCTURE

### 9.1 Organization Setup

#### Create Company (if not exists)
**Path:** Setup → Company → New

**Company Details:**
- **Company Name:** Elite Solutions Inc.
- **Abbr:** ESI
- **Logo:** Upload professional logo
- **Fiscal Year:** 2025 / 2026
- **Currency:** USD
- **Country:** United States

### 9.2 Create Demo Users (5 total)
**Path:** Setup → User → New

```
1. Admin User
   Email: admin@elitesolutions.com
   Role: Administrator, CRM Admin
   Status: Active

2. Sarah Johnson (Sales Lead)
   Email: sarah@elitesolutions.com
   Role: Sales Executive, CRM Admin
   Status: Active

3. Mike Chen (Sales Rep)
   Email: mike@elitesolutions.com
   Role: Sales Executive
   Status: Active

4. Lisa Wong (Sales Rep)
   Email: lisa@elitesolutions.com
   Role: Sales Executive
   Status: Active

5. Rajesh Patel (Finance)
   Email: rajesh@elitesolutions.com
   Role: Accounts Manager
   Status: Active
```

### 9.3 Create Sales Territory
**Path:** Selling → Sales Territory → New

```
Territories:
- North America
  - Northeast
  - Midwest
  - South
  - West
- Europe
  - UK
  - EU
```

### 9.4 Create Sales Person Records
**Path:** Selling → Sales Person → New

```
1. Sales Person: Sarah Johnson
   Employee Name: Sarah Johnson
   Territory: Northeast
   Sales Person Name: sarah-johnson

2. Sales Person: Mike Chen
   Employee Name: Mike Chen
   Territory: Midwest
   Sales Person Name: mike-chen

3. Sales Person: Lisa Wong
   Employee Name: Lisa Wong
   Territory: West
   Sales Person Name: lisa-wong
```

### 9.5 Demo Leads (25 leads recommended)
**Path:** CRM → Lead → New

**Create mix of leads with these details:**

**5 Hot Leads (Ready to Convert):**
```
1. Acme Corporation
   Contact: John Smith | john@acme.com
   Source: Direct
   Category: Hot Lead
   Company Size: 1000+ (vs. Employee)
   Rating: ⭐⭐⭐⭐⭐
   Next Follow-up: Tomorrow
   
2. Tech Dynamics Inc
   Contact: Jane Doe | jane@techdyn.com
   Source: Referral
   Category: Hot Lead
   Company Size: 500-999
   Rating: ⭐⭐⭐⭐⭐
   Next Follow-up: Tomorrow

[3-5] ... Additional hot leads with similar structure
```

**10 Warm Leads (In Discussion):**
```
1. Global Industries Ltd
   Contact: Robert Wilson | robert@globalind.com
   Source: Website
   Category: Warm Lead
   Company Size: 100-499
   Rating: ⭐⭐⭐⭐
   Next Follow-up: 3 days from now

[2-10] ... Additional warm leads
```

**10 Cold Leads (Early Stage):**
```
1. StartUp Ventures
   Contact: Emily Brown | emily@startup.com
   Source: Event
   Category: Cold Lead
   Company Size: 10-49
   Rating: ⭐⭐⭐
   Next Follow-up: 1 week

[2-10] ... Additional cold leads
```

### 9.6 Create Opportunities (12 from hot leads)
**Path:** CRM → Opportunity → New

For each hot lead, create 2 opportunities:
```
Opportunity 1:
  Party Name: [From Lead]
  Expected Close Date: [2 weeks out]
  Amount: $25,000 - $150,000 (varies)
  Probability: 70-90%
  Source: Direct
  Stage: Under Discussion
  
Opportunity 2:
  Party Name: [From Lead]
  Expected Close Date: [4 weeks out]
  Amount: $50,000 - $200,000
  Probability: 40-60%
  Source: Referral
  Stage: Quotation Sent
```

### 9.7 Create Quotations (10)
**Path:** Selling → Quotation → New

```
For top 10 opportunities, create quotations:

Quotation 1 (Won):
  Customer: Acme Corporation
  Quoted To Name: John Smith
  Valid Till: 30 days
  Total Amount: $52,500
  Status: Signed
  Line Items:
    - Item 1: Consulting Services | Qty: 3 | Rate: $5,000 | Subtotal: $15,000
    - Item 2: Software License | Qty: 1 | Rate: $25,000 | Subtotal: $25,000
    - Item 3: Implementation | Qty: 1 | Rate: $12,500 | Subtotal: $12,500
    - GST/Tax: 10% = $5,250
    Total: $57,750

[2-10] ... Additional quotations with varying amounts and dates
```

### 9.8 Create Sales Invoices (7)
**Path:** Selling → Sales Invoice → New

```
From quotations marked as "Won", create invoices:

Invoice 1:
  Customer: Acme Corporation
  Date: [Date of quotation acceptance]
  Due Date: Net 30
  Amount: $57,750
  Payment Status: Partially Paid ($30,000)
  Items: [Same as quotation]

[2-7] ... Additional invoices (mix of paid, unpaid, partially paid)
```

### 9.9 Create Payment Entries (5)
**Path:** Accounts → Payment Entry → New

```
Payment 1:
  Payment Type: Receive
  Party Type: Customer
  Party: Acme Corporation
  Amount Received: $30,000
  Date: [Recent date]
  Mode of Payment: Bank Transfer
  Status: Submitted
  Against Sales Invoice: [Invoice 1]

[2-5] ... Additional payments showing various statuses
```

---

## SECTION 10: UI/UX IMPROVEMENTS (Premium Look)

### 10.1 Customize Dashboard
**Path:** Awesome Bar (Ctrl+K) → "Desk" → Customize

**Add these Dashboard Widgets:**

1. **Sales Pipeline (Numeric Card)**
   - Label: Active Opportunities
   - Value: {COUNT of open opportunities}
   - Color: Blue

2. **Revenue This Month (Numeric Card)**
   - Label: Monthly Revenue
   - Value: {SUM of invoices this month}
   - Color: Green

3. **Pending Quotations (Numeric Card)**
   - Label: Quotes Awaiting Response
   - Value: {COUNT of "quotation sent" status}
   - Color: Orange

4. **Top Sales Rep (List View Card)**
   - Show: Sales Person with highest invoice count this month

### 10.2 Configure Sidebar Shortcuts
**Path:** Setup → Customize Form → Lead

Customize sidebar to show:
- Lead Status Distribution (pie chart)
- Recent Leads Added
- Hot Leads Pending Follow-up
- Conversion Rate (KPI)

### 10.3 Setup Naming Series
**Path:** Setup → Naming Series

Configure:
```
Naming Series for Lead:
  Format: ESI-LEAD-{YYYY}-{00001}
  Example: ESI-LEAD-2026-00001

Naming Series for Opportunity:
  Format: ESI-OPP-{YYYY}-{000}
  Example: ESI-OPP-2026-001

Naming Series for Quotation:
  Format: ESI-QT-{YYYY}-{000}
  Example: ESI-QT-2026-001

Naming Series for Sales Invoice:
  Format: ESI-INV-{YYYY}-{000}
  Example: ESI-INV-2026-001
```

### 10.4 Enable Color Coding
**Path:** CRM → Lead → List View

Configure filters with colors:
- Hot Leads: 🔴 Red (#FF4444)
- Warm Leads: 🟠 Orange (#FFA500)
- Cold Leads: 🔵 Blue (#4444FF)
- Converted: ✅ Green (#44FF44)
- Lost: ⚫ Gray (#888888)

### 10.5 Add Company Brand Elements
**Path:** Setup → System Settings

```
Customize:
  - Upload company logo
  - Set brand colors (primary: #003366, secondary: #00A86B)
  - Company footer in all reports
  - Add tagline: "Professional CRM Management"
```

### 10.6 Status Badge Customization
**Path:** CRM → Lead → Customize Form

For field: `status`
Set Display Options:
- Done: Green badge
- In Progress: Blue badge
- Closed: Gray badge
- Open: Yellow badge

---

## SECTION 11: REPORT CUSTOMIZATION

### 11.1 Lead Pipeline Report
**Path:** CRM → Reports → Lead Pipeline

Configure:
- Columns: Lead Name, Status, Lead Source, Assigned To, Expected Conversion Date
- Filters: Status, Lead Source, Territory, Assigned User
- Show Summary: Count by Status

### 11.2 Sales Funnel Report
**Path:** Selling → Reports → Sales Funnel

Shows:
- Total Leads: 25
- Leads → Opportunities: 30% conversion (7-8)
- Opportunities → Quotations: 85% conversion (6-7)
- Quotations → Invoices: 70% conversion (4-5)

### 11.3 Team Performance Report
**Path:** Selling → Reports → Territory Sales

Show for each sales person:
- Leads assigned
- Opportunities created
- Quotations sent
- Invoices generated
- Total sales value
- Conversion rate

### 11.4 Monthly Revenue Summary
**Path:** Accounting → Reports → Sales Summary

Show:
- Revenue by month (last 3 months)
- Revenue by customer
- Revenue by product/service
- Outstanding invoices

---

## SECTION 12: DATABASE & PERFORMANCE SETUP

### 12.1 Enable Caching
**Path:** Setup → System Settings

```
Cache Settings:
  - Enable Cache: Yes
  - Cache Expiry: 3600 (1 hour)
  - Sync Desk: Yes
```

### 12.2 Configure Logging
**Path:** Setup → Error Log

Enable:
- Activity log for all CRM documents
- Audit trail for permissions changes
- Error tracking for custom scripts

### 12.3 Setup Email Notifications
**Path:** CRM → Lead → Customize Form → Setup → Email Alert

Create alerts:
1. **New Lead Assignment**: When Lead assigned to Sales Person
2. **Follow-up Reminder**: When Next Follow-up Date = Today
3. **Quote Expiry Warning**: When Quotation Valid Till <= 3 days
4. **Invoice Overdue Alert**: When Invoice overdue by 5 days

---

## SECTION 13: SECURITY & COMPLIANCE

### 13.1 Field-Level Security
**Path:** Setup → Customize Form → Lead

Make read-only for Sales Executive role:
- GPS Latitude
- GPS Longitude
- Visit Timestamp
(System updates these via button click)

### 13.2 Document Permissions
**Path:** Setup → User and Permissions → User Permissions

Configure:
- Sales Executive: Can only view Leads assigned to them
- Accounts Manager: Cannot edit Lead records
- Admin: Full access

### 13.3 Audit Trail
**Path:** Setup → Audit Trail

Enable for:
- Lead
- Opportunity
- Quotation
- Sales Invoice

---

## SECTION 14: ADVANCED WORKFLOWS (Optional)

### 14.1 Automatic Invoice Creation Alert
**Path:** Selling → Quotation → Customize Form → Custom Scripts

```javascript
frapia.ui.form.on("Quotation", {
    status: function(frm) {
        if (frm.doc.status === "Signed") {
            frm.add_custom_button("Create Invoice", function() {
                frappe.call({
                    method: "erpnext.selling.doctype.sales_invoice.sales_invoice.make_sales_invoice",
                    args: {doctype: "Quotation", name: frm.doc.name},
                    callback: function(r) {
                        frappe.msgprint("Invoice created successfully");
                    }
                });
            });
        }
    }
});
```

### 14.2 Auto-create Opportunity from Lead
**Path:** CRM → Lead → Customize Form → Custom Scripts

```javascript
frappe.ui.form.on("Lead", {
    status: function(frm) {
        if (frm.doc.status === "Qualified") {
            frm.add_custom_button("Convert to Opportunity", function() {
                frappe.call({
                    method: "erpnext.crm.doctype.opportunity.opportunity.make_opportunity",
                    args: {doctype: "Lead", name: frm.doc.name},
                    callback: function(r) {
                        frappe.msgprint("Opportunity created");
                        frm.reload_doc();
                    }
                });
            });
        }
    }
});
```

---

## SECTION 15: IMPLEMENTATION TIMELINE (2 Days)

### DAY 1 (6 hours)

**Hour 1-1.5: Foundation Setup**
- [ ] Enable CRM, Selling, Accounts modules
- [ ] Create 3 core roles (CRM Admin, Sales Executive, Accounts Manager)
- [ ] Create 5 demo users and assign roles

**Hour 1.5-2.5: Custom Fields & Workflows**
- [ ] Add 6 custom fields to Lead (GPS, timestamps, etc.)
- [ ] Add 5 custom fields to Opportunity
- [ ] Setup Lead lifecycle workflow (5 states)
- [ ] Setup Opportunity-to-Invoice workflow

**Hour 2.5-3.5: Company & Territory Setup**
- [ ] Create Company record (Elite Solutions Inc.)
- [ ] Configure Naming Series (ESI-LEAD, ESI-OPP, etc.)
- [ ] Create Sales Territories (5 regions)
- [ ] Create Sales Person records (3 reps)

**Hour 3.5-6: Demo Data Population**
- [ ] Create 25 demo leads (5 hot, 10 warm, 10 cold)
- [ ] Create 12 opportunities from hot leads
- [ ] Create 10 quotations from opportunities
- [ ] Create 7 sales invoices from quotations
- [ ] Create 5 payment entries

### DAY 2 (3-4 hours)

**Hour 1-1.5: UI/Customization**
- [ ] Setup dashboard widgets
- [ ] Configure color coding for lead status
- [ ] Customize sidebar shortcuts
- [ ] Add company branding (logo, colors)

**Hour 1.5-2: Reports & Email Alerts**
- [ ] Enable email notifications for key events
- [ ] Test lead conversion report
- [ ] Configure team performance report
- [ ] Setup audit trail logging

**Hour 2-2.5: GPS & Advanced Features**
- [ ] Add GPS check-in button script
- [ ] Test GPS functionality in browser
- [ ] Add visit count tracking

**Hour 2.5-4: Polishing & Screenshots**
- [ ] Test all workflows end-to-end
- [ ] Capture portfolio screenshots
- [ ] Document final configuration
- [ ] Setup backup and prepare for demo

---

## SECTION 16: PORTFOLIO SCREENSHOTS TO CAPTURE

### Critical Screenshots (12-15 total)

**1. Dashboard Overview**
   - Capture main Desk showing CRM widgets
   - Show: Active leads, revenue metrics, sales pipeline
   - Include: Company branding visible

**2. Lead List View (with color coding)**
   - Show 25 leads with hot/warm/cold color badges
   - Include: Lead status, source, assigned person
   - Show: Filter options and search

**3. Lead Detail View**
   - Show full lead record with GPS fields
   - Include: Custom fields, follow-up dates
   - Show: GPS check-in button with coordinates
   - Show: Visit history

**4. Opportunity Pipeline**
   - Show all 12 opportunities
   - Include: Expected close dates, amounts, probability
   - Show: Workflow stages (Under Discussion → Won)

**5. Opportunity Detail**
   - Show full opportunity record
   - Include: GPS fields, customer details, timeline
   - Show: Create Quotation button

**6. Quotation View**
   - Show quotation with company branding
   - Include: Line items, taxes, total amount
   - Show: Quotation number format (ESI-QT-2026-001)

**7. Sales Invoice**
   - Show professional invoice format
   - Include: Logo, company details, itemized amounts
   - Show: Payment status (Paid/Partially Paid/Pending)

**8. Payment Entry Dashboard**
   - Show all payments with status
   - Include: Customer names, amounts, dates

**9. Sales Employee Performance Report**
   - Show table with: Names, leads assigned, conversion rates
   - Include: Revenue generated per person

**10. Lead Conversion Funnel Report**
   - Show: 25 Leads → 8 Opportunities → 7 Quotations → 5 Invoices
   - Include: Conversion rate percentages

**11. Workflow Visualization**
   - Show lead workflow states (New → Contacted → Qualified → Converted)
   - Show opportunity workflow states

**12. User & Permission Administration Screen**
   - Show 5 users with their roles assigned
   - Include: Role assignments visible

**13. Territory Sales Map (Optional)**
   - Show sales by territory/region

**14. Customization Screen**
   - Show custom fields added to Lead (GPS, timestamps)

**15. Email Alert Results**
   - Show notification/alert examples sent to team

---

## SECTION 17: TECHNICAL REQUIREMENTS & TESTING

### 17.1 Browser Compatibility
Test on:
- Chrome 100+ (GPS works best)
- Firefox 95+
- Safari (if on Mac)

GPS requires:
- HTTPS connection (or localhost)
- User permission for location access
- Modern browser with Geolocation API

### 17.2 Data Validation
Before demo:
- [ ] All leads have: Name, Email, Phone, Source
- [ ] All opportunities have: Customer, Amount, Close Date
- [ ] All quotations have: Valid Till, Line Items, Total
- [ ] All invoices have: Customer, Due Date, Line Items
- [ ] All payments have: Customer, Amount, Payment Type

### 17.3 Performance Testing
- [ ] Dashboard loads in <3 seconds
- [ ] Lead list (25 records) loads in <2 seconds
- [ ] Report generation completes in <5 seconds
- [ ] GPS button responds to click within 2 seconds

---

## SECTION 18: COMMON SETUP ISSUES & FIXES

### Issue: GPS Fields Show As Blank
**Solution:**
- Check: Customize Form → Field must not be read-only initially
- Browser must be HTTPS or localhost
- Grant location permission in browser settings
- Run GPS button script from https://yoursite.com

### Issue: Custom Scripts Don't Execute
**Solution:**
- Enable Developer Mode: `frappe.developerMode = true` in console
- Check script is in **Customize Form → Custom Scripts tab**
- Save and refresh page (Ctrl+Shift+R)
- Check browser console for errors (F12)

### Issue: Roles Not Restricting Access
**Solution:**
- Go to User record and reassign role
- Logout and login again (session refresh required)
- Check: Setup → User and Permissions → User Permissions
- Ensure role has proper DocType permissions

### Issue: Email Alerts Not Sending
**Solution:**
- Check: Setup → Email Account (must be configured)
- Verify: Email Alert trigger conditions
- Test: Manually trigger email notification
- Check SMTP settings if on custom server

### Issue: GPS Shows Incorrect Coordinates
**Solution:**
- Ensure "Precision: 8" in Float field
- Browser geolocation service takes 3-15 seconds
- Some networks block location services (VPN)
- Test with actual mobile device if needed

---

## SECTION 19: GOING LIVE CHECKLIST

Before demo/screenshot day:

- [ ] All 5 users created and can login
- [ ] All workflows tested end-to-end
- [ ] GPS check-in tested on actual device
- [ ] All 25 leads populated with realistic data
- [ ] All 7 invoices created and some marked as paid
- [ ] Dashboard loads without errors
- [ ] Email alerts are functioning
- [ ] Reports generate without errors
- [ ] Backup taken before demo
- [ ] Screenshots captured in high quality
- [ ] Browser console shows no errors (F12)
- [ ] All naming series formats verified
- [ ] Company logo visible in invoices and dashboard

---

## SECTION 20: PORTFOLIO PRESENTATION TIPS

### For LinkedIn/Portfolio Site

**Write compelling captions:**

**Screenshot 1 (Dashboard):**
> "Built a complete CRM system in ERPNext featuring real-time sales pipeline monitoring, GPS field integration, and team performance analytics. System tracks 25 leads through complete sales lifecycle."

**Screenshot 2 (Lead Conversion Funnel):**
> "Implemented lead conversion workflow: 25 leads → 8 opportunities (30%) → 7 quotations (85%) → 5 invoices (70%). Custom reports show conversion rates by team member."

**Screenshot 3 (GPS Integration):**
> "Integrated browser geolocation for field sales team check-ins. GPS coordinates automatically log visit location and timestamp for lead follow-ups and territory management."

**Screenshot 4 (Professional Invoice):**
> "ERPNext invoicing with company branding, itemized services, automated tax calculation, and payment status tracking. Integrated with payment entry for full financial workflow."

### Case Study Format:
```
CRM System Implementation | Portfolio Project

OBJECTIVE:
Build professional ERPNext CRM demonstrating enterprise-level sales management 
capabilities in 1-2 days using only built-in features.

FEATURES IMPLEMENTED:
✓ Multi-user role-based access (Admin, Sales Executive, Finance)
✓ Lead → Opportunity → Quotation → Invoice workflow
✓ GPS geolocation field for field sales tracking
✓ Custom workflows with 5 states and automatic transitions
✓ Team performance analytics and conversion reports
✓ Professional invoicing with company branding
✓ Email alerts and audit trail logging
✓ 25 demo leads with realistic data

TECHNOLOGIES:
- ERPNext v15+ (open-source ERP)
- Frappe Framework
- JavaScript for custom features
- Browser Geolocation API

RESULTS:
- Complete sales pipeline covering 7 active deals
- Functional multi-user environment with role separation
- Professional reports for business analytics
- Enterprise-ready system for portfolio demonstration
```

---

## SECTION 21: ESTIMATED EFFORT & RESOURCE ALLOCATION

| Task | Hours | Priority |
|------|-------|----------|
| Module + Role Setup | 1.5 | Critical |
| Custom Fields | 0.75 | Critical |
| Workflows | 1 | Critical |
| Company/Territory | 0.5 | Critical |
| Demo Data (25 leads) | 2 | Critical |
| Demo Data (Opps/Quotes/Invoices) | 1.5 | Critical |
| UI Customization | 1 | Important |
| GPS Script Implementation | 0.5 | Important |
| Reports Setup | 0.75 | Important |
| Testing & Bug Fixes | 1 | Important |
| Screenshots & Documentation | 1.5 | Important |
| **TOTAL** | **~12 hours** | |

**Realistic timeline:** 6-8 hours over 2 days

---

## SECTION 22: QUICK REFERENCE - EXACT PATHS

```
Enable Modules: Setup → Modules
Create Roles: Setup → User and Permissions → Role
Create Users: Setup → User and Permissions → User
Add Custom Fields: CRM → Lead → Customize Form → Add field
View Workflows: Setup → Workflow → New
Create Company: Setup → Company → New
Naming Series: Setup → Naming Series
Color Codes: CRM → Lead → List View → Menu → Customize
Customize Dashboard: Setup → Desk (or click Desk shortcut)
Email Alerts: Setup → Email Alert → New
GDP Check-in Script: CRM → Lead → Customize Form → Custom Scripts
Reports: CRM → Reports or Selling → Reports
User Permissions: Setup → User and Permissions → User Permissions
Audit Trail: Setup → Audit Trail
Activity Log: Setup → Activity Log
Error Log: Setup → Error Log
```

---

## FINAL NOTES

1. **ERPNext is flexible** - Most features described use only built-in functionality with minimal custom code
2. **Testing is key** - Test all workflows end-to-end before screenshots
3. **Data quality matters** - Use realistic company names and contact information
4. **Mobile responsive** - System works on desktop and mobile (good for screenshots)
5. **Document everything** - Keep notes of all configuration paths for future reference
6. **Backup regularly** - Take backup after each major section completion

**Estimated Portfolio Value:** This demonstrates mid-level ERP implementation skills and full-stack CRM understanding, suitable for:
- ERP Consultant applications
- CRM System Administrator roles
- Business Analyst positions
- IT Project Manager interviews

---

**Last Updated:** February 2026
**Status:** Ready for Implementation
