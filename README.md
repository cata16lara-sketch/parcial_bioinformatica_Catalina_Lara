# parcial_bioinformatica_Catalina_Lara
primer punto se hizo todo el proceso 
#!/bin/sh
#SBATCH -p dev #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 4 # Numero de nucleos
#SBATCH -t 1-20:00 # limite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR
#SBATCH --mail-user=laurac.lara@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load sratoolkit/3.2.0
fasterq-dump SRR11140744/SRR11140744.sra --split-files

#!/bin/sh
#SBATCH -p dev #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 4 # Numero de nucleos
#SBATCH -t 1-20:00 # limite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR
#SBATCH --mail-user=laurac.lara@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load spades
spades.py --careful -1 R1_paired.fastq -2 R2_paired.fastq -o covid_illumina




module load jellyfish
jellyfish count -C -m 21 -s 100M -t 4 \
R1_unpaired.fastq  R2_unpaired.fastq \
-o after.jf


jellyfish histo before.jf > before.histo



#!/bin/sh
#SBATCH -p dev #Particion (cola)
#SBATCH -N 1 # Numero de nodos
#SBATCH -n 4 # Numero de nucleos
#SBATCH -t 1-20:00 # limite de tiempo (D-HH:MM)
#SBATCH -o salida.out # Salida STDOUT
#SBATCH -e error.err # Salida STDERR
#SBATCH --mail-user=laurac.lara@urosario.edu.co #Direccion e-mail a donde notificar el estado del trabajo
#SBATCH --mail-type=ALL #Especifica que eventos notificar al correo (ALL, BEGIN, END, REQUEUE, FAIL)

module load java11
java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE -phred33 SRR11140744_1.fastq SRR11140744_2.fastq R1_paired.fastq R1_unpaired.fastq R2_paired.fastq R2_unpaired.fastq ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50
 ademas tenemos esta 
 Conteo de kmers antes	Conteo de Kmers despues
1 854401	1 8917
2 599804	2 5512
3 140952	3 3197
4 109679	4 2026
5 63819	5 1271
6 49465	6 650
7 36489	7 255
8 29477	8 108
<img width="252" height="145" alt="image" src="https://github.com/user-attachments/assets/86023798-995a-4de0-aa1c-95f57785beb3" />
ademas estas estadisiticas before file:///Users/prestamoqm/Documents/bioinformatica/SRR11140744_fastqc/fastqc_report.html



SEGUNDO PUNTO
Empezamos copiando los archivos a nuestra carpeta y concatenandolo para correr en muscle.
