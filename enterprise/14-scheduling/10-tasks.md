# Tasks

Use **Tasks** in **Scheduling** to create and track tasks. The grid lists each task's **Subject**, **Employee**, **Status**, **Start Date**, **Due Date**, and **Complete** percentage. Select a column heading to sort by that value. The footer shows the task count and average completion.

![](https://cdn.realsgii2.dev/wise-software-docs/image_7.d5abcdad.png)

## Create a task

1. Open **Tasks** and select **Add** in Scheduling's quick actions. Creating tasks requires the **WriteScheduling** permission.
2. Enter a **Subject** to create the task. You can also choose an active **Employee**, **Status**, and **Priority**; set **Start Date**, **Due Date**, and a **Reminder** date and time; enter **% Complete**; and add a formatted **Description**.

After a task has a subject, changes to its fields are saved automatically. Description changes are saved when you leave the description editor. The **Reminder** and **Priority** are available in the task form but are not columns in the grid.

## Review and update tasks

Select a row to load the task into the form above the grid. Update its fields there; the grid itself is read-only. You need **WriteScheduling** permission for changes to be saved.

To delete a task, select its row and use the **Delete** quick action, then confirm. Deletion requires **DeleteScheduling** permission and may be blocked when the task has related records.

## Task details popup

Opening a task from an employee dashboard displays the **Task** popup. You can update its employee, status, completion percentage, and description, then select **Save**. The popup also displays a **Subject** field, but its Save action does not save changes to the subject; change the subject from the **Tasks** form instead. Employee and status controls are available to users with **WriteScheduling** permission.


