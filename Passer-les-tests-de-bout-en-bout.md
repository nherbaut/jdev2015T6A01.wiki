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
etc.

## l'intégration avec les phases de maven ##
Typiquement, les phases standard de maven sont:

~~~
validate ~ le projet est-il bien formatté?
compile ~ le source compile-t-il ?
test ~ les tests unitaires passent-il?
package ~ le jar peut-il être généré? <--- en général, on s'arrête là sur les machines de développement.
integration-test ~ le service fonctionne-t-il dans sa globalité?
verify ~ le package satisfait à nos conditions de qualité?
install ~ publie le binaire localement
deploy ~ publie le binaire à l'extérieur
~~~

nos tests vont donc se brancher sur les integration-test pour prouver que le service fonctionne correctement. Pour le pouver, nous avons besoin de récupérer les images dockers des autres projets (définies dans le pom.xml), et de les executer en les liants entre elles.

~~~
<executions>
  <execution>
    <id>start</id>
    <phase>pre-integration-test</phase>
    <goals>
      <!-- "build" should be used to create the images with the artefacts -->
      <goal>build</goal>
      <goal>start</goal>
    </goals>
  </execution>
  <execution>
    <id>stop</id>
    <phase>post-integration-test</phase>
    <goals>
      <goal>stop</goal>
    </goals>
  </execution>
</executions>
~~~

Enfin, nous executons une série de [[tests d'intégration en utilisant Junit|https://github.com/nherbaut/jdev2015T6A01/blob/master/dvd2c-box/src/test/java/com/enseirb/telecom/dngroup/dvd2c/FullStackIntegrationTest.java]].