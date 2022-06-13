![image](https://user-images.githubusercontent.com/4603111/173088845-11ea425f-fade-479e-a7db-f1c1245e473f.png)

To achieve this behavior in a really simple way, we:
 - use the `discorgento_queue` table on the database to store the jobs:
![image](https://user-images.githubusercontent.com/4603111/173459417-b2c294ae-6123-4a49-ab6a-316a78eeb704.png)

 - use Magento cron to simulate a queue, running every 5 minutes;

And.. that's it. 

> **DISCLAIMER:** yeah, this means that the jobs don't get executed immediately, but no worries. We have plans to add support to RabbitMQ as a real-time message consumer ;)