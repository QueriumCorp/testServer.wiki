# Stalled?
When a test gets queued, it is added into the testSchedule table in the udb database. testScheduler finds all the paths associated with the test and adds them into the testPath table with pending status. testServer on ai00 and ai03 runs these paths. testMonitor oversees the progress of any running tests and updates the status on the testSchedule table. Once all of the paths in a test finish running, testMonitor changes its status to complete. Then testReport sends the result in an email to the author of the test. From time to time testServers on ai00 and ai03 go down and stop running any test paths. Follow the steps to resolve this issue.
1. Verify if testServer is stalled. A good indicator is that a test is in "testing" status in the testSchedule table and all of its paths are in "pending" status in the testPath table.
```
getContDb["testSchedule", {"name"}, {"stableQuestions04April2021"}, {"id", "status"}]
getContDb["testPath", {"schedule_id"}, {theIdFromThePreviousStep}, {"id", "status"}]
```
2. Do Step 2-4 on both ai00 and ai03
```
ssh ai00
```
3. Check the status of testServer. The password of webappuser can be found in the Access spreadsheet
```
sudo systemctl status testServer
```
4. If the service is dead, restart it. Restart it even the status may indicate that it is still alive.
```
sudo systemctl restart testServer
```


# Compatibility of mmaVersion
We have two available test servers. One is on ai00, running Mathematica 11.2. The other on is on ai03, running 12.2. When you schedule a test, you can [configure mmaVersion](https://github.com/QueriumCorp/testScheduler/wiki/Settings). A server with the right mma version will run the test. 

## Scenario 1: Invalid Default mmaVersion
The scheduleTest function in mma has a default mmaVersion of 11.2. If non of the servers have the right mmaVersion. The test will not run. All the tasks in testPath table will have a [pending status](https://github.com/QueriumCorp/testResult/wiki/Check-the-Status-of-Running-Tests).

### Possible Solution 1
1. Update the value of mmaVersion in /CommonCore/qcommon/qccCache.m -> defaultSettings -> ("testSchedule" and "testPath")
2. Reschedule the test
3. Set the status of the old test to "delete" in the testSchedule table

### Possible Solution 2
1. Update the mmaVersion field of the test schedule in testSchedule table and the testPath table

## Scenario 2: Invalid Server Configuration
We can have an invalid mmaVersion in the testServer configuration. This means mma version available on an AI server is different from the value of mmaVersion in the configuration. 

### Possible Solution
1. Update the value of mmaVersion in /home/webappuser/evan/repos/testServer/.env with the available mma version.
2. [Restart the server](https://github.com/QueriumCorp/testServer/wiki/Test-Server-Service)

## Scenario 3: Mathematica got updated
Mathematica got updated to a newer version on an ai server.

### Possible Solution
1. Update the value of mmaVersion in /home/webappuser/evan/repos/testServer/.env with the new mma version.
2. [Restart the server](https://github.com/QueriumCorp/testServer/wiki/Test-Server-Service)

# All licenses are in use/No Tasks
If you see bunch of "All licenses are in use/No Tasks" messages on a test server's log, it just means no test paths for the server in the testPath table

# Connection blocked error to UDB

If an AI server makes 100 failed connections to the mysql server (where the UDB exists), then the server refuses all connections from the AI server. The mysql is configured to allow 100 COUNT_HANDSHAKE_ERRORS. 

You will notice the following symptom on AI servers:
```
Host 'xxx.xxx.xxx.xxx' is blocked because of many connection errors; unblock with 'mysqladmin flush-hosts'
```

This error can fixed by flushing hosts

1. Login as a root user to the mysql server
2. Run the following query
```
   FLUSH HOSTS;
```

## Increase max connection error

If the error keeps happening in frequent bases, fix the underlying cause. Meanwhile, consider increasing the max connection error. Add the following to your MySQL configuration file (my.cnf or my.ini):
```
[mysqld]
max_connect_errors = 1000
```
Restart the mysql server
```
sudo systemctl restart mysql
```

## How to debug
To see all handshake errors on the mysql server, login as a root user

See the max connection error limit
```
SHOW VARIABLES LIKE 'max_connect_errors';
```
To see the error from a specific IP:
```
SELECT IP, COUNT_HANDSHAKE_ERRORS FROM performance_schema.host_cache WHERE IP = 'xxx.xxx.xx.65';
```
