# By chr

```
ls run*sh | awk '{i+=1;print "qsub -cwd -V -N k2"i" -l h_data=16G,time=24:00:00 "$1}' >all.sh
while read line; do echo "~/code/import/kallisto_linux-v0.43.1/kallisto index ${line}.fa -i ${line}">run_${line}.sh;done<chr.txt
```


# Index whole genome

```
qsub -cwd -V -N kallisto3 -l h_data=42G,time=24:00:0 run.sh
qsub -cwd -V -N kallisto2 -l h_data=32G,time=24:00:0 run.sh
qsub -cwd -V -N kallisto -l h_data=16G,time=24:00:0 run.sh 
/u/home/s/serghei/project/Homo_sapiens/Ensembl/GRCh37/Sequence/WholeGenomeFasta
```

# Run kallisto

```
kallisto quant --single -i ~/project/Homo_sapiens/Ensembl/GRCh37/Sequence/Chromosomes/kallisto_21 -o test_kallisto -l 200 -s 20 --pseudobam unmappedExample.fastq.gz  | samtools view -bS - > out.bam
kallisto index genome.fa -i genome_kallisto
```



# How to install kallisto on hoffman2

```
https://pachterlab.github.io/kallisto/download
wget https://github.com/pachterlab/kallisto/releases/download/v0.43.1/kallisto_linux-v0.43.1.tar.gz
```
