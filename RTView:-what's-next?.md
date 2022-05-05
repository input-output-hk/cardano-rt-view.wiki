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

More Grafana-like design. There are some screenshots:

![one](https://user-images.githubusercontent.com/5082435/166672397-c310455a-8d3d-41e6-8b19-e48b345c92fc.png)

![two](https://user-images.githubusercontent.com/5082435/166672548-3c458cc6-3c37-4888-88fb-6696bc19db9f.png)

![three](https://user-images.githubusercontent.com/5082435/166672556-bfbbf71d-2ca9-43bc-9413-1404000ff0a9.png)

![four](https://user-images.githubusercontent.com/5082435/166672570-4dcaeced-3d93-4193-a9ea-859a93a71c49.png)

![five](https://user-images.githubusercontent.com/5082435/166672584-4f5523d3-777f-4eb0-8d1b-96f02b4b6abd.png)

![six](https://user-images.githubusercontent.com/5082435/166883475-8dcf93fb-b8cb-481e-a4a6-74936b411fb4.png)

Please note that UI design is under active development now, some things can - and will! - be changed.

## Simpler configuration

Since RTView is a part of `cardano-tracer`, it can be enabled by one single line in one configuration file. And this configuration file contains all the logging/monitoring-related settings in a straightforward form. Now it is as simple as it can be.

## Easier start

The previous version of RTView has a lot of CLI arguments, but now there is only one argument - a path to the configuration file. Moreover, there is no more separate directory for the static web content - all we need is now a part of RTView itself (or, more precisely, a part of the `cardano-tracer` program).