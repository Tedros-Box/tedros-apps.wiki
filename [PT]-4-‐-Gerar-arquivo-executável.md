
# Pre-requisitos 

- JRE 8.x
- [Innosetup-5.5.9](https://files.jrsoftware.org/is/5/innosetup-5.5.9.exe) ou [Outra alternativa](https://github.com/Tedros-Box/tedros-apps/blob/master/zips/innosetup-5.5.9.zip) instalado.
- [Projeto Startup criado](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-1-%E2%80%90-Configura%C3%A7%C3%A3o#criar-projeto-para-startup)


# Java packager

## Gerando o arquivo executável:

1. Abra o arquivo pom.xml do projeto **startup-tedros-box** e altere a declaração **mainClass** com o caminho da classe Main.java, no caso do nosso exemplo devemos alterar para **com.myproject.Main**

```xml
<artifactId>maven-assembly-plugin</artifactId>
  <configuration>
    <archive>
      <manifest>	
        <mainClass>com.myproject.Main</mainClass>
      </manifest>
    </archive>
```
2. Execute o comando ***mvn clean package*** no projeto

3. Abra o arquivo **javafxpackager.txt** localizado no projeto **startup-tedros-box**

Neste arquivo encontra-se o comando *javapackager*,  altere as seguintes propriedades:

- **BappVersion**, altere com a versão desejada, neste exemplo vamos usar 8.5
- **Bruntime**, altere com o caminho para a pasta do JRE 8 instalado.
- **srcfiles**, altere com o nome do jar gerado na pasta target, no nosso exemplo o jar gerado é **startup-tedros-box-1.0.0-jar-with-dependencies.jar**
- **appclass**, altere com o caminho da classe Main.java do projeto, no nosso exemplo é **com.myproject.Main** 

javapackager -deploy -BsystemWide=true -BappVersion=8.5 -Bicon="tedrosico.ico" -BshortcutHint=true -BuserJvmOptions=-Xmx=512m -BuserJvmOptions=-Xms=512m -**Bruntime**="***C:\Program Files\Java\jre1.8.0_261***" -native exe -outdir packages -outfile TedrosBox -srcdir target -**srcfiles** ***startup-tedros-box-1.0.0-jar-with-dependencies.jar***  -**appclass** ***com.myproject.Main*** -name "TedrosBox" -title "TedrosBox" -vendor "Tedros"

4. Depois de alterado copie o comando e abra um command shell na pasta raiz do projeto **startup-tedros-box\\** exatamente onde se encontra o arquivo **javafxpackager.txt**, cole o comando e execute.

5. Apos a execução sera informado o caminho onde foi gerado o arquivo executável, neste exemplo será em: **..startup-tedros-box/packages/bundles/TedrosBox-8.5.exe**
