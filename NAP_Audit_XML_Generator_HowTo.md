# How to Build a Bulgarian NAP Audit XML Generator Workflow in n8n

---

## How to Use This Guide

This guide is designed to help you (or an AI assistant like Claude Code, ChatGPT, or similar) build an automated workflow for generating NAP audit XML files. You don't need to be a programmer - the guide provides all the code you need. However, you will need some technical information about your business setup.

### For Non-Technical Users

If you're not familiar with coding or n8n:
1. **Share this guide** with an AI assistant (Claude Code, ChatGPT, etc.)
2. **Answer the questions** below so the AI knows your specific setup
3. **Follow the AI's instructions** to build the workflow step by step
4. **Test with your accountant** before submitting to NAP

### For AI Assistants (Claude Code, ChatGPT, etc.)

When helping a user build this workflow, **ask these questions first** to gather all necessary information:

#### 1. Automation Platform
- [ ] Do you have n8n installed? (Self-hosted or n8n Cloud?)
- [ ] If not, would you like help setting it up?

#### 2. Business Information (Required for XML)
- [ ] What is your company's **EIK number**? (9 or 13 digits)
- [ ] What is your **NAP e-shop registration number**? (Format: RF0000000)
- [ ] What is your **website domain**? (e.g., myshop.bg)
- [ ] Is your e-shop **your own platform (1)** or a **marketplace (2)**?

#### 3. Data Sources - Where Does Your Sales Data Come From?

**Booking/Order System:**
- [ ] What system do you use for bookings/orders?
  - Sporty Plus, Calendly, Acuity, WooCommerce, Shopify, custom system, other?
- [ ] Do you have **API access** to this system?
- [ ] How do you authenticate? (API key, OAuth, username/password?)

**Payment Processor:**
- [ ] What payment system do you use?
  - Stripe, PayPal, Square, Braintree, bank integration, other?
- [ ] Do you have **API access** with read permissions?
- [ ] Is this a standard account or a **Connect/Express account** (for Stripe)?

#### 4. Data Relationship
- [ ] How are payments linked to bookings?
  - Payment metadata contains booking ID?
  - Same date and amount?
  - Manual matching needed?
- [ ] Do you have **payments without bookings**? (e.g., gift cards, account top-ups, donations)

#### 5. Pricing & VAT
- [ ] Do your prices **include VAT** or are they **VAT-exclusive**?
- [ ] What is your VAT rate? (Standard Bulgarian rate is 20%)
- [ ] What **currency** do you use? (BGN, EUR, other?)

#### 6. Email Delivery
- [ ] How do you want to receive the generated XML file?
  - Email to accountant?
  - Save to cloud storage?
  - Both?
- [ ] What email service do you use? (Brevo, SendGrid, Gmail SMTP, other?)

#### 7. Additional Features
- [ ] Do you need to handle **refunds/cancellations** in the report?
- [ ] Do you want **automatic monthly generation** or manual trigger?
- [ ] Do you need the workflow to **validate the XML** before sending?

---

### Quick Start Checklist

Before you begin, make sure you have:

- [ ] n8n instance (self-hosted or cloud)
- [ ] Company EIK number
- [ ] NAP e-shop registration number (RF...)
- [ ] API credentials for your booking system
- [ ] API credentials for your payment processor
- [ ] Email service API key (for sending the file)
- [ ] QES (КЕП) for final submission to NAP portal

---

## Overview

This guide documents how to build an automated workflow in n8n that generates XML audit files compliant with the Bulgarian National Revenue Agency (NAP - Национална агенция за приходите) requirements for e-commerce businesses.

The **audit XML file** (одиторски XML файл) is a standardized monthly XML report submitted electronically to NAP. It contains all sales for the reporting period, including payment methods and cancellations, and is required under **Regulation H-18 (Наредба Н-18/2006)** for e-commerce businesses operating in Bulgaria.

The workflow combines data from:
- **Booking/Reservation System** (e.g., Sporty Plus, Calendly, Acuity, custom API)
- **Payment Processor** (e.g., Stripe, PayPal, Square, custom gateway)

And produces a valid XML file that can be submitted to NAP's online portal.

### Legal Background

- **Regulation**: Наредба №Н-18/2006 г. (Regulation H-18)
- **XML Structure**: Defined in **Annex 38 (Приложение 38)** of Regulation H-18
- **Submission**: Only through NAP's electronic service with a **Qualified Electronic Signature (QES/КЕП)**
- **Frequency**: Monthly submission required

