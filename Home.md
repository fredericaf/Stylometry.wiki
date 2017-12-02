Topics for Dec. 1st Stylometry Collaboration Meeting:
•Microsoft Malware Classification Challenge (BIG 2015) --- contains 9 family classes, 1000s of binary samples. I feel like we’ve talked about this dataset before, please remind me if so. Is there a reason we have not used this dataset? Specific technical issues? Permission?
o https://www.kaggle.com/c/malware-classification
o	http://blog.kaggle.com/2015/05/26/microsoft-malware-winners-interview-1st-place-no-to-overfitting/

• Incorporation of disassembly features --- where is more detailed documentation on the existing binary stylometry processing workflow? Results from other research seem to suggest this technique alone could be viable for attribution classification (>95% accuracy classifying binary malware samples into 9 family classes from above challenge).
o	http://on-demand.gputechconf.com/gtc/2017/presentation/s7739-andrew-davis-machine-learning-for-malware-analysis.pdf 
o	http://pages.cs.wisc.edu/~jerryzhu/pub/nips07-abs.pdf 

•Investigation/use of neural nets to learn AST graph layout/content or other disassembly/decompilation derived features? There has been some recent research on graph learning using convolutional neural nets that seems promising. This might allow for comprehensive analysis of the whole graph rather than just n-grams, etc. Admittedly, probably at a cost, but if we have the features extracted already why not?
o	https://arxiv.org/pdf/1703.04818.pdf
o	https://pdfs.semanticscholar.org/1a37/f07606d60df365d74752857e8ce909f700b3.pdf
o	http://proceedings.mlr.press/v48/niepert16.pdf 
•	Lawrence Livermore National Lab binary code analysis using ROSE open source compiler infrastructure? At least one other paper uses it, but we aren’t dead set on using it. Might just be interesting to look at.
o	http://rosecompiler.org/

Action to create an online collaborative site (overleaf/slack, possibly GitHub)