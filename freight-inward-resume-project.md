# Freight Inward OCR Invoice Validation Platform

**Role:** Developer/Owner — designed and built an automated invoice validation and SAP posting system for Mahindra's Freight Inward (IUTN) process.

## What it does
- Extracts structured data from scanned freight invoices (MLL Tax Invoice + LR Receipt) using Azure Document Intelligence OCR.
- Validates extracted data across 4 dimensions — GSTIN, charges vs. Rate Master contract, invoice vs. LR Receipt cross-check, vendor invoice cross-check — using a mix of deterministic rules and an LLM for ambiguous/OCR-noise cases.
- Auto-generates SAP posting Excel entries, grouped by plant location and date, ready for accounting upload.
- Emails validation results and discrepancy reports automatically to the relevant plant/MIBS/MLL teams.
- Integrates with SharePoint (Microsoft Graph API) for master data and document storage, GCP Firestore for audit logging, and GCS for archival.

## Tech stack
FastAPI (Python) · Azure Document Intelligence · LLM-based validation · Microsoft Graph API (SharePoint) · Google Cloud Run · Firestore · Cloud Storage · openpyxl

## Impact
- Eliminated manual, invoice-by-invoice cross-checking against rate contracts across 7+ plant locations.
- Estimated ~500 hours/₹20,000 in manual-effort savings from automated validation and SAP posting generation.
- Reduced invoice-processing turnaround from manual hours to automated minutes, with a full audit trail per invoice.
