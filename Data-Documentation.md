This is documentation for the data in the Voteview Database. Each section is a collection, each collection has all of the possible fields a document can have as a list, and each of the subdocuments is a sublist.

voteview_rollcalls
==============
* `action_time`
* `amendment`
* `amendment_author`
* `amendment_num`
* `bill`
* `chamber`
* `clerk_rollnumber`
* `clerk_url`
* `codes`
* `committee`
* `congress`
* `congress_url`
* `congress_year`
* `count`
* `date`
* `date_chamber_rollnumber`
* `description`
* `document`
* `id`
* `key_flags`
* `legis_num`
* `majority`
* `majority_requirement`
* `modify_date`
* `nay_count`
* `nominate`
* `party_vote_counts`
* `percent_support`
* `question`
* `rollnumber`
* `session`
* `short_description`
* `sponsor`
* `tie_breaker`
* `title_description`
* `vote_correction`
* `vote_counts`
* `vote_desc`
* `vote_document_text`
* `vote_question`
* `vote_question_text`
* `vote_result`
* `vote_result_text`
* `vote_title`
* `vote_totals`
* `vote_type`
* `votes`
* `yea_count`

voteview_members
==============
* `biography`
* `bioguide_id`
* `bioname`
* `born`
* `chamber`
* `congress`
* `congresses`
* `died`
* `district_code`
* `elected_house`
* `elected_senate`
* `fname`
* `icpsr`
* `id`
* `name`
* `nominate`
* `party_code`
* `person_id`
* `served_as_speaker`
* `state_abbrev`
* `twitter`
* `website`
* `wiki`
* `wiki_status`

voteview_parties
==============
* `briefName`
* `colorScheme`
* `count`
* `fullName`
* `id`
* `maxCongress`
* `minCongress`
* `noun`
* `partyDesc`
* `partyname`
* `pluralNoun`

voteview_metadata
==============
* `nominate`
* `time`

The list of all keys in a collection is created by `/usr/scripts/documentation/documentDb.py` but this whole document could be created in that way but I didn't bother looping over and finding sub-documents. We could also look at [variety](https://github.com/variety/variety) as a way to track the structure of the db.
