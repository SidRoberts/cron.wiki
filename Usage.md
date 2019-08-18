Cron Jobs are handled by [`Sid\Cron\Manager`](https://github.com/SidRoberts/cron/blob/2.0.x/src/Manager.php) and it determines which jobs are due at any given time.

```php
$job1 = new \Sid\Cron\Job(
    "* * * * *",
    [
        "task",
        "action",
        "params",
    ]
);

$job2 = new \Sid\Cron\Job(
    "@daily",
    "echo 'hello world'"
);



$cron = new \Sid\Cron\Manager();

$cron->add($job1);
$cron->add($job2);



$dueJobs = $cron->getDueJobs();

foreach ($dueJobs as $job) {
    $data = $job->getData();

    // Do something...
}
```
