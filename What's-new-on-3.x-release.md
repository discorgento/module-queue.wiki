What's new on 3.x release
 - queue management admin grid (instead of the old raw _var/log/discorgento_queue.log_);
 - "result" field on grid above to see the output of jobs (including exception messages on failed ones);
 - auto retry failed jobs (3 tries by default, configurable through the new [admin settings](https://github.com/discorgento/module-queue/wiki/Admin-config-settings));
 - auto cleanup of old jobs (30 days for failed ones and 7 days for success ones by default, but also [configurable via admin](https://github.com/discorgento/module-queue/wiki/Admin-config-settings));
 - manual retry through the grid whenever you want;
 - manul cancel/cleanup through the grid whenever you want;
 - no more use of custom Helpers as [they aren't recommended](https://devdocs.magento.com/mftf/docs/custom-helpers.html) (except the old `$queueHelper` for retrocompatibility purposes);
 - jobs grouping for easily distinguish them;
 - 100% retrocompatible with older releases, so we don't break yours neither ours stores 😬
