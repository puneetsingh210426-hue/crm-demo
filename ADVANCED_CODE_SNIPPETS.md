# ERPNext CRM - ADVANCED CODE SNIPPETS & REFERENCES

## SECTION A: COPY-PASTE READY JAVASCRIPT CODE

### 1. Complete GPS Check-in Script (Production Ready)

**Where to paste:** CRM → Lead (or Opportunity) → Customize Form → Custom Scripts tab

```javascript
frappe.ui.form.on("Lead", {
    refresh(frm) {
        // ============================================
        // CUSTOM BUTTON: GPS CHECK-IN
        // ============================================
        frm.add_custom_button(__("📍 GPS Check-in"), function() {
            if (!navigator.geolocation) {
                frappe.msgprint({
                    title: __("Not Supported"),
                    indicator: "red",
                    message: "Geolocation is not supported in your browser"
                });
                return;
            }

            // Disable button while processing
            frm.page.btn_primary.prop('disabled', true);
            frappe.msgprint({
                title: __("🔍 Getting Location..."),
                indicator: "blue",
                message: "Please allow location access when prompted"
            });

            navigator.geolocation.getCurrentPosition(
                function(position) {
                    // Success callback
                    let latitude = parseFloat(position.coords.latitude).toFixed(8);
                    let longitude = parseFloat(position.coords.longitude).toFixed(8);
                    let accuracy = position.coords.accuracy;
                    let timestamp = frappe.datetime.now_datetime();

                    // Update form fields
                    frm.set_value("gps_latitude", latitude);
                    frm.set_value("gps_longitude", longitude);
                    frm.set_value("visit_timestamp", timestamp);

                    // Increment visit count
                    let current_count = frm.doc.visit_count || 0;
                    frm.set_value("visit_count", current_count + 1);

                    // Save the form
                    frm.save("Save", function(r) {
                        frappe.msgprint({
                            title: __("✅ Location Saved Successfully"),
                            indicator: "green",
                            message: `
                                <b>Latitude:</b> ${latitude}<br>
                                <b>Longitude:</b> ${longitude}<br>
                                <b>Accuracy:</b> ±${accuracy.toFixed(0)} meters<br>
                                <b>Timestamp:</b> ${timestamp}<br>
                                <b>Visit #:</b> ${current_count + 1}
                            `
                        });
                    });
                },
                function(error) {
                    // Error callback
                    let error_message = "";
                    switch(error.code) {
                        case error.PERMISSION_DENIED:
                            error_message = "Location permission denied. Please enable in browser settings.";
                            break;
                        case error.POSITION_UNAVAILABLE:
                            error_message = "GPS signal not available. Try outdoors.";
                            break;
                        case error.TIMEOUT:
                            error_message = "Location request timed out. Try again.";
                            break;
                        default:
                            error_message = "Unable to retrieve location.";
                    }

                    frappe.msgprint({
                        title: __("⚠️ Location Error"),
                        indicator: "red",
                        message: error_message
                    });
                },
                {
                    enableHighAccuracy: true,    // Request high accuracy (uses more power)
                    timeout: 15000,              // Wait 15 seconds for response
                    maximumAge: 0                // Don't use cached location
                }
            );
        }, "📍 Field Sales");

        // ============================================
        // CUSTOM BUTTON: MARK VISIT
        // ============================================
        frm.add_custom_button(__("✓ Mark Visit"), function() {
            let current_count = frm.doc.visit_count || 0;
            
            frappe.call({
                method: "frappe.client.set_value",
                args: {
                    doctype: frm.doctype,
                    name: frm.doc.name,
                    fieldname: {
                        visit_count: current_count + 1,
                        visit_timestamp: frappe.datetime.now_datetime()
                    }
                },
                callback: function(r) {
                    frm.reload_doc();
                    frappe.show_alert({
                        message: `Visit #${current_count + 1} recorded`,
                        indicator: "green"
                    });
                }
            });
        }, "📍 Field Sales");

        // ============================================
        // CUSTOM BUTTON: VIEW VISIT HISTORY
        // ============================================
        if(frm.doc.visit_count > 0) {
            frm.add_custom_button(__("📊 Visit History"), function() {
                frappe.msgprint({
                    title: __("Visit Statistics"),
                    message: `
                        <b>Total Visits:</b> ${frm.doc.visit_count || 0}<br>
                        <b>Last Visit:</b> ${frm.doc.visit_timestamp || "Never"}<br>
                        <b>GPS Position:</b> ${frm.doc.gps_latitude || "Not set"}, ${frm.doc.gps_longitude || "Not set"}<br>
                        <b>Next Follow-up:</b> ${frm.doc.follow_up_date || "Not scheduled"}
                    `
                });
            }, "📍 Field Sales");
        }
    },

    // Apply custom styles to GPS fields
    after_load(frm) {
        if(frm.doc.gps_latitude && frm.doc.gps_longitude) {
            // Highlight GPS coordinates if populated
            frm.set_df_property('gps_latitude', 'read_only', 1);
            frm.set_df_property('gps_longitude', 'read_only', 1);
            frm.refresh_field('gps_latitude');
            frm.refresh_field('gps_longitude');
        }
    }
});
```

---

### 2. Auto-Create Opportunity from Lead

**Where to paste:** CRM → Lead → Customize Form → Custom Scripts

```javascript
frappe.ui.form.on("Lead", {
    refresh(frm) {
        // If lead status is Qualified, show "Convert to Opportunity" button
        if(frm.doc.status == "Qualified" && !frm.doc.get("__islocal")) {
            frm.add_custom_button(__("Convert to Opportunity"), function() {
                frappe.call({
                    method: "erpnext.crm.doctype.opportunity.opportunity.make_opportunity",
                    args: {
                        doctype: "Lead",
                        name: frm.doc.name
                    },
                    callback: function(r) {
                        if(r.message) {
                            frappe.msgprint({
                                title: __("Success"),
                                message: "Opportunity " + r.message + " created",
                                indicator: "green"
                            });
                            frappe.set_route("Form", "Opportunity", r.message);
                        }
                    }
                });
            }, "🎯 Actions");
        }
    }
});
```

---

### 3. Auto-Create Sales Invoice from Quotation

**Where to paste:** Selling → Quotation → Customize Form → Custom Scripts

```javascript
frappe.ui.form.on("Quotation", {
    refresh(frm) {
        // Show "Create Invoice" button if quotation is signed
        if(frm.doc.docstatus == 1 && frm.doc.status == "Accepted") {
            frm.add_custom_button(__("Create Sales Invoice"), function() {
                frappe.call({
                    method: "erpnext.selling.doctype.sales_order.sales_order.make_sales_invoice",
                    args: {
                        name: frm.doc.name,
                        source_name: frm.doc.name
                    },
                    callback: function(r) {
                        if(r.message) {
                            frappe.msgprint("Invoice created");
                            frappe.set_route("Form", "Sales Invoice", r.message);
                        }
                    }
                });
            }, "🎯 Actions");
        }
    }
});
```

---

### 4. Email Alert Script (Conditional Follow-up)

**Where to use:** Setup → Email Alert → Document Conditions

```javascript
// Condition to trigger email alert
// Used in: Setup → Email Alert → Conditions tab

