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

IF (NEW.field_number = 4) THEN
 @field='song';
 END IF;
 IF (NEW.field_number = 3) THEN
 @field='album';
 END IF;
 IF (NEW.field_number = 2) THEN
 @field='artist';
 END IF;
 IF (NEW.field_number = 6) THEN
 @field='rotation';
 END IF;
 
 IF(NEW.user_agent = "API") THEN
   SET @manual=0;
 ELSE
   SET @manual=1;  
 END IF;
 
 INSERT INTO `kjhk_music` (id, timestamp, manual) VALUES(NEW.id, NEW.date_created, @manual) ON DUPLICATE KEY UPDATE    
timestamp=NEW.date_created, manual=@manual;

END IF;
