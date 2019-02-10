Today I create my AWS account and start learning more to finish the third part of the project -- an adapter for a production queue service.

I read the tutorial of [SQSDeveloperGuide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-getting-started-java.html)
. Then I create a FIFO queue on the AWS console. The name of the queue is MyQueue1.fifo

I wrote the push method as follows:
```
    @Override
    public boolean push(String queueUrl, String... messages) {
        AmazonSQS sqsClient = getSqsClient();

        for (String message : messages) {
            sqsClient.sendMessage(queueUrl, message);
        }
        return true;
    }
```

Then I wrote the main method to test if the push method works well. The main method is as follow:
```
public static void main(String[] args) {
        BasicAWSCredentials bAWSc = new BasicAWSCredentials("access-key", "secret-key");
        final AmazonSQS localSqsClient = AmazonSQSClientBuilder.standard()
                .withRegion(Regions.fromName("us-east-2"))
                .withCredentials(new AWSStaticCredentialsProvider(bAWSc))
                .build();

        SqsQueueService queueService = new SqsQueueService(localSqsClient);
        queueService.push("https://sqs.us-east-2.amazonaws.com/************/MyQueue1.fifo", "hello");
    }
```
The idea is to create a sqsclient, then use the client to create a queueService, then push the message to MyQueue1.fifo which I created on AWS console.

The access-key and secret-key I used my root account ID and password. Then there is the following problem came up:
```
Exception in thread "main" com.amazonaws.services.sqs.model.AmazonSQSException: The security token included in the request is invalid. (Service: AmazonSQS; Status Code: 403; Error Code: InvalidClientTokenId; Request ID: xxxxxxxx-3xx9-5xx5-bxxb-18f6196xxxxx)
```
I googled a bit and realized that I shouldn't use my root account to do it. I should create a user with specified permission to access the AWS API and operate the queue.

Then I created a user on AWS console by reading the [Creating an IAM User in Your AWS Account](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html). The access-key and secret-key were generated subsequently.

Then the main method is as follow:
```
public static void main(String[] args) {
        BasicAWSCredentials bAWSc = new BasicAWSCredentials("user's access-key", "user's secret-key");
        final AmazonSQS localSqsClient = AmazonSQSClientBuilder.standard()
                .withRegion(Regions.fromName("us-east-2"))
                .withCredentials(new AWSStaticCredentialsProvider(bAWSc))
                .build();

        SqsQueueService queueService = new SqsQueueService(localSqsClient);
        queueService.push("https://sqs.us-east-2.amazonaws.com/********/MyQueue1.fifo", "hello");
    }
```

Then the second problem came up:
```
Exception in thread "main" com.amazonaws.services.sqs.model.AmazonSQSException: The request must contain the parameter MessageGroupId. (Service: AmazonSQS; Status Code: 400; Error Code: MissingParameter; Request ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)
```
The reason for the error is that [FIFO queue logic applies only per message group ID. Each message group ID represents a distinct ordered message group within an Amazon SQS queue. For each message group ID, all messages are sent and received in strict order. However, messages with different message group ID values might be sent and received out of order. You must associate a message group ID with a message. If you don't provide a message group ID, the action fails. If you require a single group of ordered messages, provide the same message group ID for messages sent to the FIFO queue.](https://docs.amazonaws.cn/en_us/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)

Then I update the push method as follow:
```
    @Override
    public boolean push(String queueUrl, String... messages) {
        AmazonSQS sqsClient = getSqsClient();

        for (String message : messages) {
            SendMessageRequest messageRequest = new SendMessageRequest()
                    .withQueueUrl(queueUrl)
                    .withMessageBody(message)
                    .withMessageGroupId("messageGroupId1");
            sqsClient.sendMessage(messageRequest);
        }
        return true;
    }
```

Try again, it works!

Now I can see on AWS console that there is one message available in myQueue1.fifo

Tried to insert two more messages! Here is magic!

![](images/aws_push)