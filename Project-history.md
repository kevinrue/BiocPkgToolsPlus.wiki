September 24, 2025

[#general > Q re: BiocPkgTools @ 💬](https://community-bioc.zulipchat.com/#narrow/channel/507508-general/topic/Q.20re.3A.20BiocPkgTools/near/541204233)

> I am trying to use BiocPkgTools to quantify the number of packages with specific biocViews over time. 

The `get_view_counts_over_time()` function of this package returns a table of counts at 6-month intervals, to match the Bioconductor release cycle.

[""](https://community-bioc.zulipchat.com/#narrow/channel/507508-general/topic/Q.20re.3A.20BiocPkgTools/near/541406383)[#general > Q re: BiocPkgTools @ 💬](https://community-bioc.zulipchat.com/#narrow/channel/507508-general/topic/Q.20re.3A.20BiocPkgTools/near/541406383)

> A word cloud of biocViews terms could be a fun visual way to spot dominant themes or underused terms across spatial and single-cell packages. Might help highlight annotation gaps or inconsistencies.

The `get_view_cooccurrences()` function of this package returns a table that can be turned into a wordcloud using dedicated packages. Refer to the vignette for a demo.

The point about "annotation gaps or inconsistencies" is good, but the "clustering" concept below already proved its own value for spotting inconsistencies.

> Clustering packages by biocViews - could show how tightly spatial/single-cell packages group together, and whether they overlap in areas like imaging, trajectory analysis, or deconvolution. Packages that don’t cluster as expected might be misannotated or missing key terms.

The `get_similar_packages()` function of this package uses the `get_view_membership_matrix()` function to measure similarity between packages based on their choices of biocViews.

This has already demonstrated its value in spotting related packages that aren't top scorers for each other.
For instance, some of the `iSEE*` extension packages were only tagged with biocViews that represent the *additional* functionality they bring, without repeating the tags of the `iSEE` package itself, and as a result are not picked up as being similar to `iSEE`, in terms of "interactive visualisation".

Another example is DESeq2 and edgeR, which are typically mentioned together for the task of differential expression. One would expect them to be very similar to each other, but they were not in each other's top 10. Further investigation needed to see why.

> Grouping by maintainer - could help identify people contributing heavily to spatial tools, useful for giving credit and maybe even spotting potential collaborators.

More challenging as people are not 100% consistent in the `Authors@R` field of DESCRIPTION files, meaning that tracking a person across packages is not as easy as it sounds.

> Grouping by lab/institute/country would be another option (something we've chatted about on and off). Some of that info might be available via ORCID (from BiocPkgTools), and newer DESCRIPTION files can include ROR ids (https://www.r-bloggers.com/2025/05/roaringly-acknowledge-organizations-with-ror-ids-in-description/) though I’m not sure how many Bioc devs are using those yet. If they start, it could be a great way to credit institutes and track contributions more systematically.

Even more challenging that tracking people?

> Another angle could be looking at who’s funding the development of these packages. Some include this info in the [fnd field of the DESCRIPTION file](https://r-pkgs.org/description.html#sec-description-authors-at-r) (though I’m not sure how widely it’s used in Bioconductor). Could be a nice way to give credit to funders and maybe spot opportunities for future support or collaboration.

Even more challenging that tracking institutes?