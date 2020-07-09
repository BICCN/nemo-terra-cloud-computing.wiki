## Cumulus / Pegasus

Cumulus is a cloud-native pipeline that is extremely fast, serves many modalities, and performs downstream analyses like clustering, differential expression, and more. Pegasus is an underlying library that is used by Cumulus to perform much of the underlying analysis. Both the pipeline (Cumulus) and the underlying toolset (Pegasus) are made available to you for your use.  

### Cumulus  

Using Cumulus in the Terra Cloud Computing Environment  
- Cumulus is installed in Terra, please go to this [Featured Workspace](https://app.terra.bio/#workspaces/kco-tech/Cumulus).
- To use the workspace you will need to [log in](https://app.terra.bio), [set-up billing](https://support.terra.bio/hc/en-us/articles/360026182251-How-to-set-up-billing-in-Terra), and [clone the workspace](https://support.terra.bio/hc/en-us/articles/360026130851-How-to-clone-a-workspace). The featured workspace will guide you through using the pipeline to replicate published data analysis.  
- Additional documentation is found [here](https://cumulus.readthedocs.io).  

Using Cumulus outside of the Terra Cloud Computing Environment  
- WDLs can be ran outside of Terra using the Cromwell and miniWDL execution engines.  
- Cromwell documentation can be found [here](https://cromwell.readthedocs.io/en/stable/), [GitHub](https://github.com/broadinstitute/cromwell).  
- miniWDL documentation can be found [here](https://github.com/chanzuckerberg/miniwdl).  

### Pegasus

In case you would like to leverage Pegasus for your own scripting needs or to develop customer pipelines, we also make Pegasus available as a command-line tool.  

Here are some related links to get started:  
- Pegasus documentation can be found [here](https://pegasus.readthedocs.io).  
- The GitHub Repo is found [here](https://github.com/klarman-cell-observatory/pegasus).  

## Citation

Please read more and, if you use Cumulus or Pegasus, cite ["Cumulus: a cloud-based data analysis framework for large-scale single-cell and single-nucleus RNA-seq"](https://www.biorxiv.org/content/10.1101/823682v1.full).  

## Support  

Please contact the Cumulus team for questions around Cumulus/Pegasus at cumulus-support@googlegroups.com .   