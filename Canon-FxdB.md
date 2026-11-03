A JavaFX desktop app for migrating data between databases and flat files, regardless of what either side actually is — PostgreSQL, MySQL, SQL Server, Oracle, SQLite, CSV, JSON, or Excel can all be a source or a target. Pick a source, pick a target, review the auto-matched column mapping, run it, get a report.

**Current release:** [v1.0.0](https://github.com/Collinsturi/Canon/releases/tag/v1.0.0)

 ## Where to look                                                                                                                                                                  
                                                                                                                                                                                    
  | I want to... | Go to |                                                                                                                                                          
  |---|---|                                                                                                                                                                         
  | Build it, run it from source, or contribute | [README](https://github.com/Collinsturi/Canon#readme) / [CONTRIBUTING](https://github.com/Collinsturi/Canon/blob/master/CONTRIBUTING.md) |                                                                                                                                                                        
  | Run my first migration | [Getting Started](#getting-your-first-migration-running) below |                                                                                       
  | Connect to a specific database (auth options, drivers, gotchas) | Connection Guides *(coming soon)* |                                                                           
  | Fix a confusing error or unexpected result | Troubleshooting / FAQ *(coming soon)* |                                                                                            
  | Understand the saved mapping profile format | Migration Profile Reference *(coming soon)* |                                                                                     
  | See what's planned next | Roadmap *(coming soon)* |                                                                                                                             
                                                                                                                                                                                    
  The README covers building and contributing; this wiki is for everything else — deeper                                                                                         how-tos, screenshots, and troubleshooting that would clutter the README. 

## Getting your first migration running

1. **Connect source and target.** Pick Database or File on each side. For a database, choose
   the provider and fill in host/port/database (or paste a full JDBC URL) plus credentials.
   SQL Server has extra options here — authentication type, encrypt, trust server certificate.
   Hit **Test Connection** on each side before moving on.
2. **Pick your tables.** Choose which source tables/objects to migrate and name their targets.
3. **Review the mapping.** fxDb auto-matches source columns to target columns by name and type.
   Fix up anything it got wrong directly in the grid, or save the mapping as a profile to reuse
   later.
4. **Run it.** Watch per-table progress, cancel if needed, and see errors as they happen rather
   than finding out at the end.
5. **Read the report.** Row counts per table, any errors, and an exportable summary.

## Project status

All core functionality — JDBC + file adapters, auto-match mapping, the wizard UI, native
Windows packaging — is built and working as of v1.0.0. See the
[CHANGELOG](https://github.com/Collinsturi/Canon/blob/master/CHANGELOG.md) for the full list of
what's shipped.                                                                                                         
                                                                                    