// Alert for overdue follow-ups
doc.follow_up_date && new Date(doc.follow_up_date) <= new Date() && doc.status != "Converted"

// Alert for hot leads without recent visit
doc.gps_latitude && (!doc.visit_timestamp || 
    new Date() - new Date(doc.visit_timestamp) > 7 * 24 * 60 * 60 * 1000)

// Alert for quotation expiry
new Date(doc.valid_till) <= new Date() + 3 * 24 * 60 * 60 * 1000 && 
doc.docstatus == 1 && doc.status != "Won"
```

---

## SECTION B: ADVANCED REPORT SCRIPTS

### 1. Lead Conversion Analysis Report

**Where to use:** Selling → Reports → Create New Report

**Report Type:** Script Report

```python
import frappe
from frappe import _

def execute(filters=None):
    columns = [
        {
            "label": _("Lead Name"),
            "fieldname": "lead_name",
            "fieldtype": "Link",
            "options": "Lead",
            "width": 200
        },
        {
            "label": _("Source"),
            "fieldname": "source",
            "fieldtype": "Data",
            "width": 100
        },
        {
            "label": _("Category"),
            "fieldname": "category",
            "fieldtype": "Data",
            "width": 100
        },
        {
            "label": _("Status"),
            "fieldname": "status",
            "fieldtype": "Data",
            "width": 100
        },
        {
            "label": _("Opportunities"),
            "fieldname": "opp_count",
            "fieldtype": "Int",
            "width": 100
        },
        {
            "label": _("Quotations"),
            "fieldname": "quote_count",
            "fieldtype": "Int",
            "width": 100
        },
        {
            "label": _("Invoices"),
            "fieldname": "invoice_count",
            "fieldtype": "Int",
            "width": 100
        },
        {
            "label": _("Revenue ($)"),
            "fieldname": "revenue",
            "fieldtype": "Currency",
            "width": 120
        },
        {
            "label": _("Conversion Rate"),
            "fieldname": "conversion_pct",
            "fieldtype": "Percentage",
            "width": 120
        }
    ]

    data = []
    leads = frappe.db.get_list("Lead", fields=["name", "lead_name", "source", "status"])

    for lead in leads:
        # Count related documents
        opp_count = frappe.db.count("Opportunity", {"party_name": lead["name"]})
        quote_count = frappe.db.count("Quotation", 
            {"doc_status": 1},
            filters={"opportunity": ("in", (frappe.db.get_list("Opportunity", 
                {"party_name": lead["name"]}, ["name"])))})
        
        # Calculate revenue
        invoices = frappe.db.get_list("Sales Invoice",
            {"customer": lead["name"]}, ["total_amount"])
        revenue = sum([inv["total_amount"] for inv in invoices])

        # Conversion rate
        conversion = 100 if opp_count > 0 else 0

        data.append({
            "lead_name": lead["name"],
            "source": lead["source"],
            "category": lead.get("category", ""),
            "status": lead["status"],
            "opp_count": opp_count,
            "quote_count": quote_count,
            "invoice_count": len(invoices),
            "revenue": revenue,
            "conversion_pct": conversion
        })

    return columns, data
