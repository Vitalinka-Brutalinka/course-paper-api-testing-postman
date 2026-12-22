# ClickUp API tests in Postman

A Postman collection that takes one task through its whole life in the [ClickUp API](https://developer.clickup.com/). I tested the same API in [Python with pytest](https://github.com/Vitalinka-Brutalinka/final-course-paper-api-testing) to compare the two tools.

## What is tested

| Step | Request | Checks |
|---|---|---|
| 1 | Get all tasks | status, content type, response time |
| 2 | Create a task | status, content type, response time, ID and name returned |
| 3 | Get the task | status |
| 4 | Update the task | status, new name returned, ID unchanged |
| 5 | Delete the task | status, response time |

Step 2 saves the task ID to the environment, and the next steps use it. Run the collection in order.

## Run it

1. Import both JSON files into Postman and select the imported environment.
2. Set `auth_api_key` to your ClickUp personal API token. Use the current value, so the token is not exported.
3. Set `list_id_static` to the ID of a list you own.
4. Open the collection and click **Run**.
