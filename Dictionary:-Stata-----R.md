Stata                         | R                                  | Description
------------------------------|------------------------------------|------------------------------
insheet using "foo.csv", comma| mydata <- read.csv("foo.csv")      | Read csv file
cd "mydirectory"              | setwd("mydirectory")               | Change working directories
reg y x1 x2                   | summary(lm(y~x1+x2, data=mydata))  | Ordinary least squares with constant
reg y x1 x2, nocon            | summary(lm(y~x1+x2-1, data=mydata))| Ordinary least squares without constant
if (x==y) {...}               | if (x==y) {...}                    | Initial line condition use to evaluate whether a command(s) should be exectuted
... if (x==y)                 | mydata[mydata$x==y,]               | Select a conditional subset of data
forvalues i=1/100 {...}       | for (i in 1:100) {...}             | Loop through integer values of i from 1 to 100
foreach i in "a" "b" "c" {...}| for (i in c("a","b","c")) {...}    | Loop through a list of items
di "..."                      | print("...")                       | Return values to screen
do "mydofile.do"              | source("myRscript.R")              | Call and run code file
