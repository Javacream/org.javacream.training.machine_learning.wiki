* Create and run the container with `docker run --name rstudio -p 8787:8787 -e PASSWORD=pwd rocker/rstudio`
* Open http://localhost:8787 and login using rstudio and pwd
* open bash in container and execute apt-get install zlib1g-dev
* install packages
  * caret
  * ellipse
  * install.packages("e1071")
