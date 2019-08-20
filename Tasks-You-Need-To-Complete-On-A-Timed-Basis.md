## Automated

Automated jobs are kept in the `voteview` user's `crontab`. To edit, run `sudo crontab -e -u voteview`.


## Manual

### Every Special Election / New Congressperson
- Wait until congressperson appears, having voted
- Scrape photo for the newly elected: See the [voteview/member_photos](https://github.com/voteview/member_photos) repository for information.

### Every Year
- Update the Wiki page for libraries and dependencies, evaluate whether any libraries require upgrades
- Ensure that the US state boundaries have not changed since last time, and if they have, regenerate **/static/json/states_all.json**.
- Ensure that even if boundaries have not changed, that the boundaries listed in **/static/json/states_all.json** are not "expired" (this will result in a blank map appearing for the party control map).

### Every Election
- Follow the procedures above for member photos.
- Make sure the district geometry is not expired; in Mongo, this is `use district_geog` followed by `db.districts.updateMany({"properties.endcong": OLD_CONGRESS_NUMBER}, {"$set": {"properties.endcong": NumberInt(NEW_CONGRESS_NUMBER)}})`. Note that this must be done on both production and development servers. If the geometry is expired, ingest new geometry (TODO)
- As soon as the new congress votes, run a full UPDATE script to ensure data is generated for the new congress.
- Manually check **/static/config.json** to see that the maximum congress number has updated.
- Optionally, manually update the fallback maximum congress number (used when the above config file cannot be read) by running `grep -rnw ./model -e '116'` and checking places where it is used.
- If data is out of sync, or if there are any transition issues, edit **/views/header.tpl** to set `transition_alert = 1` to display a banner alerting people there may be some data integrity issues during the transition.

### Every Presidential Election
- If the Vice President has changed or is vacant since the previous election, update the "Control of Vice Presidency" code in **/static/js/congress.js**.