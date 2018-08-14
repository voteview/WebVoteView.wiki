## Automated

Automated jobs are kept in the `voteview` user's `crontab`. To edit, run `sudo crontab -e -u voteview`.


## Manual

### Every Special Election / New Congressperson
- Scrape photo for the newly elected [No process for this yet]

### Every Year
- Update the Wiki page for libraries and dependencies, evaluate whether any libraries require upgrades
- Ensure that the US state boundaries have not changed since last time, and if they have, regenerate **/static/json/states_all.json**.
- Ensure that even if boundaries have not changed, that the boundaries listed in **/static/json/states_all.json** are not "expired" (this will result in a blank map appearing for the party control map)

### Every Election
- There are some manual places where the current congress is hardcoded. We want to minimize these, but for now: `grep -rnw ./model -e '115'` `grep -rnw ./static/js -e '115'`.
- Follow special election procedures above for each member
- Make sure the district geometry is not expired; in Mongo, this is `use district_geog` followed by `db.districts.updateMany({"properties.endcong": OLD_CONGRESS_NUMBER}, {"$set": {"properties.endcong": NumberInt(NEW_CONGRESS_NUMBER)}})`

### Every Presidential Election
- If the Vice President has changed or is vacant since the previous election, update the "Control of Vice Presidency" code in **/static/js/congress.js**.