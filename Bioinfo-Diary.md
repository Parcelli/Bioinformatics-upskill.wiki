Welcome to the Bioinformatics-upskill wiki!
In this page I document all the concepts learnt in bioinformatics.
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
