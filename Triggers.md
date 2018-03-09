## lead trigger:
<code><pre>
IF (NEW.form_id = 10) THEN

 IF(NEW.user_agent = "API") THEN
   SET @manual=0;
 ELSE
   SET @manual=1;  
 END IF;
 
 INSERT INTO `kjhk_music` (id, timestamp, manual) VALUES(NEW.id, NEW.date_created, @manual) ON DUPLICATE KEY UPDATE    
timestamp=NEW.date_created, manual=@manual;

END IF;


</pre>
</code>
Column titles:
<pre>
id	central_time	song	album	artist	rotation	program	timestamp	djrealname	djname	manual
</pre>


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
