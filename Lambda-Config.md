# Lambda Final Configuration

Now everything just needs fully wired up, some permissions need set and we need to revisit the CloudWatch events.

## Lambda Config
Return to your Lambda function, you should now see that there are two triggers added (Alexa Skills Kit and CloudWatch Events), if you don't then something has gone wrong with their configuration.

Scroll down the page and add the Environment variables as described in the [Readme](https://github.com/gscooke/AlexaNissanLeaf), at this point, you won't know your _scheduleEventTargetId_ or the _scheduledEventFunctionArn_.

Further down the page, set the Basic settings Timeout value to 1 minute. Nissan services can be incredibly slow.

Click Save at the top of the page.

## Permissions Config
Return to the AWS console and search for and go to IAM

Select Roles from the left hand menu and select the name of your Role

Click 'Attach Policy' and search for AWS Lambda Full Access. Attach the policy.

