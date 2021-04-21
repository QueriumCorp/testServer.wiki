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
