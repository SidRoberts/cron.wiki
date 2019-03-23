The information on this Wiki is for the latest version of [sidroberts/cron](https://github.com/sidroberts/cron).
To access the documentation for previous versions, checkout the appropriate branch in the Git repository.
For example, to access version 1:

```bash
git clone --branch=v1 https://github.com/SidRoberts/cron.wiki.git
```



## Purpose

This library is designed for development workflows that would benefit from having scheduled tasks defined in PHP or at least in the same codebase as the rest of the code.



## Installation

```bash
composer require sidroberts/cron
```

For more information on the available releases, check out the [Changelog](https://github.com/SidRoberts/cron/releases).



## Usage

Cron Jobs are handled by `Sid\Cron\Manager` and it determines which jobs are due at any given time.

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
