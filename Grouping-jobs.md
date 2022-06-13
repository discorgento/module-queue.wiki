Now (since v3.1) you can also optionally group your jobs by giving them an identifier. That way you can know easily what is happening with jobs of service x or y whenever you want.

To use this feature, instead of the default [`->append(...$params)`](https://github.com/discorgento/module-queue#usage-%EF%B8%8F) method, you can use the brand new `->appendToGroup("groupd_identifier", ...$params)` one, like this:

```php
<?php declare(strict_types=1);

namespace YourCompany\YourModule\Observer;

use Discorgento\Queue\Api\QueueManagementInterface;
use Magento\Framework\Event;

class ProductSaveAfter implements Event\ObserverInterface
{
    private QueueManagementInterface $queueManagement;

    public function __construct(
        QueueManagementInterface $queueManagement
    ) {
        $this->queueManagement = $queueManagement;
    }

    /** @inheritDoc */
    public function execute(Event\Observer $observer) {
        $this->queueManagement->appendToGroup(
            'pim', // specify a group for easier identification later on grid
            \YourCompany\YourModule\Job\SyncProduct::class,
            $observer->getProduct()->getId()
        );
    }
}
```

With that, you'll be able to filter the jobs per service on [queue management grid](https://github.com/discorgento/module-queue/wiki/Managing-the-queue) later:  
![image](https://user-images.githubusercontent.com/4603111/173461876-ec28cdbe-a504-4507-8e62-56fb2955ee47.png)

