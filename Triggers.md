Note: [In a BEFORE trigger, the NEW value for an AUTO_INCREMENT column is 0, not the sequence number that is generated automatically when the new row actually is inserted.](https://dev.mysql.com/doc/refman/5.5/en/trigger-syntax.html)


## lead trigger:
<code><pre>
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
</code>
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