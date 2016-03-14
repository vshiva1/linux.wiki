# Patches usage


## Memory bandwidth monitoring(MBM) usage:

MBM provides OS/VMM a way to monitor
bandwidth from one level of cache to another. The current patches
support L3 external bandwidth monitoring. It supports both 'local
bandwidth' and 'total bandwidth' monitoring for the socket. Local
bandwidth measures the amount of data sent through the memory controller
on the socket and total b/w measures the total system bandwidth.
    
Extending the cache quality of service monitoring(CQM) we add two more
events to the perf infrastructure:

intel_cqm_llc/local_bytes - bytes sent through local socket memory controller
intel_cqm_llc/total_bytes - total L3 external bytes sent
    
The tasks are associated with a Resouce Monitoring ID(RMID) just like in
cqm and OS uses a MSR write to indicate the RMID of the task during
scheduling.

Sample Usage:

1.  To list all the mbm events.

$perf stat list | grep -i cqm 
intel_cqm_llc/local_bytes
intel_cqm_llc/local_bytes
intel_cqm_llc/llc_occupancy - this is the cache quality of service monitoring event.

2.  To monitor a PID PID1.

perf stat -I 1000 -e intel_cqm_llc/local_bytes/ -p PID1

This will monitor the local_bytes event of the PID1 and report once every 1000ms


3.  To monitor a group of PIDs.

$echo PID1 > /sys/fs/cgroup/perf_event/g1/tasks
$echo PID2 > /sys/fs/cgroup/perf_event/g1/tasks
$echo PID3 > /sys/fs/cgroup/perf_event/g1/tasks
$echo PID4 > /sys/fs/cgroup/perf_event/g1/tasks

$perf stat -I 1000 -e intel_cqm_llc/local_bytes/ -G g1






