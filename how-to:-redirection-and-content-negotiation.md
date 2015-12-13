### use case 1
* IRI http://data.example.com/resource/xxx
* _expected behavior:_ 303 redirection to http://data.example.com/resource/xxx.html
* apache http server on port 80
* apache tomcat on http://localhost:8080 
* lodview webapp name /lodview

_conf.ttl_   

     conf:IRInamespace <http://data.example.com/resource/>  ;  
     conf:endpoint <http://data.example.com/sparql>;  
     conf:httpRedirectSuffix ".html";  
     conf:httpRedirectPrefix "";  
     conf:publicUrlPrefix <auto>;
     conf:staticResourceURL <auto>

_httpd.conf_

    ProxyPass /resource http://localhost:8080/lodview
    ProxyPassReverse /resource http://localhost:8080/lodview

***
### use case 2
* IRI http://data.example.com/resource/xxx
* _expected behavior:_ no redirection http://data.example.com/resource/xxx
* apache http server on port 80
* apache tomcat on http://localhost:8080 
* lodview webapp name /lodview

_conf.ttl_   

     conf:IRInamespace <http://data.example.com/resource/>  ;  
     conf:endpoint <http://data.example.com/sparql>;  
     conf:httpRedirectSuffix "";  
     conf:httpRedirectPrefix "";  
     conf:publicUrlPrefix <auto>;
     conf:staticResourceURL <auto>

_httpd.conf_

    ProxyPass /resource http://localhost:8080/lodview
    ProxyPassReverse /resource http://localhost:8080/lodview

***
### use case 3 (current dbpedia configuration)
* IRI http://data.example.com/resource/xxx
* _expected behavior:_ 303 redirection to http://data.example.com/page/xxx for HTML and to http://data.example.com/data/xxx.rdf for data
* apache http server on port 80
* apache tomcat on http://localhost:8180 
* lodview webapp name /lodview

_conf.ttl_   

     conf:IRInamespace <http://dbpedia.org/>  ; 
     conf:endpoint <http://dbpedia.org/sparql>; 
     conf:httpRedirectSuffix "";  
     conf:httpRedirectPrefix "/page/"  
     conf:httpRedirectExcludeList ".+/property/.+,.+/ontology/.+";   
     conf:redirectionStrategy "pubby"; 
     conf:publicUrlPrefix <http://dbpedia.org/>;
     conf:forceIriEncoding "auto";
     conf:staticResourceURL <auto>

_httpd.conf_

        ProxyPass	/page   http://localhost:8180/lodview/page
        ProxyPass	/resource	http://localhost:8180/lodview/resource
        ProxyPass	/data   http://localhost:8180/lodview/data
        ProxyPass	/property	http://localhost:8180/lodview/property

        ProxyPassReverse        /page   http://localhost:8180/lodview/page
        ProxyPassReverse        /resource	http://localhost:8180/lodview/resource
        ProxyPassReverse        /data   http://localhost:8180/lodview/data
        ProxyPassReverse        /property	http://localhost:8180/lodview/property

        ProxyPass	/lodview/staticResources http://localhost:8180/lodview/staticResources
        ProxyPass	/linkedResourceTitles        http://localhost:8180/lodview/linkedResourceTitles
        ProxyPass	/linkedResourceInverses        http://localhost:8180/lodview/linkedResourceInverses
        ProxyPass	/linkedResource       http://localhost:8180/lodview/linkedResource

***