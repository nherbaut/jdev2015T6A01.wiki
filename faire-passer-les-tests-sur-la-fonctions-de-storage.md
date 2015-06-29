Les tests de services permettent de tester unitairement les images dockers à l'aide de mock REST.

Pour cela, nous utilison le framework de test MounteBank http://www.mbtest.org/ qui permet de créer des stub, des mocks, de proxies etc...

Dans le cadre du projet, des tests de services pour le storage ont été développés dans https://github.com/nherbaut/jdev2015T6A01/tree/master/service-test/storage.

* [[runtest.sh|https://github.com/nherbaut/jdev2015T6A01/blob/master/service-test/storage/runtests.sh]] lance un container docker, puis attend que ce container soit opérationel. Il lance en suite une suite de tests.
* [[service-test-storage.py|https://github.com/nherbaut/jdev2015T6A01/blob/master/service-test/storage/service-test-storage.py]] lance montebank, puis va lancer des requètes sur le storage, qui en retour va lancer des requètes sur ce qu'il croit être la box. 
   * Mountebank va enregistrer tous ces appels, et les rendre disponibles aux tests pour des vérifications ultérieures
   * Les tests vont également vérifier que le service stocke bien les infos (via une série de POST/GET).