```

---

### 2. Sales Team Performance Report

```python
import frappe
from frappe import _

def execute(filters=None):
    columns = [
        {"label": _("Sales Person"), "fieldname": "sales_person", "fieldtype": "Link", "options": "Sales Person"},
        {"label": _("Territory"), "fieldname": "territory", "fieldtype": "Data"},
        {"label": _("Leads Assigned"), "fieldname": "leads", "fieldtype": "Int"},
        {"label": _("Opportunities"), "fieldname": "opps", "fieldtype": "Int"},
        {"label": _("Quotations Sent"), "fieldname": "quotes", "fieldtype": "Int"},
        {"label": _("Invoices Generated"), "fieldname": "invoices", "fieldtype": "Int"},
        {"label": _("Total Revenue"), "fieldname": "revenue", "fieldtype": "Currency"},
        {"label": _("Conversion Rate"), "fieldname": "conversion", "fieldtype": "Percentage"}
    ]

    data = []
    sales_persons = frappe.db.get_list("Sales Person", fields=["name", "user", "territory"])

    for sp in sales_persons:
        # Get assigned leads
        leads = frappe.db.get_list("Lead", {"owner": sp["user"]}, ["name"])
        lead_names = [l["name"] for l in leads]

        # Count opportunities for these leads
        opps = frappe.db.count("Opportunity", {"party_name": ("in", lead_names)})

        # Count quotations
        quotes = frappe.db.count("Quotation", 
            {"owner": sp["user"]}, 
            filters={"docstatus": 1})

        # Count invoices
        invoices_data = frappe.db.get_list("Sales Invoice", 
            {"owner": sp["user"]}, 
            fields=["total_amount", "name"],
            filters={"docstatus": 1})
        
        revenue = sum([inv["total_amount"] for inv in invoices_data])

        conversion = (len(invoices_data) / len(leads) * 100) if len(leads) > 0 else 0

        data.append({
            "sales_person": sp["name"],
            "territory": sp["territory"],
            "leads": len(leads),
            "opps": opps,
            "quotes": quotes,
            "invoices": len(invoices_data),
            "revenue": revenue,
            "conversion": round(conversion, 2)
        })

    return columns, data
```

---

## SECTION C: SAMPLE DEMO DATA GENERATOR (OPTIONAL)

**Advanced users only** - Run in Frappe Console (Awesome Bar → console)

```python
# Create 25 demo leads with realistic data

import frappe
from datetime import datetime, timedelta
import random

# Sample company names
companies = [
    ("Acme Corporation", "John Smith", "john@acme.com"),
    ("Tech Dynamics Inc", "Jane Doe", "jane@techdyn.com"),
    ("Global Industries Ltd", "Robert Wilson", "robert@globalind.com"),
    ("Digital Solutions", "Emily Brown", "emily@digital.com"),
    ("CloudTech Ventures", "Michael Johnson", "mike@cloudtech.com"),
    ("NetWorks International", "Sarah Chen", "sarah@networks.com"),
    ("Pixel Perfect Design", "Kevin Lee", "kevin@pixel.com"),
    ("DataFlow Systems", "Lisa Martinez", "lisa@dataflow.com"),
    ("InnovateLabs", "David Kumar", "david@innovate.com"),
    ("SecureTech Corp", "Jennifer White", "jen@secure.com"),
]

sources = ["Direct", "Referral", "Website", "Event", "Cold Call"]
categories = ["Cold Lead", "Warm Lead", "Hot Lead"]

