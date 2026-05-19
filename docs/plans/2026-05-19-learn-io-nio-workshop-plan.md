# Learn IO and NIO Workshop Plan

Data: 2026-05-19

## Objetivo

Construir um repositório incremental de Java IO e NIO com muitos exercícios curtos, todos guiados por testes.

O aluno deve:

- abrir uma classe de capítulo
- ler os links para a referência oficial
- encontrar testes marcados com TODO
- implementar o comportamento pedido
- fazer o teste passar

O objetivo do repositório não é ser uma biblioteca. É ser um laboratório de domínio técnico.

## Direção de produto

Inspirado no practical-reactor, mas adaptado para IO/NIO:

- classes de teste enumeradas por capítulo
- progressão explícita do básico ao avançado
- exercícios curtos e cumulativos
- comentários com links oficiais no topo de cada capítulo
- falha inicial intencional por exercício
- sem abstrações desnecessárias escondendo a API da JDK

## Estrutura proposta

- pom.xml
- README.md
- exercises/pom.xml
- exercises/src/test/java/workshop/
- exercises/src/test/resources/
- docs/plans/2026-05-19-learn-io-nio-workshop-plan.md

Fase futura opcional:

- solutions/ ou branch solutions
- hint/ como plugin ou utilitário simples

## Módulo inicial

Um único módulo exercises é suficiente no começo.

Dependências previstas:

- JUnit 5
- AssertJ
- sem dependências externas de runtime além da JDK

Motivo:

- IO/NIO da JDK já é o centro do aprendizado
- dependência mínima aumenta foco e portabilidade

## Mapa de capítulos

### 1. Byte Streams Fundamentals

Valida:

- InputStream e OutputStream
- leitura parcial
- EOF
- escrita incremental
- diferença entre read unitário e leitura em buffer

Arquivos previstos:

- exercises/src/test/java/workshop/c1_ByteStreamsFundamentalsTest.java

Exercícios alvo:

- ler bytes até EOF
- copiar stream para stream
- provar que leitura pode retornar menos bytes que o buffer disponível
- implementar utilitário simples de drain de stream

### 2. Character Streams and Charset Boundaries

Valida:

- Reader e Writer
- InputStreamReader e OutputStreamWriter
- UTF-8 vs charsets errados
- fronteira entre bytes e texto

Arquivos previstos:

- exercises/src/test/java/workshop/c2_CharacterStreamsAndCharsetsTest.java

Exercícios alvo:

- decodificar texto UTF-8 corretamente
- mostrar corrupção com charset errado
- implementar roundtrip texto para bytes para texto
- separar responsabilidade de encoding da lógica de leitura

### 3. Buffered IO and Efficiency Basics

Valida:

- BufferedInputStream
- BufferedOutputStream
- BufferedReader
- impacto semântico de buffering

Arquivos previstos:

- exercises/src/test/java/workshop/c3_BufferedIoTest.java

Exercícios alvo:

- usar buffering sem alterar conteúdo
- diferenciar flush de close
- usar readLine com entradas multi-linha
- provar comportamento com streams encadeados

### 4. Files, Path, and Files Utility API

Valida:

- Path
- Files
- leitura e escrita de arquivos
- diretórios temporários
- traversal básico

Arquivos previstos:

- exercises/src/test/java/workshop/c4_FilesAndPathsTest.java

Exercícios alvo:

- criar arquivo temporário
- escrever e reler conteúdo
- listar diretório
- copiar e mover arquivos
- validar atributos simples

### 5. ByteBuffer Fundamentals

Valida:

- ByteBuffer
- position, limit, capacity
- flip, clear, rewind, compact
- heap buffer vs direct buffer

Arquivos previstos:

- exercises/src/test/java/workshop/c5_ByteBufferFundamentalsTest.java

Exercícios alvo:

- escrever e ler com flip
- corrigir bug clássico de esquecer flip
- usar compact após leitura parcial
- comparar heap e direct buffer em comportamento

### 6. FileChannel Core Operations

Valida:

- FileChannel
- leitura e escrita com ByteBuffer
- operações posicionais
- transferTo e transferFrom

Arquivos previstos:

- exercises/src/test/java/workshop/c6_FileChannelTest.java

Exercícios alvo:

- ler arquivo via channel
- escrever em offset específico
- copiar conteúdo entre channels
- implementar utilitário de cópia com loop correto

### 7. Gather/Scatter and Structured Binary Data

Valida:

- scatter read
- gather write
- parsing binário simples
- estruturação por header/body

Arquivos previstos:

- exercises/src/test/java/workshop/c7_GatherScatterAndBinaryLayoutTest.java

Exercícios alvo:

- ler header e body em buffers separados
- remontar mensagem com gather write
- extrair inteiros e tamanhos
- evitar bugs de posição e limite

### 8. Custom Protocol Framing with ByteBuffer

Valida:

- framing manual
- partial reads
- mensagem incompleta
- protocolo com length-prefix

Arquivos previstos:

- exercises/src/test/java/workshop/c8_ProtocolFramingTest.java

Exercícios alvo:

- decodificar uma mensagem completa
- manter bytes residuais de uma mensagem parcial
- decodificar duas mensagens do mesmo buffer
- implementar acumulador simples

### 9. Non-Blocking Channels and Selector Basics

Valida:

- SelectableChannel
- SocketChannel
- ServerSocketChannel
- Selector
- interest ops
- selected keys

Arquivos previstos:

- exercises/src/test/java/workshop/c9_SelectorsFundamentalsTest.java

Exercícios alvo:

- registrar canal em selector
- reagir a OP_ACCEPT
- reagir a OP_READ
- limpar selected keys corretamente
- entender por que non-blocking muda o desenho do loop

