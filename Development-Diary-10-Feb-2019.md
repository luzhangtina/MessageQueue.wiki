Today I am going to test the pull and delete methods.

First, I am going to push three messages to myQueue1.fifo, which are "hello", "world" and "java".

Then I pull 3 messages from AWS console to check if messages are in queue as expected. 
![](images/aws_pull_on_console)

The pull method is as follow:
```
@Override
    public Message pull(String queueUrl, Integer... visibilityTimeout) {
        Message message = null;
        AmazonSQS sqsClient = getSqsClient();

        ReceiveMessageRequest receiveMessageRequest = new ReceiveMessageRequest()
                .withQueueUrl(queueUrl)
                .withMaxNumberOfMessages(1);
        if (visibilityTimeout.length == 1) {
            receiveMessageRequest.setVisibilityTimeout(visibilityTimeout[0]);
        }

        List<com.amazonaws.services.sqs.model.Message> messageResults = sqsClient.receiveMessage(receiveMessageRequest).getMessages();
        for (com.amazonaws.services.sqs.model.Message messageFromResult : messageResults) {
            String messageReceiptHandle = messageFromResult.getReceiptHandle();
            String messageData = messageFromResult.getBody();
            message = new Message(messageData);
            message.setReceiptHandle(messageReceiptHandle);
        }

        return message;
    }
```
The main method is similar to the last Wiki. The only difference is that 
```
        Message message = queueService.pull("https://sqs.us-east-2.amazonaws.com/xxxxxxxx/MyQueue1.fifo", 10);
        System.out.println(message.toString());
```
And I got the message!

Then I test the delete method.

The delete method is as follow:
```
    @Override
    public boolean delete(String queueUrl, String receiptHandle) {
        AmazonSQS sqsClient = getSqsClient();
        sqsClient.deleteMessage(queueUrl, receiptHandle);
        return true;
    }
```
The the following code to main method 
```
        System.out.println("delete " + message.getData());
        queueService.delete("https://sqs.us-east-2.amazonaws.com/xxxx/MyQueue1.fifo", 
        message.getReceiptHandle());
```
Here we go, the message is successfully deleted!
![](images/aws_delete)