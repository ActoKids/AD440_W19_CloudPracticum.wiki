# To create a rule that triggers on a regular schedule

 Open the CloudWatch console at https://console.aws.amazon.com/cloudwatch/.

* In the navigation pane, choose Events, Create ru# le.

* For Event source, choose Schedule.

* Choose Fixed rate of and specify how often the task is to run, or choose Cron expression and specify a cron expression that defines when the task is to be triggered. For more information about cron expression syntax, see Schedule Expressions for Rules.

* For Targets, choose Add Target and choose the AWS service that is to act when an event of the selected type is detected.

* In the other fields in this section, enter information specific to this target type, if any is needed.

For many target types, CloudWatch Events needs permissions to send events to the target. In these cases, **CloudWatch Events can create the IAM role** needed for your event to run:

* To create an IAM role automatically, choose Create a new role for this specific resource.

* To use an IAM role that you created before, choose Use existing role.

* Optionally, repeat steps 5-7 to add another target for this rule.

* Choose Configure details. For Rule definition, type a name and description for the rule.

* Choose Create rule.

# To test your rule

* Open the CloudWatch console at https://console.aws.amazon.com/cloudwatch/.

* In the navigation pane, choose Events, Rules, select the name of the rule that you created, and choose Show metrics for the rule.

* To view the output from your Lambda function, do the following:

* In the navigation pane, choose Logs.

* Select the name of the log group for your Lambda function (/aws/lambda/function-name).

* Select the name of log stream to view the data provided by the function for the instance that you launched.

**(Optional) When you are finished, you can disable the rule.**

* Open the CloudWatch console at https://console.aws.amazon.com/cloudwatch/.

* In the navigation pane, choose Events, Rules.

* Select the rule and choose Actions, Disable.

* When prompted for confirmation, choose Disable.