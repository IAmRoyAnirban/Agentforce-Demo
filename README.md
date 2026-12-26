# Agentforce Demo: Web-to-Lead contact page

A clean contact form that sends website enquiries straight into Salesforce as leads. I created it for an Agentforce demo.

## What it does

- Collects contact, company and enquiry details in a simple form
- Creates a lead in Salesforce through the standard Web-to-Lead service
- Shows a thank-you page after the form is sent

## Files

| File | Purpose |
|---|---|
| `index.html` | The contact form |
| `thank-you.html` | The page visitors see after sending the form |

## How to use it with your own Salesforce org

1. In Salesforce Setup, search for **Web-to-Lead** and generate a form.
2. In `index.html`, replace the form address, organization ID and custom field IDs with your own.
3. Set `retURL` to the address of your own thank-you page.
4. Host both files on any website and send a test enquiry.

## Built with

HTML, CSS and Salesforce Web-to-Lead

---

Created by [Anirban Roy](https://github.com/IAmRoyAnirban)
