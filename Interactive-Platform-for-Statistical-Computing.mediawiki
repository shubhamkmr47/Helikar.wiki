'''Interactive Platform for Statistical Computing''' is a tool designed by [http://helikarlab.org/ Helikar Lab] to provide a free web-based platform to perform various statistical computations without having any knowledge of the high level programming languages, which is required for most statistical technologies. Most statistical technologies require users to be familiar with the command line and/or some type of a higher level programming language, making statistics less accessible to those who are not familiar with these technologies.

The goal of this project is to develop the final version of a free web-based platform that enables anyone to perform various statistical computations in an easy-to-use, interactive, and graphical manner. During [https://summerofcode.withgoogle.com/ Google Summer of Code] (GSoC) 2015, the first version of a platform that utilizes the R server to enable web-based AND interactive statistical analyses was built. Specifically, the following statistical functions were implemented in the '''first phase''': Tabular data upload/export/visualization, descriptive statistics, t-tests (single-sample, independent sample, paired), graphing (2D/3D scatter plots, line, bar charts, box plots, histograms) and one-/multi-way ANOVA. 

As part of the '''second phase''' in GSoC 2016, the focus was to implement the statistical functions such as clustering, classification, time series analysis, regression modals, correlation & covariance computations, heatmaps etc.

The tool has been deployed and is currently in its beta phase.  

'''Tool: ''' http://129.93.136.33/ocpu/library/StatisticalPlatform/www/components.html

== GSoC - 2016 ==

'''Participant: '''   Shubham Kumar

'''Mentor:''' Dr. Akram Mohammed

Following are the salient features of the that are implemented in this project. Most of the features are successfully done and merged. While there are certain new features which were also introduced during the course of project. 

For, the complete list of commit, visit: https://github.com/shubhamkmr47/Helikar/commits/master 

{| class="wikitable"
|-
! Commit Description !! Merged Status
|-
| [https://github.com/shubhamkmr47/Helikar/commit/b14a5dc932d37ddcf3126324a77be74afc6e4384 heirarichal clustring dendogram] || ✔
|-
| [https://github.com/shubhamkmr47/Helikar/commit/af86925eab9c27348ea7fe782ae98a549a3952fd kmeans clustering] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/a3c78cc10f0babe4090f45c58086817e057ee3a2 scatter matrix plot] || <center><span style="color:red">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/b26d37ed485f1037bceddf4112616d26f6199d8f R integration with JS using OpenCPU] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/51a54e3d990c8cebc88f1f7faf1203b1a14e94d5 time series analysis (single/multiple)] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/dcbd2c4089e783f60688019bbd695a28828f66fd qqplot with qqline] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/b6d635cbdb563f15949bc3b6a7bec860fdc8d3c9 correlation and covariance matrix] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/d58f18a7f4e047f8db340e990c7100d2f058e59d simple, group and stack bar chart] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/f09b7cf5cae3f453691633cd6f6abd55b17a746d scatterplot with linear, exponential, logarithmic and polynomial trendlines] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/1720c4c96b22a68ca7c1723ca8b4980d3738b292 heatmap] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/d127495d42bd2107226952b38aaf3cfec8fbb137 download result as SVG] || <center><span style="color:green">✔</span></center>
|-
| import data from URL || <center><span style="color:red">✘</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/c859054e401565e64797808c0b592ef0af467f2c edit and export data option] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/b5b4abc80930f20d6139c7516737688082f4de7e box plot interpretation] || <center><span style="color:green">✔</span></center>
|-
| use .tsv file as input || <center><span style="color:red">✘</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/e441f33d58cfde7a718651413d09277c9271f3e7 linear and multiple regression analysis] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/shubhamkmr47/Helikar/commit/7830b334cb1600c97e210b6f667d5c1bd50ecb3c dashboard] || <center><span style="color:green">✔</span></center>
|-
| [https://github.com/HelikarLab/StatisticalPlatform/commit/dd317d454a8470a8c9b4d6182732b2d6f91a708f R scripts view ans sample inputs] || <center><span style="color:green">✔</span></center>
|}


==Future Works==
Presently, the tool is in its beta version and is ready for deployment. There are certain work which is planned to be done in the future along side the testing phase. 

User Management
* User registration
* User profile
* User login

Analysis
* density plot
* distribution-based clustering
* density-based clustering
* principal component analysis
* support vector machines
