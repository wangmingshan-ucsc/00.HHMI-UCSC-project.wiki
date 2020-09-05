Welcome to the 00.HHMI-UCSC-project wiki!
********Bam2fastq:********
for BAM in Tibetchicken..pe2chicken
do
nohup ~/00.software/bamUtil/makebin/bam bam2FastQ --in ${BAM}.sort.dedup.bam --gzip  --firstOut ${BAM}_1.fastq.gz --secondOut ${BAM}_2.fastq.gz  --unpairedOut ${BAM}_unpaired.fastq.gz 1>${BAM}.log &
done

**********BAM2gVCF**********
for  chr in X1
do
for BAM in Panda.SRR10425120_27.sort.dedup.realigh.merge.bam
do
 java -Xmx40G -XX:ParallelGCThreads=12 -jar ~/GenomeAnalysisTK.jar -T  HaplotypeCaller  -R  ~/Ursus_maritimus_jun2019.fasta -L scaffold_${chr} -I ${BAM} --emitRefConfidence BP_RESOLUTION --min_base_quality_score 18 -nct 10  -o ${BAM}.g2.scaffold_${chr}.vcf  >${BAM}.g2.scaffold_${chr}.vcf.err
done
done


