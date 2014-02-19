# Restoring publishes
The `csfinit` command enables you to restore publishes to the state according to the status file. The restoration procedure can be performed by using the `-p` parameter. The database tables `publ_data` and `publ_node` will be restored for the given case. The parameter -u allows you to a specific user to perform the restoration. The case is opened in update mode, republished and closed.


For each case instance, perform the following command: `csfinit -i -p <casetype> <instance> -u <user>` 

example `csfinit -i -u flower -p <casetype> <instance>` 
