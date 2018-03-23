Welcome to the helloaula wiki!

***

As instruções abaixo é destinada para importar o projeto "Spring Boot" em uma instalação do Spring Tools Suite (STS).

# Procedimentos

1. Abra o **STS**;
2. Em File->Import, escolha a opção Maven > Check out Maven Projetos from SCM e clique em Next >
3. Em SCM URL, selecione e digite a URL do repositório: https://github.com/sergiobarbieri/helloaula.git e clique em Finish
3. O projeto hellodrummond deverá aparecer no Package Explorer
5. Com o botão direito do mouse apontado na raiz do projeto, escolha a opção Run As > Spring Boot App;
6. Deverá ocorrer o build do projeto e download das dependências;
7. A última mensagem da console deverá ser:
2018-02-28 12:25:12.879  INFO 8440 --- [  restartedMain] s.b.c.e.t.TomcatEmbeddedServletContainer : Tomcat started on port(s): 8080 (http)
2018-02-28 12:25:12.879  INFO 8440 --- [  restartedMain] b.c.d.h.HellodrummondApplication         : Started HellodrummondApplication in 2.335 seconds (JVM running for 3.106)
8. Valide o projeto entrado no navegador e digitando a URL:http://localhost:8888/hello

