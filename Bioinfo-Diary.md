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
# 15th May 2023
**trimming using trim galore/trimmomatic**
Trim galore is used to remove poor quality reads and adapter sequences at the trimming stage of analysis.

## Error running trimgalore

` >>> Now performing quality (cutoff '-q 25') and adapter trimming in a single pass for the adapter sequence: 'CTGTCTCTTATA' from file /data/GenomicData/Stomoxys/SIndica/SIndica-M_S1_L003_R2_001.fastq.gz <<< 
10000000 sequences processed
20000000 sequences processed
30000000 sequences processed
This is cutadapt 3.4 with Python 3.6.12
Command line parameters: -j 7 -e 0.1 -q 25 -O 1 -a CTGTCTCTTATA /data/GenomicData/Stomoxys/SIndica/SIndica-M_S1_L003_R2_001.fastq.gz
Processing reads on 7 cores in single-end mode ...
ERROR: Traceback (most recent call last):
  File "/opt/apps/cutadapt/3.4/lib64/python3.6/site-packages/cutadapt/pipeline.py", line 559, in run
    for chunk_index, chunk in enumerate(dnaio.read_chunks(f, self.buffer_size)):
  File "/opt/apps/cutadapt/3.4/lib64/python3.6/site-packages/dnaio/chunks.py", line 81, in read_chunks
    bufend = f.readinto(memoryview(buf)[start:]) + start  # type: ignore
  File "/opt/rh/rh-python36/root/usr/lib64/python3.6/gzip.py", line 276, in read
    return self._buffer.read(size)
  File "/opt/rh/rh-python36/root/usr/lib64/python3.6/_compression.py", line 68, in readinto
    data = self.read(len(byte_view))
  File "/opt/rh/rh-python36/root/usr/lib64/python3.6/gzip.py", line 482, in read
    raise EOFError("Compressed file ended before the "
EOFError: Compressed file ended before the end-of-stream marker was reached`

**CHATGPT RESPONSE**

The error message suggests that there was a problem reading a compressed file with Cutadapt. Specifically, the error message states that the compressed file ended before the end-of-stream marker was reached. This could indicate that the file is corrupted or incomplete.

To address this issue, you may try the following steps:

* Verify that the input file is complete and not corrupted. You can try opening the file with a text editor or using a utility like gunzip to decompress it and see if there are any errors.
* Check the path to the input file. Make sure that the file is in the correct location and that you have read permissions to it.
* Try using a different version of Cutadapt or a different compression algorithm to decompress the input file. You may also want to try running the command on a different machine to rule out hardware issues.
* Contact the Cutadapt developers or seek help from online forums if the issue persists.
## Error runnning Trimmommatic
`java -jar trimmomatic-0.39.jar PE -threads 4 input_R1.fastq.gz input_R2.fastq.gz output_R1.fastq.gz output_unpaired_R1.fastq.gz output_R2.fastq.gz output_unpaired_R2.fastq.gz ILLUMINACLIP:NexteraPE-PE.fa:2:30:10:2:true`
`Error: Unable to access jarfile trimmomatic-0.39.jar`
**Solution**
Specify the absolute paths for the trimmomatic-0.39.jar and to the adapters.

_To Find path to trimmomatiic_

`find / -name trimmomatic*.jar 2> /dev/null`

`java -jar /opt/apps/trimmomatic/0.39/trimmomatic-0.39.jar PE -threads 4 input_R1.fastq.gz input_R2.fastq.gz output_R1.fastq.gz output_unpaired_R1.fastq.gz output_R2.fastq.gz output_unpaired_R2.fastq.gz ILLUMINACLIP:adapters/NexteraPE-PE.fa:2:30:10:2:true`
# 16th May 2023
ref : chatgpt
Velvet and VelvetOptimiser are related tools used for genome assembly, but they serve different purposes:

Velvet:

Velvet is a standalone genome assembly tool.
It takes sequencing reads as input and constructs a de novo assembly of the genome.
Velvet operates by building a de Bruijn graph from the input reads and then uses heuristics to traverse the graph and generate contigs representing potential segments of the genome.
Velvet allows users to specify various parameters, such as k-mer size, coverage cutoff, and expected coverage, to influence the assembly process.
VelvetOptimiser:

VelvetOptimiser is a separate script that automates the parameter selection for Velvet.
It assists in finding the optimal values for Velvet's parameters, including k-mer size, coverage cutoff, and expected coverage, by running Velvet with different parameter combinations and evaluating the resulting assemblies.
VelvetOptimiser performs multiple iterations, adjusting the parameters within predefined ranges, and assesses the assemblies using metrics like N50, total assembly size, and alignment to reference data.
The goal of VelvetOptimiser is to guide users in choosing the best parameter values that yield high-quality assemblies for their specific dataset and genome characteristics.
In essence, Velvet is the core assembly tool responsible for generating assemblies, while VelvetOptimiser is a companion script that helps determine the optimal parameter values for Velvet. VelvetOptimiser streamlines the process of parameter selection by automating the testing and evaluation of different parameter combinations. By using VelvetOptimiser, users can save time and potentially achieve improved assembly results compared to manual parameter tuning with Velvet alone.
# 17th May 2023
**Downloading Kmergenie**

`wget http://kmergenie.bx.psu.edu/kmergenie-1.7051.tar.gz
tar -xzf kmergenie-1.7051.tar.gz 
cd kmergenie-1.7051/
make`




