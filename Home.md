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

Running `getDueJobs()` without a parameter assumes the current time.
By specifying a time string or a `DateTime` object, you can see the due jobs at a given point in time:

```php
$midnight = new \DateTime("2019-03-21 00:00:00");

$jobsDueAtMidnight = $cron->getDueJobs(
    $midnight
);
```

By design, Cron Job objects can hold any kind of data - strings, arrays, functions, etc;.
You could even mix and match several data types together.

For example, you could store shell commands and run them with `shell_exec()`:

```php
$job = new \Sid\Cron\Job(
    "* * * * *",
    "sh do-something.sh"
);

// ...

foreach ($dueJobs as $job) {
    $data = $job->getData();

    shell_exec(
        $data
    );
}
```

You could wrap your code in a function and execute them when they are due:

```php
$job = new \Sid\Cron\Job(
    "* * * * *",
    function () {
        // ...
    }
);

// ...

foreach ($dueJobs as $job) {
    $data = $job->getData();

    $data();
}
```
