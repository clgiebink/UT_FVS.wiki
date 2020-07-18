1. prac.R - Use to merge tree ring and forest inventory metadata; creates data set of trees stacked with growth year and corresponding ring width value.
2. new_rwl.R - Use if adding new ring width data from rwl files. Merge output with previous data set in AnnualizeDBH.R.
3. AnnualizeDBH.R - Make sure to merge new data. Back calculates DBH using ring width values.
4. MissingDBH.R - Other trees on plot are required for density calculations. Need to back calculate these as well. Use BAR from annualized data set to back calculate first by plot and species and then by species. Includes justification of method.
5. CCF.R - Compute crown competition factor on the plot (stand CCF) and subplot (PCCF) level.
6. BAL - Compute basal area of trees larger than the subject tree.
7. CR - Compute crown ratio using the Weibull distribution.
8. PRISM - Get climate data.
9. (clim-growth.R) - 
10. solrad.R - 
11. explor_calcov.R - 
12. glmm_data.R - 
13. glmm_df.R - 
14. glmm_pp.R - 
15. glmm_es.R - 
16. vis_mod_.R - 
17. Diagnostics.R - 
18. effects.R - 
19. validation.R - 

