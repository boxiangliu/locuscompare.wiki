The interactive mode allows you to create an interactive plot by selecting two traits (either GWAS trait or molecular trait) and a region. 

1. Select the first study with the **Study Name** drop-down menu, or start typing in the textbox to search for the study. 

2. Once a study has been selected, the **Trait** drop-down menu will update according to the study, and some studies have multiple traits. Select a trait from the drop-down menu.

3. You can also choose to upload your own study by clicking on the **Browse** button. Your file should have an `rsid` and a `pval` column. An example file can be downloaded through **Example file** link. 

_**Note**: you should either choose a published data or upload your own data, but not both._

4. If you choose to upload your own study, type in an axis label. 

5. Repeat **Steps 1-4** for study 2. 

6. Specify a genomic region in one of the three ways. 
* Reference SNP and flanking window size
* Reference gene and flanking window size
* Chromosome, start, and end. 
The flanking window size will be extended in both directions. For instance, if you use a reference SNP and 100 Kb, a 200 Kb window around the reference SNP will be plotted. 
If you use a reference gene, the TSS will be used as the center. 

_**Note**: you should choose only one of the three options. 

7. Click plot. 

8. You should be taken to the plot page. On this page, you can: 
* select any data point to use as the reference SNP.
* drag on the LocusZoom plot to zoom in.
* double click on the LocusZoom plot to return to original dimensions.

9. Once you are satisfied with the plot, you can choose plot dimensions and click download to save the plot and data to your local environment. 