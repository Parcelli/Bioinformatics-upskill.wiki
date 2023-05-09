Welcome to the Bioinformatics-upskill wiki!
In this page I document all the concepts learnt in bioinformatics.
# 9th May 2023
## Connecting to a remote machine/hpc using ssh
`ssh user@hpc.icipe.org`

## Coping files using scp command from remote to local directory
**Scp** stands for Secure Copy protocol.It is a command line utility that allows the user to securely copy files and directories.

**Scp command syntax**
`scp <remote_username>@<IPHost>:<PathToFile>   <LocalFileLocation>`

Run the command from your local machine and you'll be prompted to enter password.

**Example**

Copying the fastqc html reports from a remote directory to a local directory

`scp parcelli@hpc01.icipe.org:/home/parcelli/genome-assembly/results/quality_reports/fastqc_raw_reads/*html /home/icipe/genome-assembly`

* Output

`SIndica-M_S1_L001_R1_001_fastqc.html                                                                                                  100%  607KB  42.2MB/s   00:00    `
`SIndica-M_S1_L001_R2_001_fastqc.html                                                                                                  100%  613KB  44.0MB/s   00:00    `
`SIndica-M_S1_L002_R1_001_fastqc.html                                                                                                  100%  603KB  46.0MB/s   00:00  `  
`
## Error running fastqc tool on a fastq.gzip file
`Failed to process /data/GenomicData/Stomoxys/SIndica/SIndica-M_S1_L004_R1_001.fastq.gz
java.io.EOFException
	at java.base/java.util.zip.GZIPInputStream.readUByte(GZIPInputStream.java:269)
	at java.base/java.util.zip.GZIPInputStream.readUShort(GZIPInputStream.java:259)
	at java.base/java.util.zip.GZIPInputStream.readHeader(GZIPInputStream.java:165)
	at java.base/java.util.zip.GZIPInputStream.<init>(GZIPInputStream.java:80)
	at java.base/java.util.zip.GZIPInputStream.<init>(GZIPInputStream.java:92)
	at uk.ac.babraham.FastQC.Utilities.MultiMemberGZIPInputStream.<init>(MultiMemberGZIPInputStream.java:37)
	at uk.ac.babraham.FastQC.Sequence.FastQFile.<init>(FastQFile.java:80)
	at uk.ac.babraham.FastQC.Sequence.SequenceFactory.getSequenceFile(SequenceFactory.java:106)`

This error is probably due to a corrupted file.
# 10th May(trimming using trim galore/trimmomatic...documentation on de Novo assembly)
