![image](https://user-images.githubusercontent.com/4603111/173088845-11ea425f-fade-479e-a7db-f1c1245e473f.png)

To achieve this behavior in a really simple way, we:
 - use the `discorgento_queue` table on database to store the jobs;
 - use Magento cron to simulate a queue through a minutely scheduled custom crontab;

And.. yeah, this means that there is some seconds of delay between the append and the execution. But no worries, we have plans to add support to RabbitMQ as message consumer ;)