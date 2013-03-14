# EC2 hosts

## EC2 host configuration

## EC2 host tuning

### Tune TCP stack

For TCP stack tuning see here:

* http://en.gentoo-wiki.com/wiki/TCP_Tuning
* http://onlamp.com/pub/a/onlamp/2005/11/17/tcp_tuning.html
* http://fasterdata.es.net/TCP-tuning/
 
Simple option for increasing OS TCP buffers:

    sudo sysctl -w net.core.rmem_max="16777216" 
    sudo sysctl -w net.core.wmem_max="16777216"  
    sudo sysctl -w net.ipv4.tcp_rmem="4096 87380 16777216"  
    sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 16777216"  
    sudo sysctl -w net.ipv4.tcp_no_metrics_save=1

