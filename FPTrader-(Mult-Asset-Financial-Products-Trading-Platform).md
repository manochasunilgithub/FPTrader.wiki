                                               
Initial this page will be used as scratch pad to write down all services which will be built and help me write down various modes in which trading platform we will be able to use.

   Since this platform will be used for Pre Trading and post trading purposes, so essential to note down all services and how we can manage risk etc..

[Architecture](https://github.com/manochasunilgithub/FPTrader/blob/master/FpTraderHLD.png)

Latency concerns
 Various modes in which it can run
1. Application Process - in memory Fix Engine ( for low latency and let each instance of trading platform/strategy host fix engine within the client.).
2. Out of Process - where Fix engine will be hosted separately.
3. Load Balancing - where we can run multiple instances of Fix engines and send orders to proxy which can send orders to various fix engines, allowing scaling up as number of users increases.


               