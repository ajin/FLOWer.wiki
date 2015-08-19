Crontab is FLOWer internal time-based scheduler that executes pre-defined activities (eg. force completion) and role at specific dates and times. 

# Behavior
It has been stated by Perceptive Support Case 00712886 (personal communication, January 29, 2014) that once FLOWer service has started, FLOWer daemon ([FLOWD](FLOWD)) will store the cronjobs from the database into its memory. At this moment, the `crontab` table in FLOWer database will be severed only as a backup mechanism. Any changes on the database will only be affected once the flower server has restarted. It is advisable that removing records from the database only take place once the server has stopped.

The FLOWer deamon will automatically select the earliest due date from the `crontab` table. 

# Configuration
Crontab configuration settings are within a file called `etc/flowrc`. These descriptions are taken from `ServerGuide.pdf` manual.

|Section      | Definition  |
|-------------|-------------|
| cronstartdelay | _NUMBER 1200_ the time in tens of seconds to wait after server startup before executing cron jobs. |
| cronrundelay | _NUMBER 20_ interval in tens of seconds between starting two cronjobs |
| cronresched |_NUMBER 400_ the interval to use w.r.t. the current time intens of seconds when a cronjob has to be rescheduled. |

## SQL Query
As stated earlier, the FLOWer deamon will automatically select the earliest due date from the `crontab` table. In order to perform this selection, it uses pre-defined query in `om.cap` file. 

> I believe it uses this selection query and set the result into the memory. 

```SQL
declare cron_cursor cursor for
	select class_id, object_id, {TOCHAR}due_at, {DATESPEC}), type,
		status, ref_class_id, ref_object_id, ident_class_id, ident_id,
		int_val_1, int_val_2, str_val_1, str_val_2, cmd
	from crontab
	order by due_at;
```

# Table Definition

|COLUMN | Definition |
|-------------|-------------|
| CLASS_ID | Reference to the [BASECLASS] (BASECLASS) table. Default the CLASS_NAME is  _cron_ |
| OBJECT_ID | Unique identifier of the cronjob |
| DUE_AT | The due date and time |
| TYPE | |
| STATUS | So far only available status are: <br>0 - only during insert record<br>1 - forced completion on plan element (right click on plan element -> properties)<br>2 - forced completion within the plan element (sequential)(click on properties icon) |
| REF_CLASS_ID | Unique identifier of the case type being defined |
| REF_OBJECT_ID | Unique identifier of a case within the same case type |
| IDENT_CLASS_ID | Reference to the [IDENT](IDENT) table |
| IDENT_ID |  Reference to the [IDENT](IDENT) table |
| INT_VAL_1 | In combination with REF_CLASS_ID it defines the executed role as noted in the [ROLES](ROLES) table |
| INT_VAL_2 | |
| STR_VAL_1 | |
| STR_VAL_2 | |
| CMD | |