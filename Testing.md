Proper automated testing [is on our roadmap](https://github.com/discorgento/module-queue/pull/1), but until then you can quickly test the queue using the [magerun](https://github.com/netz98/n98-magerun2) dev:console like this:
```
bin/magerun2 '$di->create(Discorgento\Queue\Test\Append::class)->append(); exit'
```

This will generate 10 demo jobs (that do nothing, only have a 1 sec delay to make the progress bar gorgeous as it should be) with 50% chance rate of success/failure.

Then you can run them normally with our cli:
```
bin/magento di:qu:ex
```

Result:
![image](https://user-images.githubusercontent.com/4603111/173095718-4db026b5-55e5-4b4f-b1ab-a10d3ba46895.png)
