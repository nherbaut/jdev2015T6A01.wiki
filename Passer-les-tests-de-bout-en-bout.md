Les MicroServices permettent de remonter tout un environnement de pré-production sur le poste de développeur. L'utilisation de tests bout en bout est facilité par la multitude de plugin disponible pour intégrer Docker au cycle de développement.

# Tests de bout en bout avec Maven et Docker #

l'objectif est d'intégrer les tests aux phases classiques du construction d'un build avec Maven, afin de pouvoir les réaliser sur la machine d'intégration continue ou sur le poste du développeur.

## un plugin docker-maven-plugin ##

Il exite une bonne douzaine de plugin portant ce nom. Après en avoir tester quelques uns, nous avons choisi d'utiliser https://github.com/rhuss/docker-maven-plugin car:
* sa configuration est simple
* il s'intègre directement dans les cycles de dev
* il génère à la fois le Dockerfile, mais aussi peut être utilisé comme docker-compose pour lancer une série de container pour réaliser un même scenario.

## la configuration ## 
~~~xml
<plugin>
				<groupId>org.jolokia</groupId>
				<artifactId>docker-maven-plugin</artifactId>
				<version>0.12.0</version>
				<configuration>
					<images>
						<image></image>
						<image></image>
						<image></image>
                                         </images
~~~~~~~~~

La configuration de ce plugin contient plusieur images. Une de ces images est celle que nous générons à partir du goal (équivalent à un docker build)
~~~~
mvn docker:build
~~~~
Les autres images sont celles qui seront lancées automatiquement lors de l'execution de la commande (équivalente à un docker-compose up)

~~~
mvn docker:start
~~~
afin de satisfaire les dépendances entres images.
Les mêmes configurations que nous avons détaillées pour docker-compose se retrouvent dans la configuration du plugin:
* les links
~~~~
<links>
   <link> broker:amqp</link>
</links>
~~~
* les ports
~~~
<ports>
   <port>localhost:8081:8081</port>
</ports>
~~~
* les commandes
~~~
<cmd>
    <shell>service mysql start &amp;&amp; mysql -u root -e "create  database mediahome;" </shell>
</cmd>
etc