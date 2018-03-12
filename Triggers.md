This section explains the process of adding the triggers to the tables we are interested in. If you are lost, read the [[Background | Background ]] section. 


## `wp_rg_lead` trigger:
<pre>
BEGIN
DECLARE manman TINYINT;
IF (NEW.form_id = 10) THEN
 
 IF(NEW.user_agent = "API") THEN
   SET manman = 0;
 ELSE
   SET manman = 1;  
 END IF;
 
 INSERT INTO `kjhk_music` (id,log_id, timestamp, manual) VALUES(NEW.id, NEW.id, NEW.date_created, manman) ON DUPLICATE KEY UPDATE    
timestamp=NEW.date_created, manual=manman;

END IF;
END
</pre>
### Explanation:

In a BEFORE trigger, the NEW value for an AUTO_INCREMENT column is 0, not the sequence number that is generated automatically when the new row actually is inserted [Read here](https://dev.mysql.com/doc/refman/5.5/en/trigger-syntax.html). Therefore, our triggers must live in the AFTER land (immediately after data is entered in the database. BEFORE triggers can modify the data before it is entered. We don't need to do that anyway; we just wanna steal it).
* Surrounding our trigger with BEGIN and END is necessary (I think) for declaring variables inside. There are several different types of variables scopically speaking, but we want the "smallest" as possible since it will change on each data entry.
* If the data being entered belongs to form 10 we care, otherwise, we do nothing. We give no effs. Our variable `manman` indicates if the song was logged manually or not. It is true (1) or false (0). 
* We then insert that information into our new database table `kjhk_music`. We must have the on duplicate key clause in case the trigger(s) from the `wg_lead_detail` happen first and create the entry for this song. It's nondeterministic who gets data first (idk, up to gravity forms peepes). 


Column titles:
<pre>
id	central_time	song	album	artist	rotation	program	timestamp	djrealname	djname	manual
</pre>

## lead detail trigger:
note dynamic sql is not allowed in triggers in this version (5.5) so we have to make separate statements for each. 
<pre>
BEGIN

DECLARE rot TINYINT;
IF(NEW.form_id = 10) THEN

IF (NEW.field_number = 4) THEN
INSERT INTO `kjhk_music` (id, song) VALUES(NEW.lead_id, NEW.value) ON DUPLICATE KEY UPDATE song=NEW.value;

ELSEIF(NEW.field_number = 3) THEN
INSERT INTO `kjhk_music` (id, album) VALUES(NEW.lead_id, NEW.value) ON DUPLICATE KEY UPDATE album=NEW.value;

ELSEIF(NEW.field_number = 2) THEN
INSERT INTO `kjhk_music` (id, artist) VALUES(NEW.lead_id, NEW.value) ON DUPLICATE KEY UPDATE artist=NEW.value;

ELSEIF(NEW.field_number = 6) THEN
 IF(NEW.value = 'Rotation')THEN
  SET rot=1;
 ELSE
  SET rot=0;
 END IF;
 INSERT INTO `kjhk_music` (id, rotation) VALUES(NEW.lead_id, rot) ON DUPLICATE KEY UPDATE rotation=rot;

END IF;
END IF;
END
</pre>

Trigger to have central time field:
this is on the kjhk_music table BEFORE INSERT:
<pre>
SET NEW.central_time = convert_tz(NEW.timestamp, 'UTC', 'CST')
</pre>