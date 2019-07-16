# kernel 4.18.0-25-lowlatency

## No load

![alt text](latencyfigs/latencyplot.0000.0.png "Latency")

## Heavy load

![alt text](latencyfigs/latencyplot.0000.1.png "Latency")

## No load, CPU setting performance

    sudo cpupower frequency-set --governor performance

![alt text](latencyfigs/latencyplot.0001.0.png "Latency")

## Heavy load, CPU setting performance

    sudo cpupower frequency-set --governor performance
 
![alt text](latencyfigs/latencyplot.0001.1.png "Latency")


## No load, + setlatency 0

    sudo cpupower frequency-set --governor performance
    setlatency 0

![alt text](latencyfigs/latencyplot.0001.0.png "Latency")

## Heavy load, + setlatency 0

    sudo cpupower frequency-set --governor performance
    setlatency 0
 
![alt text](latencyfigs/latencyplot.0001.1.png "Latency")


