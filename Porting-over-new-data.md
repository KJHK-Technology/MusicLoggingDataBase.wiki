The triggers defined in triggers can be copied and pasted as update triggers rather than insert triggers. Then you can run a dummy update on the tables in phpmyadmin to trigger the trigger on all previous entries.

<pre>
UPDATE `wp_rg_lead_detail` SET form_id = form_id WHERE form_id = 10
</pre>

and 
<pre>
UPDATE `wp_rg_lead` SET form_id = form_id WHERE form_id = 10
</pre>