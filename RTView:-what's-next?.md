I'm excited to unveil some details about the brand new RTView.

## TL;DR:

1. It is here **out-of-the-box**.
2. Improved web page: new design, lightning-fast rendering.
3. New configuration: now as simple as it can be.
4. Easier start: one single CLI argument, no more static dir.

## Out-of-the-box

The new tracing infrastructure for the Cardano node is on the way. Now all the logging and monitoring features are moved from `cardano-node` to a separate application `cardano-tracer`. As a result, `cardano-node` has a simpler configuration and becomes more lightweight: it only forwards different information to `cardano-tracer`. And `cardano-tracer` handles this information in many ways: writes items in the log files, shows the web page with EKG metrics, etc. And since RTView is a monitoring service, now it is a part of `cardano-tracer` program too.

That's why RTView is available out-of-the-box: you will have installed `cardano-tracer`, so just add one single line in its configuration - and RTView is here.

## Improved web page

The new web page is here:

1. Fewer control elements - better UX.
2. New tab "Health" was added: node's health overview.
3. Now UI works properly on small screens.

Let me show you some screenshots.

By default, when `cardano-tracer` isn't connected to any nodes, the page is empty:

![1](https://i.imgur.com/MVsYpXo.png)

The default tab now is "Health": the most important information in one place:

![2](https://i.imgur.com/8OqChFQ.png)

Each node's panel can be collapsed:

![3](https://i.imgur.com/uoUg931.png)

Icons help reading parameters:

![4](https://i.imgur.com/f5zh0Yj.png)

## Simpler configuration

Since RTView is a part of `cardano-tracer`, it can be enabled by one single line in one configuration file. And this configuration file contains all the logging/monitoring-related settings in a straightforward form. Now it is as simple as it can be.

## Easier start

The previous version of RTView has a lot of CLI arguments, but now there is only one argument - a path to the configuration file. Moreover, there is no more separate directory for the static web content - all we need is now a part of RTView itself (or, more precisely, a part of the `cardano-tracer` program).