### 10. Single-Threaded Event Loop in Plain NIO

Valida:

- loop de seleção
- estado por conexão
- fila de saída
- partial write

Arquivos previstos:

- exercises/src/test/java/workshop/c10_EventLoopDesignTest.java

Exercícios alvo:

- modelar estado por cliente
- reenfileirar escrita parcial
- atualizar interest ops dinamicamente
- evitar busy loop

### 11. File Locking, Memory-Mapped Files, and Zero-Copy

Valida:

- FileLock
- MappedByteBuffer
- transferTo
- tradeoffs de mmap

Arquivos previstos:

- exercises/src/test/java/workshop/c11_AdvancedFileIoTest.java

Exercícios alvo:

- adquirir lock exclusivo
- modificar conteúdo por mmap
- copiar com zero-copy
- reconhecer riscos de visibilidade e cleanup

### 12. NIO.2 Async APIs

Valida:

- AsynchronousFileChannel
- completion handlers
- Future da JDK
- composição simples de leitura assíncrona

Arquivos previstos:

- exercises/src/test/java/workshop/c12_AsynchronousFileChannelTest.java

Exercícios alvo:

- ler arquivo assincronamente
- escrever assincronamente
- usar CompletionHandler
- propagar erro corretamente

## Densidade desejada

Meta inicial:

- 12 capítulos
- 4 a 8 exercícios por capítulo
- 60 a 80 exercícios no total

Isso já dá sensação real de trilha, não só de showcase.

## Estratégia de implementação

### Task 1: Scaffold base do repositório

Arquivos:

- pom.xml
- README.md
- exercises/pom.xml

Teste ou validação primeiro:

- mvn test deve compilar o módulo mesmo sem testes ainda

Implementação:

- criar parent pom
- criar módulo exercises
- configurar JUnit 5 e Surefire

Comando de validação:

- mvn test

Resultado esperado:

- build verde com estrutura mínima

Escopo:

- não criar capítulos ainda

### Task 2: Entregar trilha básica IO

Arquivos:

- exercises/src/test/java/workshop/c1_ByteStreamsFundamentalsTest.java
- exercises/src/test/java/workshop/c2_CharacterStreamsAndCharsetsTest.java
- exercises/src/test/java/workshop/c3_BufferedIoTest.java
- exercises/src/test/java/workshop/c4_FilesAndPathsTest.java

Teste ou validação primeiro:

- os testes devem compilar e falhar por TODO

Implementação:

- criar 4 capítulos iniciais
- colocar links oficiais no comentário da classe
- deixar falha intencional clara e legível

Comando de validação:

- mvn -pl exercises test

Resultado esperado:

- build falha por assertions ou TODO, não por estrutura quebrada

Escopo:

- apenas IO clássico e Files/Path

### Task 3: Entregar trilha intermediária de buffers e channels

Arquivos:

- exercises/src/test/java/workshop/c5_ByteBufferFundamentalsTest.java
- exercises/src/test/java/workshop/c6_FileChannelTest.java
- exercises/src/test/java/workshop/c7_GatherScatterAndBinaryLayoutTest.java
- exercises/src/test/java/workshop/c8_ProtocolFramingTest.java

Teste ou validação primeiro:

- mvn -pl exercises -Dtest=c5_ByteBufferFundamentalsTest test

Implementação:

- adicionar capítulos de buffer e channel
- manter cada teste curto e incremental

Comando de validação:

- mvn -pl exercises test

Resultado esperado:

- trilha de NIO básico e intermediário pronta

Escopo:

- ainda sem selectors

### Task 4: Entregar trilha avançada de selectors e event loop

Arquivos:

- exercises/src/test/java/workshop/c9_SelectorsFundamentalsTest.java
- exercises/src/test/java/workshop/c10_EventLoopDesignTest.java

Teste ou validação primeiro:

- falha compilando por TODO intencional, sem flaky network tests

Implementação:

- usar recursos locais e portas efêmeras
- evitar testes frágeis dependentes de timing excessivo

Comando de validação:

- mvn -pl exercises test

Resultado esperado:

- aluno passa a entender a ponte conceitual para Netty, Kafka, Redis clients e servidores NIO próprios

Escopo:

- foco em modelo mental e loop

### Task 5: Entregar trilha avançada de file IO e NIO.2

Arquivos:

- exercises/src/test/java/workshop/c11_AdvancedFileIoTest.java
- exercises/src/test/java/workshop/c12_AsynchronousFileChannelTest.java

Teste ou validação primeiro:

- executar capítulos isolados

Implementação:

- adicionar locking, mmap, zero-copy e async file channel

Comando de validação:

- mvn -pl exercises test

Resultado esperado:

- fechar a trilha com tópicos que normalmente ficam faltando em materiais introdutórios

Escopo:

- sem entrar em AIO de socket se isso piorar a clareza

## Regras de desenho dos exercícios

- cada teste deve exercitar uma ideia só
- cada capítulo deve crescer de simples para composto
- comentários devem linkar para docs oficiais da JDK
- quando houver armadilha clássica, o teste deve expor a armadilha
- falhar por fail("TODO ...") é aceitável no começo
- depois, onde fizer sentido, falhar por assert real contra comportamento esperado

## Riscos

- transformar a trilha em referência enciclopédica em vez de laboratório
- criar testes flakey em selector ou network
- usar abstrações helper demais e esconder a API real
- misturar IO clássico, NIO e NIO.2 cedo demais

## Recomendação

Implementar em ondas:

1. scaffold
2. IO clássico
3. buffers e channels
4. selectors e event loop
5. tópicos avançados

Essa ordem mantém a progressão nítida e evita um repositório que parece avançado no nome, mas caótico na experiência real.
