Welcome to the griesba-brewery-bom wiki!

**POM** project Object Model  
**BOM** Bill Of Material

`<dependencyManagement>` section gathers dependencies that will be used in two or more sub-component.


**maven-enforcer-plugin** allow to configure rule on which build can failed if it is not respected.
For instance, how to specify that maven require version higher or equals to 3.6.0   

    <requireMavenVersion>
     <version>[3.6.0,)</version>
    </requireMavenVersion>  
