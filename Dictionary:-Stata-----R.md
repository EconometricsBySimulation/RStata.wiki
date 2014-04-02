Stata                         |   R                                | Description
------------------------------|------------------------------------|------------------------------
insheet using "foo.csv", comma| mydata <- read.csv("foo.csv")      | Read csv file
cd "mydirectory"              | setwd("mydirectory")               |Change working directories
reg y x1 x2                   | summary(lm(y~x1+x2, data=mydata))  | Simple OLS with constant
reg y x1 x2, nocon            | summary(lm(y~x1+x2-1, data=mydata))| OLS without constant
