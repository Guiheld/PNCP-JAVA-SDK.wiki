# Instalação

[![Maven Central](https://img.shields.io/maven-central/v/solutions.held/pncp-java-sdk)](https://central.sonatype.com/artifact/solutions.held/pncp-java-sdk)

O **PNCP-JAVA-SDK** está publicado no **Maven Central** (canal recomendado) e também no **GitHub Packages**.

## Requisitos
- **Java 17+** (testado nas LTS 17, 21 e 25).
- Nenhuma credencial — a API de Consulta do PNCP é pública.

## Maven Central (recomendado)

**Maven**
```xml
<dependency>
    <groupId>solutions.held</groupId>
    <artifactId>pncp-java-sdk</artifactId>
    <version>0.1.0</version>
</dependency>
```

**Gradle (Kotlin DSL)**
```kotlin
implementation("solutions.held:pncp-java-sdk:0.1.0")
```

> Use sempre a versão mais recente indicada no badge acima.

## GitHub Packages (alternativa)

O GitHub Packages exige autenticação **mesmo para pacotes públicos**. Adicione o repositório e autentique com um token pessoal (escopo `read:packages`).

**`pom.xml`**
```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/Guiheld/PNCP-JAVA-SDK</url>
    </repository>
</repositories>
```

**`~/.m2/settings.xml`**
```xml
<servers>
    <server>
        <id>github</id>
        <username>SEU_USUARIO_GITHUB</username>
        <password>SEU_TOKEN_read:packages</password>
    </server>
</servers>
```

## Começo rápido

```java
import solutions.held.pncp.PncpConsultaClient;
import solutions.held.pncp.model.enums.ModalidadeContratacao;
import solutions.held.pncp.request.ConsultaContratacaoRequest;
import java.time.LocalDate;

PncpConsultaClient cliente = PncpConsultaClient.criar();

ConsultaContratacaoRequest consulta = ConsultaContratacaoRequest
        .builder(LocalDate.of(2024, 1, 1), LocalDate.of(2024, 1, 31), ModalidadeContratacao.PREGAO_ELETRONICO)
        .uf("SP")
        .build();

cliente.contratacoes()
        .streamPorPublicacao(consulta)
        .limit(100)
        .forEach(contratacao -> System.out.println(contratacao.objetoCompra()));
```

## Próximos passos
- **Consultas** por domínio (contratações, contratos, atas, PCA, instrumentos de cobrança)
- **Paginação** automática com `Stream`
- **Tratamento de erros** e **limites/resiliência**