# Create leads
for i in range(1, 26):
    company_data = companies[i % len(companies)]
    
    lead = frappe.get_doc({
        "doctype": "Lead",
        "lead_name": company_data[0],
        "company_name": company_data[0],
        "email_id": company_data[2],
        "phone": f"+1-{random.randint(200, 999)}-{random.randint(200, 999)}-{random.randint(1000, 9999)}",
        "source": random.choice(sources),
        "lead_category": random.choice(categories),
        "territory": random.choice(["Northeast", "Midwest", "South", "West"]),
        "follow_up_date": datetime.now() + timedelta(days=random.randint(1, 14)),
        "status": "Open"
    })
    
    lead.save()
    print(f"Created lead: {lead.name}")

frappe.msgprint("Created 25 demo leads successfully!")
```

---

## SECTION D: DATABASE QUERIES (REFERENCE)

**These are read-only queries safe to run in Frappe Console or SQL client**

### Query 1: View Lead Conversion Funnel
```sql
SELECT 
    COUNT(DISTINCT l.name) as Total_Leads,
    COUNT(DISTINCT o.name) as Total_Opportunities,
    COUNT(DISTINCT q.name) as Total_Quotations,
    COUNT(DISTINCT si.name) as Total_Invoices,
    ROUND((COUNT(DISTINCT o.name) / COUNT(DISTINCT l.name) * 100), 2) as Lead_to_Opp_Conversion_Pct,
    ROUND((COUNT(DISTINCT q.name) / COUNT(DISTINCT o.name) * 100), 2) as Opp_to_Quote_Conversion_Pct
FROM tabLead l
LEFT JOIN tabOpportunity o ON l.name = o.party_name
LEFT JOIN tabQuotation q ON o.name = q.opportunity
LEFT JOIN tabSales SI on q.name = si.quotation
WHERE l.docstatus != 2;  -- Exclude deleted
```

### Query 2: Revenue by Sales Person
```sql
SELECT 
    u.full_name as Sales_Person,
    COUNT(DISTINCT l.name) as Leads_Created,
    COUNT(DISTINCT si.name) as Invoices_Created,
    COALESCE(SUM(si.total), 0) as Total_Revenue
FROM tabLead l
LEFT JOIN tabUser u ON l.owner = u.name
LEFT JOIN tabSales_Invoice si ON l.owner = si.owner
WHERE l.docstatus != 2
GROUP BY l.owner
ORDER BY Total_Revenue DESC;
```

### Query 3: Find Hot Leads Without Recent Follow-up
```sql
SELECT 
    name as Lead_Name,
    lead_name as Company,
    DATEDIFF(CURDATE(), visit_timestamp) as Days_Since_Visit
FROM tabLead
WHERE category = "Hot Lead" 
    AND (visit_timestamp IS NULL OR DATEDIFF(CURDATE(), visit_timestamp) > 7)
    AND docstatus != 2
ORDER BY Days_Since_Visit DESC;
```

### Query 4: Quotation Success Rate by Territory
```sql
SELECT 
    l.territory,
    COUNT(DISTINCT q.name) as Quotations_Sent,
    SUM(CASE WHEN si.name IS NOT NULL THEN 1 ELSE 0 END) as Converted_to_Invoice,
    ROUND(SUM(CASE WHEN si.name IS NOT NULL THEN 1 ELSE 0 END) / COUNT(DISTINCT q.name) * 100, 2) as Success_Rate_Pct
FROM tabLead l
LEFT JOIN tabOpportunity o ON l.name = o.party_name
LEFT JOIN tabQuotation q ON o.name = q.opportunity
LEFT JOIN tabSales_Invoice si ON q.name = si.quotation
WHERE q.docstatus = 1  -- Submitted quotations only
GROUP BY l.territory
ORDER BY Success_Rate_Pct DESC;
```

---

## SECTION E: TROUBLESHOOTING WITH JAVASCRIPT CONSOLE

### Test 1: Verify Frappe Framework Loaded
```javascript
// In browser console (F12)
frappe.check_for_open_forms()  // Should return empty array
console.log(frappe.app_version)  // Should show version
```

### Test 2: Debug GPS Script
```javascript
// Test if geolocation is available
console.log(navigator.geolocation ? "✓ Geolocation available" : "✗ Not available");

