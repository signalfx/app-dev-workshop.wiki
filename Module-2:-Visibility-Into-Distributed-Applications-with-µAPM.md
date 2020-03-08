The idea of this Module is for you to get an idea how easy it is to auto-instrument your applications and start sending traces to SignalFx.

We will be exploring a selected set of languages for the auto-instrumentation piece but feel free to ask about other supported languages.


## SignalFx µAPM architecture
SignalFx µAPM begins with application instrumentation to capture end-to-end transaction traces from your distributed applications. Trace spans from an application are first sent to the local SignalFx Smart Agent, then to the SignalFx Smart Gateway. The Smart Gateway runs in your environment and acts as a central aggregation point for all trace spans sent from applications that are instrumented for µAPM (see illustration below). In addition to implementing SignalFx’s proprietary tail-based sampling of traces, the Smart Gateway is responsible for generating trace-related metrics and metrics metadata.

![](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/m2-smartgateway.png)

The Smart Gateway can also be clustered to scale up for greater span-processing capacity, as shown below.

![](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/m2-smartgateway-cluster.png)

The tracing metrics and the traces selected for retention are then sent to the SignalFx SaaS platform where they can be explored, visualized and analyzed.

To get started, please proceed with [Lab 1: µAPM Initial Setup](https://github.com/signalfx/app-dev-workshop/wiki/Module-2-Lab-1:-%C2%B5APM-Initial-Setup)