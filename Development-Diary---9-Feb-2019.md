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