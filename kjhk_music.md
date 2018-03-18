# About the new table. 

The new table is designed to be as future proof as possible, carrying all relevant information. A query of the columns names (in order) can be received from the following api: [http://kjhk.org/testing/musictablecolumns.php](http://kjhk.org/testing/musictablecolumns.php). At the time of this writing, this is the response:

<pre>["log_id","central_time","song","album","artist","rotation","program","timestamp","djrealname","djname","manual","song_length","auto_inc"]`
</pre>

`log_id`: This field is only useful for importing from the gravity views' tables. Since each piece of information (title, artist, album, rotation, etc) is a separate entry, this "lead_id" (I missnamed in table creation. oh well. I don't care enough to fix. It's fine) is required to be able to update the correct entry. 

`central_time`: This field is computed via a trigger from the `timestamp` field whenever an entry supplies the timestamp field. From UTC/GMT time to CST6CSD time. 

`song album artist`: Obvious.

`rotation`: boolean (0 or 1) indicating whether or not the current song is played from the rotation category.

`program`: currently all are null because no one has provided me with schedule information. This is to be program names like "Latin Lab", "Rotation", "Breakfast for crappy music lobers", etc. 

`timestamp`: The UTC timestamp of when the song is played.

`djrealname djname`: obvious. and null.

`manual`: indicates whether the song was logged manually or automatically through my autologger. See the triggers page on how this information is currently obtained. In the future when the music logger populates this table directly, we can set this value in the query. 

`song_length`: This value is obtainable the the autologger should it send to this table directly. This way, we could acurately display songs rather than displaying the song from an hour ago if idiot dj's don't log their manuals.

`auto_inc`: This is our primary key. Though timestamp should theoretically always be unique, I include this column for straightforward and guaranteed uniqueness.  `log_id` is not our primary key because should our system log to the this table directly rather than go through gravity forms, the lead_id would catch up with an existing entry and incorrectly overwrite it. Therefore, log_id cannot be the primary key and also must be nullable. 

## Future
`music`: This would be a boolean indicating whether or not the entry is music. It may be useful to go ahead and log all entries from Wide Orbit (including the announcements which I currently filter out from triggering the log) and therefore we would need to be able to filter out just the music entries.