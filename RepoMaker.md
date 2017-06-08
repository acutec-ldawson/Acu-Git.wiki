**RepoMaker** is a class that I developed that utilizes **LibGit2Sharp** to quickly create and initialize git repositories. 


```cs
string Root
```
       (Default is null) the directory that will be made into a repository, or where the repositories will be made.

```cs
bool IncludeSubs
```
       (Default is false) if true it will create repositories in all folders under the root path.

```cs
bool SingleDirectory
```
       (Default is false) make the root directory into a repository

```cs
bool Overwrite
```
       (Default is true) will delete pre-existing Git repositories

```cs
bool SetDefaultIgnore
```
       (Default is true) will create a default .gitignore file that ignores (.db, .pdf, .doc, .docx, .xls, .xlsx, .tmp)


**Constructors:**

`public RepoMaker(string _rootpath, bool _override = true, bool _setDefaultIgnore = true)`
 
**Methods:**

`void Run()`

Description:  Simply executes the  RepoMaker

**Example:**

`RepoMaker repomaker = new RepoMaker(path, includeSubs, includeTop,overwrite, defIgnore);
repomaker.Run();`