---

## Table of Contents

1. [How to Use This Guide](#how-to-use-this-guide)
2. [Prerequisites](#prerequisites)
3. [Understanding the NAP XML Schema](#understanding-the-nap-xml-schema)
4. [Workflow Architecture](#workflow-architecture)
5. [Step-by-Step Implementation](#step-by-step-implementation)
6. [Common Pitfalls and Solutions](#common-pitfalls-and-solutions)
7. [Testing and Validation](#testing-and-validation)
8. [Email Delivery](#email-delivery)
9. [Troubleshooting Guide](#troubleshooting-guide)
10. [Resources](#resources)

---

## Prerequisites

### Required Access

| Component | What You Need |
|-----------|---------------|
| n8n Instance | Self-hosted or n8n Cloud account |
| Booking System API | API credentials (OAuth or API key) |
| Payment Processor API | API key with read access to charges/payments |
| Email Service | SMTP credentials or API (Brevo, SendGrid, etc.) |
| NAP Portal Access | Account at https://portal.nra.bg |

### n8n Skills Required

- **Basic**: Understanding of n8n nodes, connections, and data flow
- **Intermediate**: Code nodes (JavaScript), HTTP Request nodes, data transformation
- **Advanced**: Pagination handling, binary data manipulation, XML generation

### Bulgarian Business Requirements

- Valid Bulgarian EIK (Единен идентификационен код)
- Registered e-shop number from NAP (e.g., `RF0001234`)
- Domain name of your e-commerce platform

---

## Understanding the NAP XML Schema

### XSD Schema Structure

The NAP audit file must validate against their XSD schema. Here's the complete structure:

```xml
<?xml version="1.0" encoding="windows-1251"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="audit">
    <xs:complexType>
      <xs:sequence>
        <!-- Company Information -->
        <xs:element name="eik" type="xs:string"/>           <!-- Company EIK number -->
        <xs:element name="e_shop_n" type="xs:string"/>      <!-- NAP e-shop registration -->
        <xs:element name="domain_name" type="xs:string"/>   <!-- Your website domain -->
        <xs:element name="e_shop_type" type="xs:integer"/>  <!-- 1=own, 2=marketplace -->
        <xs:element name="creation_date" type="xs:date"/>   <!-- File creation date -->
        <xs:element name="mon" type="xs:integer"/>          <!-- Report month (1-12) -->
        <xs:element name="god" type="xs:integer"/>          <!-- Report year -->

        <!-- Orders Container -->
        <xs:element name="order">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="orderenum" maxOccurs="unbounded">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element name="ord_n" type="xs:string"/>     <!-- Order number -->
                    <xs:element name="ord_d" type="xs:date"/>       <!-- Order date -->
                    <xs:element name="doc_n" type="xs:integer"/>    <!-- Document number (MUST BE 10 DIGITS) -->
                    <xs:element name="doc_date" type="xs:date"/>    <!-- Document date -->

                    <!-- Articles Container -->
                    <xs:element name="art">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element name="artenum" maxOccurs="unbounded">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element name="art_name" type="xs:string"/>     <!-- Item name -->
                                <xs:element name="art_quant" type="xs:decimal"/>   <!-- Quantity -->
                                <xs:element name="art_price" type="xs:decimal"/>   <!-- Price without VAT -->
                                <xs:element name="art_vat_rate" type="xs:integer"/><!-- VAT rate % -->
                                <xs:element name="art_vat" type="xs:decimal"/>     <!-- VAT amount -->
                                <xs:element name="art_sum" type="xs:decimal"/>     <!-- Total with VAT -->
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>

                    <xs:element name="ord_total1" type="xs:decimal"/> <!-- Subtotal without VAT -->
                    <xs:element name="ord_disc" type="xs:decimal"/>   <!-- Discount -->
                    <xs:element name="ord_vat" type="xs:decimal"/>    <!-- Total VAT -->
                    <xs:element name="ord_total2" type="xs:decimal"/> <!-- Grand total with VAT -->
                    <xs:element name="paym" type="xs:integer"/>       <!-- Payment method -->
                    <xs:element name="trans_n" type="xs:string"/>     <!-- Transaction ID -->
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
          </xs:complexType>
        </xs:element>

        <!-- Returns/Refunds Summary -->
        <xs:element name="r_ord" type="xs:integer"/>    <!-- Number of returned orders -->
        <xs:element name="r_total" type="xs:decimal"/>  <!-- Total refund amount -->
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

### Critical Field Requirements

| Field | Type | Requirement | Common Mistake |
|-------|------|-------------|----------------|
| `doc_n` | Integer | **Exactly 10 digits** | Using alphanumeric IDs or short numbers |
| `eik` | String | 9 or 13 digits | Including spaces or dashes |
| `paym` | Integer | 1=Cash, 2=Card, 3=Bank Transfer | Using string values |
| `ord_d`, `doc_date` | Date | Format: `YYYY-MM-DD` | Using different date formats |
| `art_vat_rate` | Integer | Bulgarian standard: 20 | Using decimal (20.00) |

### Payment Method Codes (`paym`)

| Code | Description |
|------|-------------|
| 1 | Cash on Delivery |
| 2 | Card Payment (Visa, Mastercard, etc.) |
| 3 | Bank Transfer |
| 4 | Other electronic payment |

---

## Workflow Architecture

```
┌─────────────────┐
│ Manual Trigger  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Set Config      │ ◄── EIK, e-shop number, date range, API keys
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Calculate Dates │ ◄── Convert month/year to timestamps
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌───────┐ ┌───────┐
│Booking│ │Payment│    ◄── Parallel API calls
│  API  │ │  API  │
└───┬───┘ └───┬───┘
    │         │
    ▼         ▼
┌───────┐ ┌───────┐
│ Split │ │ Split │    ◄── Split array responses
└───┬───┘ └───┬───┘
    │         │
    └────┬────┘
         │
         ▼
┌─────────────────┐
│   Merge Data    │    ◄── Combine bookings + payments
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Link Payments   │    ◄── Match payments to bookings
│ to Bookings     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Transform to    │    ◄── Calculate VAT, format doc_n
│ NAP Structure   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Generate XML    │    ◄── Build XML string
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Create Binary   │    ◄── Convert to base64 for attachment
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Send Email      │    ◄── Email XML to accountant
└─────────────────┘
```

---

## Step-by-Step Implementation

### Step 1: Configuration Node

Create a "Set" node with all required configuration:

```javascript
// Required fields
{
  "eik": "YOUR_EIK_NUMBER",           // 9 or 13 digit company ID
  "e_shop_n": "RF0000000",            // NAP registration number
  "domain_name": "yoursite.com",       // Your e-commerce domain
  "e_shop_type": "1",                  // 1=own shop, 2=marketplace
  "target_month": "01",                // Month to report (01-12)
  "target_year": "2026",               // Year to report
  "vat_rate": 20,                      // Bulgarian VAT rate
  "currency": "EUR"                    // or BGN
}
```

### Step 2: Date Range Calculator (Code Node)

```javascript
const config = items[0].json;
const now = new Date();

let targetMonth, targetYear;

if (config.target_month && config.target_year) {
  targetMonth = parseInt(config.target_month) - 1; // JS months are 0-indexed
  targetYear = parseInt(config.target_year);
} else {
  // Default to current month
  targetMonth = now.getMonth();
  targetYear = now.getFullYear();
}

const startDate = new Date(targetYear, targetMonth, 1);
const endDate = new Date(targetYear, targetMonth + 1, 0, 23, 59, 59);
const creationDate = now.toISOString().split('T')[0];

return [{
  json: {
    ...config,
    start_timestamp: Math.floor(startDate.getTime() / 1000),
    end_timestamp: Math.floor(endDate.getTime() / 1000),
    start_date: startDate.toISOString().split('T')[0],
    end_date: endDate.toISOString().split('T')[0],
    mon: String(targetMonth + 1).padStart(2, '0'),
    god: String(targetYear),
    creation_date: creationDate
  }
}];
```

### Step 3: Fetch Data from APIs

Use HTTP Request nodes to fetch from your booking and payment systems.

**Example: Stripe Charges**
```
URL: https://api.stripe.com/v1/charges
Query: created[gte]={{start_timestamp}}&created[lte]={{end_timestamp}}&limit=100
Headers: Authorization: Bearer {{stripe_api_key}}
```

**Example: Generic Booking API**
```
URL: https://api.yourbookingsystem.com/reservations
Query: date_from={{start_date}}&date_to={{end_date}}
Headers: Authorization: Bearer {{booking_api_key}}
```

### Step 4: Link Payments to Bookings (Code Node)

```javascript
const allItems = items.map(i => i.json);
const bookings = allItems.filter(item => item.booking_id); // Adjust filter
const payments = allItems.filter(item => item.payment_id && item.status === 'paid');

// Track matched payments
const matchedPaymentIds = new Set();

const linkedBookings = [];
for (const booking of bookings) {
  // Try to match by booking ID in payment metadata
  let payment = payments.find(p =>
    !matchedPaymentIds.has(p.id) &&
    p.metadata?.booking_id === booking.id
  );

  // Fallback: match by date and amount
  if (!payment) {
    payment = payments.find(p => {
      if (matchedPaymentIds.has(p.id)) return false;
      return p.date === booking.date && p.amount === booking.price;
    });
  }

  if (payment) {
    matchedPaymentIds.add(payment.id);
    linkedBookings.push({
      type: 'booking',
      booking_id: String(booking.id),
      name: booking.service_name,
      date: booking.date,
      payment: payment
    });
  }
}

// Find unmatched payments (e.g., gift cards, account top-ups)
const unmatchedPayments = payments.filter(p => !matchedPaymentIds.has(p.id));

const unmatchedEntries = unmatchedPayments.map(payment => ({
  type: 'other',
  booking_id: String(payment.created_timestamp),
  name: payment.description || 'Other Payment',
  date: payment.date,
  payment: payment
}));

return [...linkedBookings, ...unmatchedEntries].map(item => ({ json: item }));
```

### Step 5: Transform to NAP Structure (Code Node)

```javascript
const config = $('Calculate Date Range').first().json;

// VAT calculation for prices that INCLUDE VAT
function calculateVAT(totalAmount) {
  const total = totalAmount;
  const subtotal = total / 1.20;  // 20% Bulgarian VAT
  const vat = total - subtotal;
  return {
    price: subtotal.toFixed(2),
    vat: vat.toFixed(2),
    total: total.toFixed(2)
  };
}

// CRITICAL: doc_n must be exactly 10 digits
function formatDocN(value) {
  return String(value).padStart(10, '0');
}

const orders = items.map(item => {
  const entry = item.json;
  const payment = entry.payment;

  // Convert amount (handle cents vs full amount)
  const amountInCurrency = payment.amount / 100; // Stripe uses cents
  const vat = calculateVAT(amountInCurrency);

  // Generate doc_n - MUST be 10 digit integer
  let docN;
  if (entry.type === 'booking') {
    // Use booking ID, padded to 10 digits
    docN = formatDocN(entry.booking_id);
  } else {
    // Use payment timestamp (already 10 digits)
    docN = formatDocN(entry.payment.created_timestamp);
  }

  return {
    ord_n: entry.booking_id,
    ord_d: entry.date,
    doc_n: docN,
    doc_date: entry.date,
    articles: [{
      art_name: entry.name,
      art_quant: '1.00',
      art_price: vat.price,
      art_vat_rate: 20,
      art_vat: vat.vat,
      art_sum: vat.total
    }],
    ord_total1: vat.price,
    ord_disc: '0.00',
    ord_vat: vat.vat,
    ord_total2: vat.total,
    paym: 2,  // 2 = Card payment
    trans_n: payment.id
  };
});

return [{ json: { config: config, orders: orders, orderCount: orders.length } }];
```

### Step 6: Generate XML (Code Node)

```javascript
const data = items[0].json;
const config = data.config;
const orders = data.orders;

function escapeXml(str) {
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&apos;');
}

// Build XML with windows-1251 encoding declaration
let xml = '<?xml version="1.0" encoding="windows-1251"?>\n<audit>\n';
xml += `  <eik>${config.eik}</eik>\n`;
xml += `  <e_shop_n>${config.e_shop_n}</e_shop_n>\n`;
xml += `  <domain_name>${config.domain_name}</domain_name>\n`;
xml += `  <e_shop_type>${config.e_shop_type}</e_shop_type>\n`;
xml += `  <creation_date>${config.creation_date}</creation_date>\n`;
xml += `  <mon>${config.mon}</mon>\n`;
xml += `  <god>${config.god}</god>\n`;
xml += '  <order>\n';

orders.forEach(order => {
  xml += '    <orderenum>\n';
  xml += `      <ord_n>${escapeXml(order.ord_n)}</ord_n>\n`;
  xml += `      <ord_d>${order.ord_d}</ord_d>\n`;
  xml += `      <doc_n>${order.doc_n}</doc_n>\n`;
  xml += `      <doc_date>${order.doc_date}</doc_date>\n`;
  xml += '      <art>\n';
  order.articles.forEach(art => {
    xml += '        <artenum>\n';
    xml += `          <art_name>${escapeXml(art.art_name)}</art_name>\n`;
    xml += `          <art_quant>${art.art_quant}</art_quant>\n`;
    xml += `          <art_price>${art.art_price}</art_price>\n`;
    xml += `          <art_vat_rate>${art.art_vat_rate}</art_vat_rate>\n`;
    xml += `          <art_vat>${art.art_vat}</art_vat>\n`;
    xml += `          <art_sum>${art.art_sum}</art_sum>\n`;
    xml += '        </artenum>\n';
  });
  xml += '      </art>\n';
  xml += `      <ord_total1>${order.ord_total1}</ord_total1>\n`;
  xml += `      <ord_disc>${order.ord_disc}</ord_disc>\n`;
  xml += `      <ord_vat>${order.ord_vat}</ord_vat>\n`;
  xml += `      <ord_total2>${order.ord_total2}</ord_total2>\n`;
  xml += `      <paym>${order.paym}</paym>\n`;
  xml += `      <trans_n>${escapeXml(order.trans_n)}</trans_n>\n`;
  xml += '    </orderenum>\n';
});

xml += '  </order>\n';
xml += '  <r_ord>0</r_ord>\n';
xml += '  <r_total>0.00</r_total>\n';
xml += '</audit>';

return [{
  json: {
    xml_content: xml,
    filename: `NAP_Audit_${config.god}_${config.mon}`,
    orderCount: orders.length
  }
}];
```

### Step 7: Create Binary for Email Attachment (Code Node)

```javascript
const xmlContent = items[0].json.xml_content;
const filename = items[0].json.filename;
const orderCount = items[0].json.orderCount;

// Convert to base64
const base64Data = Buffer.from(xmlContent, 'utf-8').toString('base64');

return [{
  json: {
    filename: filename + '.xml',
    orderCount: orderCount,
    base64Content: base64Data
  }
}];
```

---

## Common Pitfalls and Solutions

### Pitfall 1: `doc_n` Not Being 10 Digits

**Error**: NAP rejects file with "doc_n should be 10 digits"

**Cause**: Using alphanumeric IDs or short numeric IDs

**Solution**: Always pad with leading zeros:
```javascript
function formatDocN(value) {
  return String(value).padStart(10, '0');
}
// 758379 → "0000758379"
```

### Pitfall 2: `doc_n` Must Be Integer Type

**Error**: XSD validation fails on doc_n

**Cause**: Using alphanumeric transaction IDs (e.g., Stripe charge IDs like "ch_3Svff1Gb3j")

**Solution**: Use numeric values only:
- For bookings: Use numeric booking ID
- For other payments: Use Unix timestamp (already 10 digits)

```javascript
// Bad: "ch_3Svff1Gb3j" (alphanumeric)
// Good: "1738339200" (timestamp)
// Good: "0000758379" (padded booking ID)
```

### Pitfall 3: Email Attachment Issues

**Error**: "'content' is not valid in attachment" with n8n's native email nodes

**Cause**: Some email nodes have bugs with binary attachments

**Solution**: Use HTTP Request node directly with email API:

```javascript
// For Brevo/SendinBlue:
{
  "sender": { "email": "you@domain.com" },
  "to": [{ "email": "accountant@domain.com" }],
  "subject": "NAP Audit XML",
  "textContent": "Please find attached...",
  "attachment": [{
    "name": "NAP_Audit_2026_01.xml",
    "content": "{{base64Content}}"  // Base64 string, not binary
  }]
}
```

### Pitfall 4: VAT Calculation Direction

**Error**: VAT amounts don't match expected values

**Cause**: Calculating VAT by adding to subtotal instead of extracting from total

**Solution**: Bulgarian prices typically INCLUDE VAT. Extract it:
```javascript
// WRONG: Adding VAT to subtotal
const vat = subtotal * 0.20;
const total = subtotal + vat;

// RIGHT: Extracting VAT from total (price includes VAT)
const subtotal = total / 1.20;
const vat = total - subtotal;
```

### Pitfall 5: Missing Payments (eAccount, Gift Cards, etc.)

**Error**: Some payments in your payment processor don't match any bookings

**Cause**: Virtual wallet top-ups, gift card purchases, etc. have no booking

**Solution**: Include ALL paid charges, not just matched ones:
```javascript
// After matching bookings, find unmatched charges
const unmatchedCharges = charges.filter(c => !matchedChargeIds.has(c.id));

// Create entries for these too
const unmatchedEntries = unmatchedCharges.map(charge => ({
  type: 'eaccount',
  booking_id: String(charge.created),  // Use timestamp
  name: charge.description || 'Account Top-up',
  // ... rest of fields
}));
```

### Pitfall 6: Element Order Matters

**Error**: XSD validation fails even though all elements are present

**Cause**: XML elements in wrong order (XSD uses `xs:sequence`)

**Solution**: Follow exact element order from XSD schema. The order in this guide is correct.

---

## Testing and Validation

### Local XSD Validation

Before submitting to NAP, validate your XML locally:

```bash
# Install xmllint (if not present)
# macOS: brew install libxml2
# Ubuntu: sudo apt-get install libxml2-utils

# Validate
xmllint --schema dec_audit.xsd your_file.xml --noout

# Expected output: "your_file.xml validates"
```

### Test XML Example

Save this as `test_nap_audit.xml` and validate:

```xml
<?xml version="1.0" encoding="windows-1251"?>
<audit>
  <eik>123456789</eik>
  <e_shop_n>RF0000001</e_shop_n>
  <domain_name>example.com</domain_name>
  <e_shop_type>1</e_shop_type>
  <creation_date>2026-02-10</creation_date>
  <mon>01</mon>
  <god>2026</god>
  <order>
    <orderenum>
      <ord_n>12345</ord_n>
      <ord_d>2026-01-15</ord_d>
      <doc_n>0000012345</doc_n>
      <doc_date>2026-01-15</doc_date>
      <art>
        <artenum>
          <art_name>Service Booking</art_name>
          <art_quant>1.00</art_quant>
          <art_price>41.67</art_price>
          <art_vat_rate>20</art_vat_rate>
          <art_vat>8.33</art_vat>
          <art_sum>50.00</art_sum>
        </artenum>
      </art>
      <ord_total1>41.67</ord_total1>
      <ord_disc>0.00</ord_disc>
      <ord_vat>8.33</ord_vat>
      <ord_total2>50.00</ord_total2>
      <paym>2</paym>
      <trans_n>txn_example123</trans_n>
    </orderenum>
  </order>
  <r_ord>0</r_ord>
  <r_total>0.00</r_total>
</audit>
```

### Validation Checklist

Before submitting to NAP, verify:

- [ ] All `doc_n` values are exactly 10 digits
- [ ] All `doc_n` values contain only numbers (no letters)
- [ ] Date format is `YYYY-MM-DD`
- [ ] `paym` is integer (1, 2, 3, or 4)
- [ ] VAT amounts are calculated correctly (20% of subtotal)
- [ ] `art_vat_rate` is integer 20 (not "20" or 20.00)
- [ ] XML encoding declaration says `windows-1251`
- [ ] No special characters break XML (use `escapeXml()`)
- [ ] `r_ord` and `r_total` are present at the end

---

## Email Delivery

### Using HTTP Request with Brevo API

Native email nodes in n8n may have issues with attachments. Use HTTP Request:

**Node Configuration:**
- Method: POST
- URL: `https://api.brevo.com/v3/smtp/email`
- Headers:
  - `api-key`: Your Brevo API key
  - `Content-Type`: application/json

**Body (JSON):**
```javascript
{
  "sender": {
    "email": "noreply@yourdomain.com",
    "name": "Your Company"
  },
  "to": [{
    "email": "accountant@example.com"
  }],
  "subject": "NAP Audit XML - {{month}}/{{year}}",
  "textContent": "Please find attached the NAP audit file.\n\nOrders: {{orderCount}}",
  "attachment": [{
    "name": "{{filename}}",
    "content": "{{base64Content}}"
  }]
}
```

### Alternative: SendGrid, Mailgun, etc.

Similar approach works with other email APIs. Key points:
- Use base64 encoded content
- Include proper filename with .xml extension
- Set correct Content-Type headers

---

## Troubleshooting Guide

| Error | Cause | Solution |
|-------|-------|----------|
| "XSD validation error" | Invalid XML structure | Validate locally with xmllint |
| "doc_n should be 10 digits" | Short or alphanumeric doc_n | Use `padStart(10, '0')` |
| "Invalid element" | Wrong element order | Follow XSD sequence exactly |
| "Connection refused" (API) | Wrong API endpoint | Check API documentation |
| "401 Unauthorized" | Invalid API credentials | Refresh tokens/keys |
| "Empty response" | No data in date range | Verify date filters |
| "Binary attachment error" | Email node bug | Use HTTP Request instead |

---

## Resources

### Official NAP (National Revenue Agency) Links

#### Portal & General
- **NAP Portal (Login)**: https://portal.nra.bg
- **NAP Main Website**: https://nra.bg
- **NAP Technical Support**: https://nra.bg/wps/portal/nra/kontakti

#### Audit File Submission & Specifications
- **Submit Standardized Audit File (Service Page)**: https://nra.bg/wps/wcm/connect/agency/site/uslugi/podavane-na-standartiziran-oditorski-fail
- **E-shop Data Submission Specification**: https://nra.bg/wps/portal/nra/Programni-produkti/Specifikaciq-za-podavane-na-danni/e_magazini
- **E-shop Registry Search**: https://inetdec.nra.bg/eservices/public/home.html

#### XSD Schema & SAF-T Documentation
- **XSD Schema for Bulgarian SAF-T**: https://nra.bg/wps/portal/nra/proekti/sistema-za-schetovodno-otchitane/dokumenti-saf-t
- **SAF-T Project Landing Page**: https://nra.bg/wps/portal/nra/proekti/sistema-za-schetovodno-otchitane/sistema-za-schetovodno-otchitane

> **Note**: SAF-T (Standard Audit File for Tax) becomes mandatory from 2026 for selected larger taxpayers. The XML format is conceptually similar to the H-18 audit file.

#### Schema Updates & News
- **XSD Schema Changes Announcement**: https://kik-info.com/novini/nap/Promyana-v-XSD-shemata-za-podavane-na-standartiziran.13714.php
- **Schema Changes Details**: https://news.inbalance.bg/institucii/nap-noi-nsi-novini/promeni-v-xsd-shemata-za-podavane-na-standartiziran-oditorski-fayl

---

### Third-Party Tools & Validators

#### Online XML Validator
- **NAP Ready - XML Validator**: https://napready.bg/en/nap-validator/
  - Upload and validate XML against official NRA XSD
  - Get detailed error messages
  - Can auto-generate XML from e-commerce platforms (WooCommerce, OpenCart, PrestaShop, Shopify)
- **NAP Ready - XML Audit File Info**: https://napready.bg/en/xml-oditorski-fail-nap/

#### Explanatory Resources (Guides)
- **Take a NAP - Audit XML Guide (English)**: https://takeanap.bg/en/audit-xml-file-nap-reporting/
- **Take a NAP - Audit XML Guide (Bulgarian)**: https://takeanap.bg/%D0%BE%D0%B4%D0%B8%D1%82%D0%BE%D1%80%D1%81%D0%BA%D0%B8-xml-%D1%84%D0%B0%D0%B9%D0%BB-%D0%BE%D1%82%D1%87%D0%B8%D1%82%D0%B0%D0%BD%D0%B5-%D0%BD%D0%B0%D0%BF/
- **inv.bg - What is XML Audit File**: https://help.inv.bg/books/import-i-eksport-na-danni/page/kakvo-e-xml-oditorski-fail-i-kak-se-eksportira

---

### Developer Resources

#### SAF-T Schema (For Future Compatibility)
- **GitHub - SAF-T Bulgarian Schema**: https://github.com/g-vvv/SAF-T
  - Contains language-specific schema definition files (C#, Go, Java, Rust, C)
  - Generated from the Bulgarian NRA XSD

#### n8n Documentation
- **n8n Documentation**: https://docs.n8n.io
- **n8n Code Node Reference**: https://docs.n8n.io/code/

---

### Payment & Email APIs

- **Stripe API Documentation**: https://stripe.com/docs/api
- **PayPal API Documentation**: https://developer.paypal.com/docs/api/
- **Brevo (SendinBlue) API**: https://developers.brevo.com
- **SendGrid API**: https://docs.sendgrid.com/api-reference

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-02-12 | Initial release |

---

## License

This guide is provided as-is for educational purposes. Adapt it to your specific business needs and always verify compliance with current NAP requirements.

---

*Created with assistance from Claude Code (Anthropic)*
