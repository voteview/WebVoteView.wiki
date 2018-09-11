# Updating biographical info with new data from the Bioguide
To update __any__ of these fields -- `biography`, `born`, `died`, `bioname` -- automatically with new information from the Bioguide: Install the voteview_ingestion project, and run vvcli. 
```bash
cd /usr/scripts/voteview_ingestion/
venv/bin/vvcli update-bios # Bioguide IDs, such as A12345 B34567. Space-separated.
```