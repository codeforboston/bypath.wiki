Get the **Heroku Toolbelt** CLI. If you're on a Mac, you can use Homebrew. 

Log in to the Heroku CLI;
```shell
heroku login
# creds available for those in the know.
# snowranger.boston@gmail.com

heroku apps # will show you available apps

heroku apps -a codenamesnowranger # specify app to log

# There is a way to set this app with git config so that you can just use `heroku` instead of specifying `-a ...` all teh time. google it. 
> would google again. five stars. -isaac

```

Deploy your git. 
This uses `git subtree` which I've never used before but seems to do its thang. 
And apparently you need to do this from the root of the git working directory. 
The arg `--prefix` specifies `back-end/SnowrangerNode` as the single directory which ought to be pushed up to the tubes.  
`git subtree push --prefix back-end/SnowrangerNode/ heroku master`

