# Operations Overview: Example Trading Co. (synthetic)

> SYNTHETIC SAMPLE. This document is fictional and was written for testing MJ Enterprise DNA AI skills. Any resemblance to real organisations, systems or people is coincidental. It contains no customer data.

## Order Management

Orders are captured in OrderHub by the Sales team. OrderHub is a SaaS application.
Confirmed orders are sent nightly from OrderHub to FinCore as a CSV file over SFTP.
Orders over 10,000 EUR must be approved by a Finance Manager before they are released to the warehouse.

## Finance

The ERP is FinCore v8, hosted on-premises. The vendor ends support for FinCore v8 in 2027.
Invoices are generated in FinCore after the warehouse confirms dispatch.
Collections are tracked in an Excel workbook maintained by the Finance team.

## Warehouse

The warehouse picks released orders within 24 hours using StockPoint.
Dispatch confirmations are re-keyed manually from StockPoint into FinCore by Finance clerks, which causes delays of up to two days.

## Goals for next year

- Reduce the order-to-invoice cycle time.
- Remove manual re-keying between StockPoint and FinCore.
- Decide the future of FinCore before end of vendor support.

Migration of historical invoices is out of scope for the first phase.
