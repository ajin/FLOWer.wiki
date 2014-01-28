# Definition 
The Crontab is FLOWer internal time-based scheduler that executes pre-defined activities (eg. force completion) at specific dates and times. 

|COLUMN | Definition |
|-------------|-------------|
| CLASS_ID | Reference to the [BASECLASS] (BASECLASS) table. Default the CLASS_NAME is  _cron_ |
| OBJECT_ID | Unique identifier of the cronjob |
| DUE_AT | The due date and time |
| TYPE | |
| STATUS | So far only only available status are 0, 1 and 2 |
| REF_CLASS_ID | Unique identifier of the case type being defined |
| REF_OBJECT_ID | Unique identifier of a case within the same case type |
| IDENT_CLASS_ID | Reference to the IDENT table|
| IDENT_ID |  The Reference to the IDENT table |
| INT_VAL_1 | In combination with ref_class_id it defines the executed role as noted in the ROLES table |
| INT_VAL_2 | |
| STR_VAL_1 | |
| STR_VAL_2 | |
| CMD | |