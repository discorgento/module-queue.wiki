As usual, you can run the commands below through `bin/magento` (or even `bin/magerun2`).

 - `discorgento:queue:execute` (or simply di:qu:ex): executes all the pending jobs in queue, and also retry the failed ones below the threshold defined in [admin settings](https://github.com/discorgento/module-queue/wiki/Admin-config-settings);

 - `discorgento:queue:clear` (or simply di:qu:cl): clean the queue completely. We only recommending using this locally for quick tests during development or as last resource if something messes with you production environment (although this never happened to us);