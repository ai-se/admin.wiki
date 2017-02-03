Steps
===

1. Go to [Openscience Visits](https://docs.google.com/spreadsheets/d/1Uf2rc1iXdt-QtjkjWHE6eZbVTeQcjanlygEbBv1tnig/edit?usp=sharing). Choose a task assigned to you.
2. For example: https://github.com/opensciences/opensciences.github.io/issues/920
3. Go the http://openscience.us/repo page provided in the issue description.

4. Now go to "Data in tera-PROMISE" link under URL
![](https://cloud.githubusercontent.com/assets/1433964/22593667/b599e02e-e9ed-11e6-8c10-c33970748588.png)

5. Get the svn checkout link:
![](https://cloud.githubusercontent.com/assets/1433964/22593775/398bc000-e9ee-11e6-84fd-e1b97635282f.png) 

6. Using your local SVN client checkout the files to a temp folder. To do this on a command line, use:

``` bash
$ cd ~/tmp
$ svn co --no-auth-cache https://terapromise.csc.ncsu.edu/repo/effort/cocomo/cocomo2/nasa93-dem
```

7. Go to https://zenodo.org/communities/seacraft/. On the bottom right corner, you'll find the upload button.
8. Upload the dataset and Populate the fields according to details in the terapromise page. 

**If you have any trouble reach out to either Rahul or David.**