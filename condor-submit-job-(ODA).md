
#New 

## Create one template job file

```
                                               
executable              = /nfs/home/smangul/nfs3/rarev-project/vep.vcf/run_chr9_11257_UNIQ_all_vep.vcf.sh
log                     = chr9.log
output                  = chr9.out.txt
error                   = chr9.errors.txt
request_memory=8G
request_cpus=1
queue 1
```

## Replicate for each chromosome

```
cat chr.txt | while read line; do sed 's/chr9/'$line'/g' job_template.txt>job_${line}.txt;done
```


## Submit jobs

```
for f in job_chr*;do condor_submit  $f ;done
```

# OLD -----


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