and use it in eclipse STS
---------------------
#### download eclipse STS
get your platform version at  

    https://spring.io/tools/sts/all

#### clone LodView
    git clone https://github.com/dvcama/LodView

#### preparing the eclipse project
    cd /path/To/The/Cloned/ProjectRoot/
    mvn eclipse:eclipse

#### importing it into eclipse STS
select *file -> import* from the menu   
into the form:
* *select root directory* set: /path/To/The/Cloned/ProjectRoot/
* *Projects* select "bygle-portal"
* check *Copy project into workspace*
* and *Finish*

#### enabling project facets
* right click on the project root: *Spring tools / Add Spring Project Nature*
* right click on the project root: *Properties / Project Facets / Convert to faceted form...*, then set "*Dynamic Web Module*" and "*Javascript*"

#### well done!
it is done, now you can add the webapp to the Pivotal tc Server and try it on you machine
