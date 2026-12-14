# PTCSC.VECReporting

This demo building block uses the Vuforia Expert Capture API to display procedures, sessions, and step statistics in ThingWorx. It includes list views, session details, and charts for procedures, users, and individual steps.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.VECReporting/releases/tag/v1.0.0) · [User manual](https://github.com/Velotic-Field/PTCSC.VECReporting/releases/download/v1.0.0/PTCSC.VECReporting_V1.0.0_UserManual.docx)

## Requirements

The manual documents ThingWorx 9.5.0 and PTC Common Building Blocks and Solution Framework 9.5.0 b04. You need an Expert Capture organization ID and an API key authorized to read its reporting data. This sample is for demonstration use.

## Install and try the reports

1. Install the PTC base common building blocks, then import `PTCSC.VECReporting_V1.0.0_Export.xml` using Composer.
2. On `PTCSC.VECReporting.Manager`, configure the organization ID and API key.
3. Open `PTCSC.VECReporting.ProceduresList_MU` or `PTCSC.VECReporting.SessionsList_MU`. Select a date range and status, then choose **Go** to load the results.
4. To inspect an individual session, select a session with a valid serial number and choose **View details**.

## Report views

| Mashup | What it shows |
| --- | --- |
| `PTCSC.VECReporting.ProceduresCharts_MU` | Step outcomes and session counts grouped by user for a procedure. |
| `PTCSC.VECReporting.UserCharts_MU` | Step outcomes, session counts, duration, and completion for one user. |
| `PTCSC.VECReporting.OverviewCharts_MU` | Duration and step statistics across selected procedures. |
| `PTCSC.VECReporting.StepDetailCharts_MU` | Passed and failed outcomes grouped by step number. |

For examples you can adapt to your own reports, see `PTCSC.VECReporting.Management_TS` and the service tables in the manual.

## Authors

- Dumitru Zanfir, UI design
- Stefan Neagu, ThingWorx development

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
