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

************Gvcf2vcf************
# -R   /projects/redser2/genomes/Polar_Bear/Ursus_maritimus_jun2019.fasta
# /projects/redser3-notbackedup/projects/00.WMS/WMS.brunoBear.BLK.vcf
# awk '{if($2>=100000) print $1}' /projects/redser2/genomes/Polar_Bear/Ursus_maritimus_jun2019.fasta.fai >100K.list
for i in `cat 100K_undo.list`
do
java -Xmx250g -Djava.io.temdir=~/00.genotypeVCF/temp -jar ./GenomeAnalysisTK.jar -T GenotypeGVCFs -o WMS.${i}.vcf -nt 24  -R   ~/Ursus_maritimus_jun2019.fasta -L ${i} \
--variant xxx.gvcf.gz

************merge VCF************
#/usr//lib/jvm/java-8-openjdk-amd64/bin/java -Xmx20g  -jar ./GenomeAnalysisTK.jar -T CombineVariants  -R   ./Ursus_maritimus_jun2019.fasta  -o ./WMS.scaffold_1.79.raw.79.raw.vcf  -nt 14 --genotypemergeoption UNSORTED \
# --variant WMS.scaffold_9.vcf

## selected ### filter https://github.com/Ming-Lian/NGS-analysis/blob/master/call-snp.md
#nohup vcftools --gzvcf ./WMS.scaffold_1.79.raw.79.raw.vcf  --max-alleles 2  --remove-indels --recode --recode-INFO-all --out ./WMS.scaffold_1.79.raw.79.raw.snp_only &

nohup /usr//lib/jvm/java-8-openjdk-amd64/bin/java -Xmx20g  -jar ./GenomeAnalysisTK.jar -R   ./Ursus_maritimus_jun2019.fasta  -T VariantFiltration --variant  WMS.scaffold_1.79.raw.snp_only.recode.vcf -o WMS.scaffold_1.79.raw.filter.snp_only.recode.vcf  --filterExpression  "QD < 2.0 || FS > 60.0 || MQ < 40.0 || SOR > 3.0 || MQRankSum < -12.5 ||  ReadPosRankSum < -8.0" --filterName "SNP_FILTER" &

nohup  /usr//lib/jvm/java-8-openjdk-amd64/bin/java -Xmx20g  -jar ./GenomeAnalysisTK.jar -R   ./Ursus_maritimus_jun2019.fasta -T SelectVariants -V WMS.scaffold_1.79.raw.filter.snp_only.recode.vcf -o WMS.scaffold_1.79.raw.pass.snp_only.recode.vcf  -select "vc.isNotFiltered()" &
### filter https://github.com/Ming-Lian/NGS-analysis/blob/master/call-snp.md


get indel:
gatk SelectVariants -R Ref/chr17.fa -V calling/T.chr17.raw.snps.indels.genotype.vcf \
 --select-type-to-include INDEL -O filter/T.chr17.raw.indels.genotype.vcf
$ gatk VariantFiltration -R Ref/chr17.fa -V filter/T.chr17.raw.indels.genotype.vcf --filter-expression "QD < 2.0 || FS > 200.0 || SOR > 10.0 || MQRankSum < -12.5 || ReadPosRankSum < \
 -20.0" --filter-name "INDEL_FILTER" -O filter/T.chr17.filter.indels.genotype.vcf
get SNP:
gatk VariantFiltration -R Ref/chr17.fa -V filter/T.chr17.raw.snps.genotype.vcf --filter-expression "QD < 2.0 || FS > 60.0 || MQ < 40.0 || SOR > 3.0 || MQRankSum < -12.5 || \
 ReadPosRankSum < -8.0" --filter-name "SNP_FILTER" -O filter/T.chr17.filter.snps.genotype.vcf
$ gatk VariantFiltration -R Ref/chr17.fa -V filter/T.chr17.raw.snps.genotype.vcf --filter-expression "QD < 2.0 || FS > 60.0 || MQ < 40.0 || SOR > 3.0 || MQRankSum < -12.5 || \
 ReadPosRankSum < -8.0" --filter-name "SNP_FILTER" -O filter/T.chr17.filter.snps.genotype.vcf

nohup /usr//lib/jvm/java-8-openjdk-amd64/bin/java -Xmx20g  -jar ./GenomeAnalysisTK.jar -R   ./Ursus_maritimus_jun2019.fasta  -T VariantFiltration --variant  WMS.scaffold_X1.vcf -o WMS.scaffold_X1.filter.snp_only.recode.vcf --filterExpression  "QD < 2.0 || FS > 60.0 || MQ < 40.0 || SOR > 3.0 || MQRankSum < -12.5 ||  ReadPosRankSum < -8.0" --filterName "SNP_FILTER" &

nohup  /usr//lib/jvm/java-8-openjdk-amd64/bin/java -Xmx20g  -jar ./GenomeAnalysisTK.jar -R   ./Ursus_maritimus_jun2019.fasta -T SelectVariants -V WMS.scaffold_X1.filter.snp_only.recode.vcf -o WMS.scaffold_X1.pass.snp_only.recode.vcf  -select "vc.isNotFiltered()" &