// Test getting position manually
navigator.geolocation.getCurrentPosition(
    function(pos) {
        console.log("✓ Position retrieved:");
        console.log("Latitude: " + pos.coords.latitude);
        console.log("Longitude: " + pos.coords.longitude);
    },
    function(error) {
        console.log("✗ Error: " + error.message);
    }
);
```

### Test 3: Verify Custom Field Exists
```javascript
// Check if custom field is added to form
console.log(cur_frm.fields_dict.gps_latitude ? "✓ GPS Latitude field exists" : "✗ Not found");
console.log(cur_frm.get_value("gps_latitude") || "Field empty/null");
```

### Test 4: Test Email Trigger
```python
# In Frappe Console, test email alert manually
frappe.call({
    method: "frappe.desk.form.utils.test_email_alert",
    args: {
        doctype: "Lead",
        name: "ESI-LEAD-2026-00001",
        email_alert: "New Lead Assignment"
    }
});
```

---

## SECTION F: PERFORMANCE OPTIMIZATION TIPS

### 1. Enable Caching for Reports
```python
# In Report script
@frappe.whitelist()
def execute(filters=None):
    # Cache results for 1 hour
    cache_key = f"my_report:{frappe.utils.md5_hash(str(filters))}"
    cached_result = frappe.cache.get(cache_key)
    
    if cached_result:
        return cached_result
    
    # ... rest of report code ...
    
    result = (columns, data)
    frappe.cache.set(cache_key, result, 3600)  # 1 hour cache
    return result
```

### 2. Optimize Lead List for 100+ Records
```javascript
// Setup → Desk → Customize
// Reduce page_length for faster loading
{
    "page_length": 50,  // Show 50 instead of default 500
    "filters": [
        ["Lead", "docstatus", "=", 0]  // Only show open leads
    ]
}
```

### 3. Add Database Indexes for GPS Fields
```sql
-- Contact Frappe admin to run:
ALTER TABLE tabLead ADD INDEX idx_gps_lat (gps_latitude);
ALTER TABLE tabLead ADD INDEX idx_gps_lon (gps_longitude);
ALTER TABLE tabLead ADD INDEX idx_visit_ts (visit_timestamp);
```

---

## SECTION G: SECURITY BEST PRACTICES

### 1. Field-Level Permissions
```python
# Any method file (e.g., lead.py)
from frappe.permissions import check_permission

@frappe.whitelist()
def update_gps(lead_name, latitude, longitude):
    # Only sales person assigned to lead can update
    lead = frappe.get_doc("Lead", lead_name)
    
    if lead.assigned_to != frappe.session.user:
        frappe.throw("You can only update your assigned leads")
    
    lead.db_set({
        "gps_latitude": latitude,
        "gps_longitude": longitude,
        "visit_timestamp": frappe.utils.now()
    })
```

### 2. Audit Trail Setup
```python
# System automatically tracks changes, but enable for specific doctypes:
# Setup → Document Type → Lead
# Check: "Track Changes" in DocType settings
```

### 3. Disable Direct API for Sensitive Operations
```python
# In Lead doctype hooks:
@frappe.whitelist(allow_guest=False)  # Require login
def bulk_update_leads(leads_data):
    # Validate user is CRM Admin
    if "CRM Admin" not in frappe.get_roles():
        frappe.throw("Permission Denied")
    
    # ... process updates ...
```

---

## SECTION H: DEPLOYMENT CHECKLIST

### Before Going to Production

- [ ] Backup taken: `Setup → Backup → Download`
- [ ] All workflows tested: Test with each user role
- [ ] GPS tested on actual device: Not just browser
- [ ] Email alerts verified: Check mail logs
- [ ] Reports load <5 sec: Test with actual data volume
- [ ] Mobile responsive: Test on phone/tablet
- [ ] Browser compatibility: Chrome, Firefox, Safari
- [ ] SSL/HTTPS working: Required for geolocation
- [ ] Database permissions correct: Users can access assigned records
- [ ] Session timeout set appropriately: Setup → System Settings → Shutdown Sessions After
- [ ] 2FA enabled for admin: Setup → User → Enable 2-Factor
- [ ] Error logging enabled: Setup → Error Log
- [ ] Daily backup scheduled: Setup → Scheduled Jobs

---

## SECTION I: UPGRADE PATH

**After portfolio demo, consider:**

1. **Field Implementation**
   - Real field sales team with mobile app
   - Route optimization
   - Attendance tracking
   - Real GPS coordinates of customer locations

2. **Advanced Reporting**
   - Salesforce-style AI predictions
   - Probability scoring
   - Win/loss analysis
   - Territory planning

3. **Integration**
   - Email sync (Gmail, Outlook)
   - Calendar sync
   - SMS notifications
   - Zapier/Make webhooks

4. **Custom Development**
   - AI lead scoring
   - Automated email campaigns
   - Custom mobile app
   - Third-party API integrations

---

**End of Advanced Reference Guide**

