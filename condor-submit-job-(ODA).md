Create  job.txt

```
# Unix submit description file
# sleep.sub -- simple sleep job

executable              = run.sh
log                     = run.log
output                  = outfile.txt
error                   = errors.txt
should_transfer_files   = Yes
when_to_transfer_output = ON_EXIT
request_memory=8G
request_cpus=1
queue
```

Create run.sh

```
#!/bin/bash
echo "Helloooooooo"
```

chmod 755 run.sh

to Submit 

condor_submit job.txt 