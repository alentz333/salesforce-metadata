# Flow Documentation: Set Active Customer on Account Creation

**Document Version:** 1.0  
**Last Updated:** February 5, 2026  
**Salesforce Org:** alexlentz-dev-ed  

---

## Overview

This document provides comprehensive documentation for the **"Set Active Customer on Account Creation"** Flow in Salesforce. This is a Record-Triggered Flow that automatically sets customer priority for US-based accounts.

---

## Flow Summary

| Property | Value |
|----------|-------|
| **API Name** | `Set_Active_Customer_on_Account_Creation` |
| **Type** | Record-Triggered Flow (AutoLaunchedFlow) |
| **Object** | Account |
| **Trigger Event** | Create |
| **Trigger Timing** | Before Save |
| **Status** | Active |
| **API Version** | 63.0 |
| **Builder Type** | Lightning Flow Builder (Auto-Layout Canvas) |

---

## Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         START                                    │
│                   (Before Save Trigger)                          │
│                                                                  │
│  Trigger: Account Record Created                                 │
│  Timing: Before the record is saved to database                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│               UPDATE RECORDS                                     │
│           "Set Active Customer"                                  │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ FILTER CRITERIA:                                         │    │
│  │   BillingCountry EQUALS "United States"                  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ FIELD UPDATE:                                            │    │
│  │   CustomerPriority__c = "High"                           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  Updates: $Record (the triggering Account)                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                          END                                     │
│                                                                  │
│  Account is saved with updated CustomerPriority__c value         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Detailed Flow Logic

### 1. Start Element

**Configuration:**
- **Object:** Account
- **Trigger Type:** Record is Created
- **Trigger Timing:** Before Save (runs synchronously before the record is committed)

**Why Before Save?**
- More efficient than After Save (no additional DML operation needed)
- Changes are made directly to the triggering record before it's saved
- Reduces governor limit consumption

### 2. Update Records Element: "Set Active Customer"

**Element Name:** `Set_Active_Customer`

**Filter Logic:**
- Logic Operator: AND
- Condition: `BillingCountry = "United States"`

**Field Assignments:**
| Field | Value |
|-------|-------|
| `CustomerPriority__c` | "High" |

**Record Reference:** `$Record` (the Account being created)

---

## Business Logic Explanation

### Purpose
This flow automatically identifies and prioritizes US-based customers by setting their `CustomerPriority__c` field to "High" at the moment of account creation.

### Use Case
When a sales rep creates a new Account:
1. If the account's Billing Country is "United States"
2. The system automatically sets Customer Priority to "High"
3. This happens before the record is saved, so the priority is set from the moment the account exists

### Business Value
- **Automation:** Eliminates manual data entry for customer priority
- **Consistency:** Ensures all US accounts start with High priority
- **Efficiency:** Reduces clicks and potential human error
- **Reporting:** Enables accurate priority-based reporting from account creation

---

## Field Dependencies

### Required Custom Field

| Field API Name | Field Label | Type | Required Values |
|----------------|-------------|------|-----------------|
| `CustomerPriority__c` | Customer Priority | Picklist | Must include "High" |

### Standard Field Used

| Field API Name | Field Label | Type | Expected Values |
|----------------|-------------|------|-----------------|
| `BillingCountry` | Billing Country | Text | "United States" (exact match) |

---

## Considerations & Limitations

### Current Behavior
1. **Exact Match Required:** The filter checks for exact string "United States" - variations like "US", "USA", or "U.S." will NOT trigger the update
2. **Create Only:** This flow only runs on account creation, not on updates
3. **No Else Condition:** Accounts outside the US don't have their priority set by this flow

### Potential Improvements
1. **Add country variations:** Consider using formula field or adding multiple conditions for "US", "USA", "United States of America"
2. **Add update trigger:** If billing country changes to US after creation, priority should also update
3. **Add decision logic:** Set different priorities for different countries/regions
4. **Add validation:** Ensure BillingCountry field is populated before evaluation

---

## Testing Recommendations

### Test Scenarios

| Scenario | BillingCountry | Expected CustomerPriority__c |
|----------|----------------|------------------------------|
| US Account | "United States" | "High" |
| Non-US Account | "Canada" | (Not set by flow) |
| Blank Country | (empty) | (Not set by flow) |
| Variation | "USA" | (Not set by flow) |

### Test Steps
1. Create a new Account with BillingCountry = "United States"
2. Verify CustomerPriority__c = "High" after save
3. Create a new Account with BillingCountry = "Canada"
4. Verify CustomerPriority__c is NOT automatically set

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 5, 2026 | Reggie (AI) | Initial documentation |

---

## Raw Metadata Reference

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Flow xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>63.0</apiVersion>
    <environments>Default</environments>
    <interviewLabel>Set Active Customer on Account Creation {!$Flow.CurrentDateTime}</interviewLabel>
    <label>Set Active Customer on Account Creation</label>
    <processType>AutoLaunchedFlow</processType>
    <recordUpdates>
        <name>Set_Active_Customer</name>
        <label>Set Active Customer</label>
        <filterLogic>and</filterLogic>
        <filters>
            <field>BillingCountry</field>
            <operator>EqualTo</operator>
            <value>
                <stringValue>United States</stringValue>
            </value>
        </filters>
        <inputAssignments>
            <field>CustomerPriority__c</field>
            <value>
                <stringValue>High</stringValue>
            </value>
        </inputAssignments>
        <inputReference>$Record</inputReference>
    </recordUpdates>
    <start>
        <object>Account</object>
        <recordTriggerType>Create</recordTriggerType>
        <triggerType>RecordBeforeSave</triggerType>
    </start>
    <status>Active</status>
</Flow>
```

---

*Documentation generated by Reggie 🥔*
