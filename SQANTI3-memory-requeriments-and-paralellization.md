SQANTI3 can be run in any machine that can install python, conda and the necessary dependencies. However, the time complexity and memory requirements can be very different according to the dataset analyzed.

To test the evolution of time and memory complexity as the dataset grows, we used one medium size transcriptome with 1.56 million transcripts and a big transciptome with almost 40 million transcripts

# Time complexity (no parallelization)

The necessary time to run Sqanti3 (QC, filter or rescue) increases linearly with the number of transcripts given in the input file (either .gtf or fastq). In this sense, SQANTI3 QC has a time complexity that differs in different stages:

* Regarding input transcriptome size, as the number of transcripts in the gtf or fastq input file increases, the time needed increases linearly ( Time complexity is **O(n)**), 
* The longest step is usually the mapping of the short reads, which can take most of computation time if the transcriptome is small in comparison to the short reads files. To speed up the process, we recommend to map the reads beforehand, and give the mapped bam as input.

# Memory complexity (no parallelization)

SQANTI3 can be used in most desktop and laptops for small and medium transcriptomes: For example, a 1.56 million transcriptome requires about 5.8 GB, and modern desktop or laptops usually have 8 GB of RAM; regardless, It may take a considerable amount of time, as this transcriptome was run in 28 minutes an HPC environment.

In any case, some of the parameters used to run SQANTI3 required and increase amount of RAM, such as providing a short reads to map.


# Paralellization requirements

Using the -n option in chunks allows sqanti3 QC to work in parallel to accelerate the analysis. However, by doing so memory requirements increase in a considerable manner.

For example, for a 1.56 million transcripts dataset used for testing parallelization process in a HPC, this memory cost is linear (memory complexity is **O(n)**, n being how many chunks were used), while real time needed to process the dataset was reduced up to a 25% of the time
needed to process without parallelization.

* This dataset took 1678 seconds (about 28 minutes) to process without parallelization, and required 5.87 GB of RAM.
* Using -n 2 (splitting the dataset in 2 chunks and processing each one individually in parallel) reduced the time to 624 seconds (about 10 minutes), and increased memory to 8.12 GB. 
* Splitting into 7 chunks only needed 525s (about 8 and half minutes), which slowly improves time until the dataset is splitted into 14 chunks, the optimal number for this dataset, which took 322 seconds and required 48 GB of RAM
* From this moment onwards, adding more chunks improves marginally the time needed while RAM usage still grows linearly. In cases where memory is not a constrain and time is limited may be worthy to use as many chunks as your memory can hold.

Time is greatly reduced just by using parallelization.

![image](https://github.com/user-attachments/assets/91b4a1e2-84bb-4db9-a885-f5b7360f6a8d)

However, memory increase must be taken into account if memory might be a limitation in analysis. The linear increase may be a problem in some use cases

![image](https://github.com/user-attachments/assets/f2cc8b02-b8e3-4370-825e-d4c81434c227)


For the big (40 milion transcripts) dataset, time and memory skyrocketed:

* This dataset took about 22 hours to be process without parallelization, requiring 23.89 GB of RAM. With this RAM usage, transcriptomes as big as this one tested might be the limit to process in desktop computers or laptops (as 32 GB is, usually, the maximum installed RAM in most standard computers).
* With just 4-5 chunks, the time needed was reduced to approximately 10 hours, but the memory bumped int 100 GB of RAM;
* Increasing to 10 chunks required 200 GB.

# Outliers

When testing the use of some chunks, some outliers were found in the dataset. In the medium dataset, analyzing the dataset using 5,6 or 15 chunks took longer than using 4 or 14 chunks, while memory usage increased. These results were consistent across several repetitions. While the general trend does not change (a higher number of chunks reduce the overall time needed, but with a linear memory usage increase), this suggest that some trial-and-error might be needed to find the optimal number of chunks for each dataset.

# Conclusions and recommendations

Increasing the number of chunks used to parallelize can really speed SQANTI3 QC to take as low as 25% of non-parallelized time. However, the linear increase in memory requirements implies that this option should be use with care in situations in which memory might be a constraint to analyze the dataset. If SQANTI3 was to be used in a desktop, laptop or server with limited specifications, parallelization should be planned in small datasets, which may be fast enough even without parallelization, or medium-size, with a reduced number of cores. Medium or big datasets may be analyzed with 32 GB of RAM or more, but parallelization can be risky, and out of Memory errors may be common.

Big datasets, such as the mentioned, are recommended to be executed in HPC systems if available, as RAM requirements and time needed to analyze them increase considerably. Using 5 or more cores would require at least 100 GB of RAM

Regardless of the situation, similar transcriptomes (in number of transcripts) should have a similar performance in time and memory when analyzed with the same parmeters; therefore, once you are confident the transcriptome is analyzed with a good, stable number of cores, other similar datasets should have similar requirements. This can be used to estimate how much RAM is needed and how many chunks should be used.