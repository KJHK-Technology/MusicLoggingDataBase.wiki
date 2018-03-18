Gravity Forms stores data in wordpress in two tables (that we are concerned with anyway. There are actually many tables, and it took a decent amount of research to find the tables yeah tables turned out to be plural that contained the information about logging music we are interested in.).

## **Table 1**: `wp_rg_lead`

Every time a form is submitted, this table stores general information about the entry, not any question answers. Each form has a unique id: `form_id`. In the case of the music logging form, its id is `10`.

There are many more completely pointless columns in an entry in wp_rg_lead, but outlined below is an example entry into this database of _relevant fields_:

<pre>id      form_id    created_date          user_agent
490229  10         2018-03-08 19:05:33   API</pre>

Literally the only useful information we get out of this database is the created_date and the user_agent (which is either "API" or some long computer name indicating if it was logged through the api(automatically) or manually). Our tie in to the other table containing the information we care about in `wp_rg_lead_detail` is the `id` value. `id` refers to a form submital instance.

## **Table 2**: `wp_rg_lead_detail`

**Every** field of **every** form of **every** gravity form submission ever is a separate entry (yes, this table is insanely big and has over 1.92 million entries as of this writing). We have already discussed that the music logging form is form_id 10. Each question in a form has a question number which is entered in the database rather than the question text. For the music logging form, we have the following:
* 6 : **Rotation?** values:
  * "Everything Other Than Rotation"
  * "Rotation"
* 2 : **Artist** values:
  * string
* 3 : **Album** values:
  * string
* 4 : **Song** values:
  * string
<pre>
lead_id   form_id    field_number  value
490229    10         4             Fight For Your Right
490229    10         3             [NA]
490229    10         2             Beastie Boys
490229    10         6             Everything Other Than Rotation
</pre>

As you can see, there are 4 entries for each song logged, all tied together by their `lead_id`.

## Views:
Originally, to easily query information about what was logged, we created views (virtual, computed tables) to transform the data in these tables into something more useful to us and music specific.

<code>
VIEW `music_log2` AS select `wp_rg_lead_detail`.`field_number` AS `field_number`,`wp_rg_lead_detail`.`value` AS `value`,convert_tz(`wp_rg_lead`.`date_created`,'+00:00','-06:00') AS `central_time`,`wp_rg_lead`.`user_agent` AS `user_agent`,`wp_rg_lead_detail`.`id` AS `id` from (`wp_rg_lead` join `wp_rg_lead_detail` on((`wp_rg_lead_detail`.`lead_id` = `wp_rg_lead`.`id`))) where (`wp_rg_lead`.`form_id` = 10) order by convert_tz(`wp_rg_lead`.`date_created`,'+00:00','-06:00') desc
</code>
Note:
At the time of the above view creation, no timezone where installed in our mysql instance so we could only use hard offsets in convert_tz, which were obviously sometimes wrong due to day light spendings. I have since contacted support and they have installed all the timezones so convert_tz can convert between actual timezones (like 'CST6CDT') instead of offsets. With the creation of the new music table you will read about in future sections, all play times have correctly recorded central times in this table from the beginning of time (2011).  

The above MYSQL code created a fake table with the following columns:
<pre>
field_number  value                           central_time           user_agent (id)
6             Everything Other Than Rotation  2018-03-08 13:05:33    API        1921105
2             Beastie Boys                    2018-03-08 13:05:33    API        1921106
</pre>

A second view was created to facilitate in answering the "what's currently playing?" problem. It simply queries the above view renaming columns and selecting only the top 4 entries (song,album,artist, rotation). This works because the above view is sorted `desc`. 

`now_playing` view definition:
<code>
CREATE ALGORITHM=UNDEFINED DEFINER=`kjhkorg`@`localhost` SQL SECURITY DEFINER VIEW `now_playing2` AS select `music_log2`.`field_number` AS `field_number`,`music_log2`.`value` AS `value`,`music_log2`.`central_time` AS `central_time`,`music_log2`.`user_agent` AS `user_agent`,`music_log2`.`id` AS `id` from `music_log2` limit 4
</code>

## Problem
This worked, and all appeared to be well, except it is looking like these views are use a significant amount of the cpu and are perhaps the cause of our 6 second server response time. LOL.
Spoiler alert: As I first thought, these views are not costly. mysql is pretty mature and can handle such complexity with ease. We had caching rules on our site preventing all caching. This was the slowdown, not the views. Removing the views had literally no effect on load times. Nevertheless, the new table to store music IS a much better design since we aren't tightly coupled with gravity forms/views anymore to see our music log info (gravity view caching is one of the reasons for the crazy caching rules we had: the 'now playing' section of our homepage had insanely old cached queries--like from months ago. Since I've turned all caching back on, I have fixed the caching issue by replacing the gravity form query in the side widget with an ajax call which queries our new table every 20 seconds. Not only does this solve the caching issue, but will live update the now playing list without needing a page refresh. 

## Solution
Therefore, the plan is to create a new table (instead of the views) to store song information. Yes, this will use more space, but it is textual and therefore minor. The benefit of this is it also begins to distance us from gravity forms/views. We don't need any of their stuff to insert data into this table or access it.

To do this, the plan is to set MYSQL triggers on both of the aforementioned tables to update/create information in this new table.

The next section ([[kjhk_music|kjhk_music]]) discusses the newly created table to store our music log.

The section after that ([[Triggers|Triggers]]) discusses how to automatically populate this new table from the two table populated by gravity forms submissions (`wp_lead` and `wp_lead_detail` as seen above) 
See the  section to continue reading.

