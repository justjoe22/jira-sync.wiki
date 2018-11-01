# Using Jira Sync as an ITIL user (those in IT have an ITIL role)
•	Navigate to the Jira Sync module, using the NAV bar

•	ITIL View

•	There are four fields that are currently only visible in the My Jira Tasks view. To enable real-time commenting, set the Sync to Jira equal to true

•	There are 2 methods for syncing comments between Jira and ServiceNow: Full sync and Triggered sync

•	To use the full sync function, change the Sync to Jira column to True

•	Select the Jira project your ticket resides in

•	Copy the ticket Key from Jira to the ServiceNow Jira Key field

•	Note: After refreshing your task list, you’ll see the status of the Jira ticket

•	Now the Jira Sync is setup between the two tickets

•	Open the task in ServiceNow and add a comment

•	Notice, the comment has now been created in Jira

•	Add a comment in Jira and wait up to 15 minutes for the job to run

•	You’ll then see the comment sent from Jira back to ServiceNow

•	To setup a triggered sync instead of a full sync, start by changing the Sync to Jira field to false

•	Configure the Jira Project and Jira Key as before

•	Next navigate to the Trigger Rules under the Jira Sync module

•	Create a new rule

•	Select the Jira Project required for the rule

•	Then select the status you want to pull a comment from

•	Click Submit

•	Now when the Jira ticket moves to In Progress for the associated project, the latest comment from Jira will be added to ServiceNow

•	Only the latest comment from Jira will be retrieved in ServiceNow
 