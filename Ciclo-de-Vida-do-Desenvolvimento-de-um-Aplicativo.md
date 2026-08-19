# INTRODUÇÃO

O desenvolvimento de um aplicativo envolve diferentes etapas que precisam ser planejadas e executadas de forma organizada para que o resultado final atenda às necessidades dos usuários. Desde a definição da ideia inicial até a publicação e manutenção, cada fase possui uma função importante no desenvolvimento de uma aplicação.

Este trabalho apresenta as principais etapas do ciclo de vida do desenvolvimento de um aplicativo, abordando o planejamento, o levantamento de requisitos, a prototipagem, o desenvolvimento e suas boas práticas, os diferentes tipos de testes, o processo de publicação nas lojas oficiais e, por fim, a manutenção contínua do aplicativo.

Compreender essas etapas é importante para perceber que a criação de um aplicativo não se resume à programação. É necessário analisar as necessidades do projeto, desenvolver e testar suas funcionalidades, disponibilizá-lo aos usuários e continuar acompanhando seu funcionamento para realizar correções e melhorias.

# 1. FASES DO PROJETO

As fases de planejamento, levantamento de requisitos e prototipagem são muito importantes para o desenvolvimento de um projeto de software. Elas ajudam a organizar o projeto, entender o que o usuário precisa e visualizar como o sistema vai funcionar antes de ser desenvolvido completamente.

## 1.1. Planejamento

O planejamento é uma das primeiras etapas de um projeto e uma das mais importantes. Nessa fase, são definidos o escopo, os objetivos, as atividades, os recursos, os prazos e os possíveis riscos do projeto.

Um bom planejamento ajuda a equipe a entender melhor o que precisa ser feito e quais resultados devem ser alcançados. Também ajuda a organizar as tarefas e os recursos que serão utilizados.

Além disso, o planejamento pode evitar problemas técnicos, atrasos, mudanças desnecessárias e gastos inesperados. Por isso, ele serve como uma base para as outras etapas do projeto.

## 1.2. Levantamento de Requisitos

O levantamento de requisitos serve para entender o que o projeto precisa ter e o que os usuários esperam do sistema. Os requisitos são as funções e características que o sistema deverá apresentar.

Eles podem ser divididos em dois principais tipos:

* **Requisitos funcionais:** definem o que o sistema deve fazer, como cadastrar usuários, realizar uma compra ou gerar um relatório.
* **Requisitos não funcionais:** definem características de funcionamento do sistema, como ser rápido, seguro, fácil de usar e funcionar 24 horas.

Essa etapa é importante porque ajuda a equipe a entender exatamente o que o cliente precisa. Se os requisitos não forem bem definidos, podem acontecer erros, retrabalho, atrasos e aumento dos custos.

Algumas técnicas utilizadas para levantar requisitos são entrevistas, observação e workshops. Por meio delas, a equipe consegue conversar com os usuários e entender melhor suas necessidades.

## 1.3. Prototipagem

A prototipagem é a criação de uma representação inicial do sistema. Ela permite visualizar como o projeto poderá ficar antes de começar a programação completa.

O protótipo pode mostrar as telas, os botões, a navegação e algumas das funções do sistema. Assim, a equipe e o cliente conseguem ter uma ideia de como será o resultado final.

Também é possível identificar problemas e fazer alterações antes do desenvolvimento completo. Os protótipos podem ser apresentados aos usuários para receber opiniões e sugestões.

Existem três níveis principais de prototipagem:

* **Baixa fidelidade:** é mais simples e apresenta apenas as ideias principais.
* **Média fidelidade:** apresenta mais detalhes sobre a estrutura e a navegação.
* **Alta fidelidade:** é mais parecido com o sistema final, apresentando aparência e interação mais próximas do resultado definitivo.

A prototipagem traz benefícios como validar ideias, encontrar problemas mais cedo, economizar tempo e recursos e melhorar a comunicação entre a equipe e o cliente.

# 2. FASE DE DESENVOLVIMENTO E BOAS PRÁTICAS

A fase de desenvolvimento é o momento em que o planejamento e o protótipo definidos nas etapas anteriores são transformados em um aplicativo funcional. Nessa etapa, os desenvolvedores utilizam linguagens de programação e ferramentas específicas para implementar as funcionalidades, criar as interfaces e estabelecer a comunicação entre as diferentes partes do sistema.

O desenvolvimento de um aplicativo não consiste apenas na criação das telas. É necessário implementar a lógica responsável pelo comportamento do sistema e também definir como as informações serão armazenadas, consultadas e utilizadas. Por isso, a organização do código é fundamental para facilitar os testes, a correção de erros e futuras atualizações.

## 2.1. Ferramentas e linguagens de desenvolvimento

Para desenvolver aplicativos, são utilizadas ferramentas específicas que auxiliam na escrita, organização, execução e testes do código. Entre essas ferramentas estão as IDEs (*Integrated Development Environment*), ou Ambientes de Desenvolvimento Integrado.

Uma IDE reúne diferentes recursos necessários ao desenvolvimento em um único ambiente, como editor de código, ferramentas para execução e depuração, gerenciamento do projeto e recursos para testes.

### 2.1.1. Android Studio

O Android Studio é a IDE oficial para o desenvolvimento de aplicativos Android. Ele oferece ferramentas para escrever e organizar o código, criar interfaces, executar aplicativos, identificar erros e realizar testes.

O ambiente também permite utilizar dispositivos virtuais, conhecidos como emuladores, que simulam aparelhos Android dentro do computador. Dessa forma, o desenvolvedor pode executar e testar o aplicativo sem precisar utilizar um aparelho físico durante todas as etapas do desenvolvimento.

O desenvolvimento Android pode utilizar linguagens como Kotlin e Java, sendo Kotlin uma das principais linguagens recomendadas atualmente para o desenvolvimento Android.

### 2.1.2. Xcode

O Xcode é o ambiente de desenvolvimento utilizado para criar aplicativos destinados às plataformas da Apple. Assim como o Android Studio, ele reúne ferramentas para programação, execução, testes e análise dos aplicativos.

O Xcode também possui o Simulator, que permite executar uma representação virtual de dispositivos Apple, como iPhones e iPads, no computador. Esse recurso facilita os testes durante o desenvolvimento, embora os testes em dispositivos físicos continuem sendo importantes para verificar o comportamento real do aplicativo.

Para o desenvolvimento de aplicativos nas plataformas da Apple, uma das principais linguagens utilizadas é o Swift.

## 2.2. Transformação do protótipo em aplicativo funcional

O protótipo criado na etapa anterior representa a estrutura visual e a navegação planejada para o aplicativo, mas ainda não possui necessariamente as funcionalidades implementadas.

Durante o desenvolvimento, cada elemento do protótipo precisa receber um comportamento. Um botão, por exemplo, não deve apenas aparecer na tela: é necessário programar o que acontecerá quando o usuário interagir com ele.

Em um aplicativo de organização de estudos, por exemplo, poderia existir um botão chamado "Adicionar tarefa". Ao tocar nesse botão, o aplicativo pode abrir um formulário para que o usuário informe o nome da tarefa e sua data. Depois de receber essas informações, o sistema deve verificar os dados, armazená-los e atualizar a interface para mostrar a nova tarefa.

Dessa maneira, o desenvolvimento envolve a integração de diferentes partes do aplicativo, principalmente a interface, a lógica do sistema e os dados.

## 2.3. Organização das partes do aplicativo

Conforme um aplicativo cresce, seu código pode se tornar cada vez mais complexo. Para evitar que todas as responsabilidades fiquem misturadas, os projetos podem utilizar uma arquitetura que organize o sistema em diferentes partes.

Essa organização permite definir quais funções pertencem a cada parte do aplicativo, facilitando a compreensão, os testes e a manutenção do código.

De maneira geral, podem ser consideradas as seguintes responsabilidades:

### 2.3.1. Camada de interface

A camada de interface é responsável pela comunicação visual entre o usuário e o aplicativo. É nela que ficam elementos que o usuário consegue visualizar e utilizar, como telas, botões, menus, campos de texto e listas.

Essa camada recebe as ações do usuário e apresenta os resultados obtidos pelo sistema.

Por exemplo, quando o usuário toca em um botão "Salvar", a interface recebe essa ação e encaminha as informações necessárias para que o restante do sistema possa processá-las.

### 2.3.2. Camada de dados

A camada de dados é responsável pelo acesso e gerenciamento das informações utilizadas pelo aplicativo.

Essas informações podem estar armazenadas de diferentes maneiras, como em um banco de dados, em arquivos, no armazenamento local do dispositivo ou em serviços disponíveis pela internet.

É importante diferenciar a camada de dados do banco de dados. O banco de dados é um local ou sistema utilizado para armazenar informações, enquanto a camada de dados é a parte da aplicação responsável por acessar, buscar, armazenar e organizar essas informações. Por exemplo, em um aplicativo de tarefas, a camada de dados pode ser responsável por salvar uma nova tarefa e posteriormente buscá-la para que seja apresentada na tela.

### 2.3.3. Camada de domínio

A camada de domínio pode ser utilizada em aplicativos que possuem regras de negócio ou lógica mais complexa. Ela é responsável por concentrar determinadas regras que definem como o aplicativo deve funcionar.

Por exemplo, em um aplicativo escolar, uma regra poderia determinar que a média de um aluno deve ser calculada a partir de determinadas notas ou que uma tarefa cuja data já passou deve ser identificada como atrasada.

Essa camada não é obrigatória em todos os aplicativos. Em projetos menores, suas responsabilidades podem ser tratadas de outras maneiras. Sua utilização depende da complexidade e das necessidades do sistema.

Assim, uma representação simplificada da organização pode ser:

**Usuário → Interface → Lógica/Regra → Dados → Interface**

Essa separação de responsabilidades contribui para tornar o código mais organizado e facilitar sua manutenção e evolução.

## 2.4. Boas práticas no desenvolvimento

Além de implementar corretamente as funcionalidades, é importante seguir boas práticas de desenvolvimento. Elas ajudam a manter o código organizado, compreensível e preparado para futuras alterações.

### 2.4.1. Separação de responsabilidades

Cada parte do sistema deve possuir uma função bem definida. Isso evita que diferentes responsabilidades sejam concentradas no mesmo local do código.

Por exemplo, uma parte responsável pelo acesso aos dados não deve também ser responsável por controlar toda a interface do aplicativo.

A separação facilita a identificação de problemas e permite que alterações sejam realizadas em uma parte do sistema sem afetar desnecessariamente as demais.

### 2.4.2. Utilização de nomes claros

Variáveis, funções, classes e arquivos devem possuir nomes que indiquem sua finalidade.

Por exemplo, nomes como `nomeUsuario`, `calcularMedia()` e `buscarProdutos()` são mais fáceis de compreender do que nomes genéricos como `x`, `funcao1()` ou `coisa()`.

A utilização de nomes claros facilita a leitura do código, principalmente quando diferentes desenvolvedores trabalham no mesmo projeto.

### 2.4.3. Evitar código repetido

Quando uma mesma lógica é escrita diversas vezes, o projeto pode se tornar mais difícil de manter. Por isso, quando possível, devem ser criadas funções ou estruturas reutilizáveis.

Dessa forma, se determinada regra precisar ser modificada, o desenvolvedor poderá realizar a alteração em um único local, evitando a necessidade de procurar e modificar diversas cópias do mesmo código.

### 2.4.4. Manter o projeto organizado

Arquivos, classes, funções e outros elementos do projeto devem ser organizados de maneira lógica.

Um projeto organizado facilita a localização de determinadas partes do código e permite que novos desenvolvedores compreendam mais rapidamente como o sistema funciona.

Essa organização também é importante quando o aplicativo precisa receber novas funcionalidades ou correções.

### 2.4.5. Pensar na manutenção

O desenvolvimento não deve considerar apenas o funcionamento da primeira versão do aplicativo. Depois de publicado, o sistema poderá receber correções, novas funcionalidades e adaptações.

Por isso, o código deve ser desenvolvido de maneira que facilite futuras alterações. Uma estrutura organizada reduz a dificuldade de corrigir problemas e implementar melhorias.

### 2.4.6. Considerar diferentes dispositivos

Aplicativos mobile podem ser utilizados em diferentes aparelhos, que podem apresentar tamanhos de tela, resoluções, versões de sistemas operacionais e características diferentes.

Por isso, durante o desenvolvimento, é necessário considerar a adaptação da interface e o funcionamento do aplicativo em diferentes dispositivos.

O uso de dispositivos virtuais durante o desenvolvimento auxilia nesse processo, mas os testes em aparelhos físicos também são importantes para verificar o comportamento real do aplicativo.

## 2.5. Exemplo de funcionamento

Para compreender como essas partes se relacionam, pode-se utilizar como exemplo um aplicativo de organização de estudos.

O usuário acessa o aplicativo e seleciona a opção "Adicionar matéria". Em seguida, informa o nome da disciplina e toca no botão "Salvar".

A partir disso, diferentes partes do aplicativo realizam suas funções:

1. **Interface:** recebe as informações inseridas pelo usuário;
2. **Lógica:** verifica e processa as informações;
3. **Camada de dados:** armazena as informações;
4. **Interface:** apresenta a nova matéria cadastrada ao usuário.

Esse processo demonstra que o aplicativo depende da comunicação entre suas diferentes partes para realizar uma tarefa aparentemente simples.

## 2.6. Importância das boas práticas

As boas práticas são importantes porque um aplicativo pode continuar sendo desenvolvido e modificado mesmo depois que sua primeira versão estiver pronta.

Um código desorganizado pode funcionar inicialmente, mas tende a se tornar mais difícil de compreender, testar e modificar conforme o projeto cresce.

Por outro lado, um código organizado facilita a identificação de erros, a realização de testes, a implementação de novas funcionalidades e o trabalho de diferentes desenvolvedores no mesmo projeto.

Dessa forma, as boas práticas não têm como objetivo apenas deixar o código visualmente organizado. Elas contribuem para tornar o desenvolvimento mais eficiente e facilitar a manutenção e evolução do aplicativo.

## 2.7. Síntese da fase de desenvolvimento

A fase de desenvolvimento transforma o planejamento e o protótipo em um aplicativo funcional. Para isso, são utilizadas linguagens de programação e ferramentas específicas, como o Android Studio e o Xcode.

Durante essa etapa, é necessário implementar a interface, a lógica e o gerenciamento dos dados, além de organizar essas responsabilidades de acordo com a complexidade do projeto.

A utilização de boas práticas, como a separação de responsabilidades, a escolha de nomes claros, a redução de código repetido e a organização do projeto, contribui para que o aplicativo seja mais fácil de testar, corrigir, manter e atualizar.

Portanto, o desenvolvimento de um aplicativo não consiste apenas em fazer o código funcionar. É necessário construir o sistema de maneira organizada, considerando tanto seu funcionamento atual quanto sua manutenção e evolução futuras.

# 3. ESTRATÉGIAS E TIPOS DE TESTES

Antes de discorrermos sobre cada modalidade de exame, é fundamental compreender que o campo de testes de software possui uma área de estudo acadêmico própria, com investigações sistemáticas divulgadas em congressos e publicações especializadas como as do IEEE e da ACM. Análises de mapeamento sistemático a respeito da validação de aplicações móveis, como a realizada por acadêmicos que compilaram dezenas de métodos de teste publicados desde 2009 até hoje, indicam que a área evoluiu de simples testes manuais para métodos automatizados e orientados por modelos.

## 3.1. Roteiros de Teste

Em vez de apenas "verificar o aplicativo", um roteiro de teste organiza o momento, o método e a profundidade em que cada tipo de verificação deve ocorrer. Investigações sobre testes de desempenho em nível de unidade, apresentadas em congressos internacionais de engenharia de software, sustentam a aplicação de testes em diversas camadas — unidade, integração e sistema — cada uma examinando uma parte distinta da aplicação. O roteiro de testes funcionais, por exemplo, assegura que cada recurso opere conforme o esperado através de testes de unidade, integração e sistema, diferenciando-se dos testes não funcionais que abordam aspectos como eficiência e facilidade de uso.

Uma prática recomendada por estudos na área é a combinação de métodos guiados e autônomos, e avaliações presenciais e remotas, dependendo do objetivo: avaliações remotas possibilitam que os participantes utilizem a aplicação em seus próprios dispositivos e ambientes, gerando informações sobre padrões de uso reais e sendo mais extensíveis, enquanto avaliações presenciais em ambiente controlado permitem observação direta e feedback imediato dos pesquisadores.

## 3.2. Testes de Unidade

Estudos comparativos publicados em simpósios de engenharia de software examinam distintas técnicas de teste de unidade aplicadas especificamente a plataformas móveis, analisando fatores como abrangência do código, tempo de execução e facilidade de manutenção dos testes. Investigações sobre testes de desempenho em nível de unidade defendem que a avaliação de desempenho já nessa camada — e não somente na interface final — possibilita a identificação de gargalos antes que estes impactem a experiência do usuário.

Outra vertente de pesquisa relevante aborda a criação automática de testes de unidade. Estudos recentes avaliam o uso de modelos de linguagem (LLMs) para gerar e atualizar casos de teste de forma automática conforme o código-fonte é alterado, diminuindo o esforço manual da equipe de desenvolvimento para manter o conjunto de testes atualizado.

## 3.3. Testes de Usabilidade

A referência mais frequentemente citada academicamente no campo da usabilidade é o Nielsen Norman Group (NN/g), fundado pelos pesquisadores Jakob Nielsen (PhD, ex-IBM e Sun Microsystems) e Don Norman (PhD, ex-diretor do Design Lab da UC San Diego). O grupo publicou uma das teorias mais impactantes sobre a escala de testes de usabilidade: é viável obter dados qualitativos relevantes com apenas cinco usuários, e dados quantitativos a partir de vinte participantes.

No que diz respeito aos formatos de teste, pesquisas na área identificam variações importantes no roteiro:

* **Testes guiados:** um facilitador orienta os participantes durante as tarefas, observa suas interações e faz perguntas em tempo real, permitindo aprofundar-se no processo mental do usuário.
* **Testes sem supervisão:** os voluntários realizam as atividades por conta própria, geralmente utilizando uma ferramenta que registra a tela e as ações. Esse método é mais ágil e permite alcançar um maior número de pessoas, mas oferece uma análise qualitativa menos aprofundada.

Uma metodologia descrita em um artigo científico na *Applied Sciences* (MDPI) sugere um modelo de referência para laboratórios de testes de usabilidade. Ela detalha desde a configuração física do espaço até os equipamentos essenciais, como gravadores de tela e microfones, para produzir informações consistentes e comparáveis entre diferentes pesquisas.

## 3.4. Avaliações em Aparelhos Reais

Estudos acadêmicos sobre testes em dispositivos móveis evidenciam uma falha significativa dos simuladores: sua incapacidade de replicar com precisão as circunstâncias de uso do mundo real.

Avaliar em equipamentos físicos é essencial para expor falhas de interações, demora no carregamento ou lentidão, pontos que podem não se manifestar em um ambiente de computador ou simulador.

Os métodos de avaliação em dispositivos reais normalmente incluem:

* **Configurações variadas de hardware e software:** diversidade de fabricantes, dimensões de tela e edições de sistema operacional.
* **Diversidade de contextos de uso:** a aplicação será empregada em cenários distintos — em casa, em locais com ruído ou silêncio, com conexão boa ou fraca — elementos que precisam ser levados em conta no planejamento das avaliações.
* **Verificações em nuvem de equipamentos físicos (device farms/cloud testing):** serviços que concedem acesso remoto a milhares de aparelhos concretos, possibilitando avaliar a adequação funcional e a experiência do utilizador sem a exigência de manter um local físico com equipamentos.

# 4. PROCESSO DE PUBLICAÇÃO NAS LOJAS OFICIAIS

Após o desenvolvimento e a realização dos testes, o aplicativo está pronto para ser disponibilizado aos usuários. Essa etapa corresponde ao processo de publicação nas lojas oficiais, responsáveis por distribuir aplicativos para dispositivos móveis. As duas principais plataformas são a Google Play Store, destinada aos dispositivos Android, e a Apple App Store, voltada aos dispositivos com sistema iOS. Cada uma delas possui requisitos específicos que devem ser atendidos antes da aprovação e disponibilização do aplicativo.

## 4.1. Google Play Console

O Google Play Console é a plataforma oficial utilizada para publicar aplicativos Android. O primeiro passo consiste na criação de uma conta de desenvolvedor, vinculada a uma conta Google. Após o cadastro, o desenvolvedor cria um novo aplicativo, informando seu nome, idioma principal, categoria e se será gratuito ou pago.

Em seguida, é necessário enviar o arquivo do aplicativo, preferencialmente no formato Android App Bundle (AAB), recomendado pelo Google por permitir uma distribuição mais otimizada para diferentes dispositivos. Além do arquivo, devem ser fornecidos materiais que serão exibidos na loja, como ícone, capturas de tela, descrição curta e completa, classificação indicativa e política de privacidade.

Outro requisito importante é o preenchimento de informações relacionadas à segurança e ao uso do aplicativo, incluindo o público-alvo, as permissões solicitadas e o tratamento dos dados dos usuários. Antes da publicação definitiva, o Google permite que o aplicativo seja disponibilizado em ambientes de teste interno, fechado ou aberto, possibilitando a identificação e correção de falhas.

Após todas essas etapas, o aplicativo passa por uma revisão realizada pelo Google para verificar se está de acordo com as políticas da plataforma. Somente depois da aprovação o aplicativo é publicado na Google Play Store e fica disponível para download.

## 4.2. Apple App Store

A publicação de aplicativos para dispositivos iOS é realizada por meio do App Store Connect, plataforma oficial da Apple. Para isso, o desenvolvedor deve participar do Apple Developer Program, requisito obrigatório para distribuir aplicativos na App Store.

O aplicativo é desenvolvido e enviado utilizando o Xcode e, posteriormente, são cadastradas todas as informações necessárias, como nome, descrição, categoria, capturas de tela, ícone, classificação etária e informações sobre privacidade.

Antes da publicação oficial, a Apple disponibiliza o TestFlight, ferramenta que permite distribuir versões de teste para usuários convidados. Esse processo auxilia na identificação de possíveis problemas antes da versão final ser disponibilizada ao público.

Após o envio, o aplicativo passa pela App Review, processo de análise realizado pela Apple. Nessa etapa são avaliados aspectos como funcionamento, desempenho, segurança, proteção de dados, qualidade da interface e conformidade com as diretrizes da empresa. Apenas os aplicativos aprovados são publicados na App Store.

# 5. MANUTENÇÃO CONTÍNUA

O desenvolvimento de um aplicativo não termina quando ele é publicado, mas sim depois que começa a ser utilizado pelos usuários, podem aparecer novos problemas, erros ou até novas necessidades. Por isso, é necessário realizar uma manutenção contínua para garantir que o aplicativo continue funcionando corretamente.

A manutenção pode envolver a correção de bugs, melhorias de desempenho, atualizações de segurança, criação de novas funções, alterações na interface e adaptações para novas versões do Android ou iOS. Também é importante considerar os problemas relatados pelos próprios usuários, por causa que eles podem ajudar a equipe a identificar situações que não foram encontradas durante os testes.

## 5.1. Monitoramento de bugs

Bug é um erro ou comportamento inesperado que acontece durante a utilização de um aplicativo. Um exemplo seria um botão que deveria abrir uma determinada tela, mas acaba fechando o aplicativo.

Após a publicação, é importante monitorar esses erros para descobrir onde e quando eles acontecem, quais versões do aplicativo são afetadas, em quais dispositivos ocorrem e quantos usuários podem estar sendo prejudicados.

Uma ferramenta utilizada para esse monitoramento é o Firebase Crashlytics. Segundo a documentação do Firebase, o Crashlytics ajuda os desenvolvedores a identificar, acompanhar e priorizar falhas que acontecem nos aplicativos. A ferramenta reúne problemas semelhantes e apresenta informações que ajudam a encontrar a causa dos erros e avaliar seu impacto. Também é possível acompanhar métricas relacionadas à estabilidade do aplicativo. (FIREBASE, 2026a).

Dessa forma, o monitoramento facilita a identificação dos problemas mais importantes e ajuda a equipe a decidir quais erros devem ser corrigidos primeiro.

## 5.2. Analytics

Além de acompanhar os erros, também é importante entender como os usuários utilizam o aplicativo. Para isso, podem ser utilizadas ferramentas de Analytics, que coletam e organizam dados sobre a utilização do sistema.

O Google Analytics para Firebase, por exemplo, permite registrar eventos que acontecem dentro do aplicativo, como acessos a determinadas telas ou utilização de funções. Esses dados podem ser analisados para entender quais partes do aplicativo são mais utilizadas e como os usuários interagem com ele. (FIREBASE, 2026b).

Com essas informações, a equipe consegue tomar decisões baseadas no uso real do aplicativo. Por exemplo, se uma determinada função for pouco utilizada ou se muitos usuários abandonarem uma etapa, isso pode indicar que ela precisa ser melhorada.

O Analytics também pode ser utilizado em conjunto com o Crashlytics. Dessa forma, os desenvolvedores conseguem relacionar informações sobre o comportamento dos usuários com falhas que aconteceram no aplicativo, facilitando a investigação dos problemas. (FIREBASE, 2026a).

## 5.3. Atualizações

Depois que os problemas são identificados e os dados de utilização são analisados, a equipe pode desenvolver e disponibilizar novas versões do aplicativo.

Uma atualização pode corrigir bugs, melhorar o desempenho, solucionar problemas de segurança, adicionar novas funções, modificar a interface ou adaptar o aplicativo a novas versões do sistema operacional.

Assim, a manutenção contínua permite que o aplicativo acompanhe as necessidades dos usuários e continue funcionando de maneira adequada ao longo do tempo. Portanto, a publicação não representa o fim do desenvolvimento, mas o início de uma nova etapa de acompanhamento, correção e melhoria do software.

# CONCLUSÃO

O desenvolvimento de um aplicativo envolve diversas etapas que estão relacionadas entre si, desde o planejamento inicial até a manutenção após sua publicação. O levantamento de requisitos e a prototipagem permitem definir as necessidades do projeto e organizar sua estrutura antes da programação. Em seguida, a fase de desenvolvimento transforma essas ideias em um aplicativo funcional, utilizando boas práticas para manter o código organizado e facilitar sua manutenção.

Os testes são fundamentais para identificar erros, verificar o funcionamento em diferentes dispositivos e avaliar a experiência dos usuários. Após essa etapa, o aplicativo pode ser publicado nas lojas oficiais, como a Google Play e a App Store. Porém, seu desenvolvimento não termina com a publicação, pois é necessário acompanhar seu funcionamento, corrigir bugs, analisar seu uso e realizar atualizações.

Assim, o ciclo de desenvolvimento demonstra que a criação de um aplicativo é um processo contínuo, no qual planejamento, desenvolvimento, testes, publicação e manutenção contribuem para a criação de uma aplicação mais funcional, estável e adequada às necessidades dos usuários.

# REFERÊNCIAS

ANDROID DEVELOPERS. **Arquitetura de apps.** Google, 2026. Disponível em: https://developer.android.com/topic/architecture?hl=pt-BR. Acesso em: 18 ago. 2026.

ANDROID DEVELOPERS. **Android Studio.** Google, 2026. Disponível em: https://developer.android.com/studio/. Acesso em: 18 ago. 2026.

ANDROID DEVELOPERS. **Compatibilidade do app no Android.** Google, 2026. Disponível em: https://developer.android.com/guide/app-compatibility?hl=en. Acesso em: 18 ago. 2026.

APPLE DEVELOPER. **Swift.** Apple, 2026. Disponível em: https://developer.apple.com/swift/. Acesso em: 18 ago. 2026.

APPLE DEVELOPER. **Xcode.** Apple, 2026. Disponível em: https://developer.apple.com/documentation/xcode. Acesso em: 18 ago. 2026.

BROWSERSTACK. **How to perform usability testing for mobile apps.** [S. l.], [s. d.]. Disponível em: https://www.browserstack.com/guide/usability-testing-for-mobile-apps. Acesso em: 18 ago. 2026.

FIREBASE. **Firebase Crashlytics.** Google, 2026. Disponível em: https://firebase.google.com/docs/crashlytics?hl=pt-br. Acesso em: 18 ago. 2026.

FIREBASE. **Google Analytics para Firebase.** Google, 2026. Disponível em: https://firebase.google.com/docs/analytics?hl=pt-BR. Acesso em: 18 ago. 2026.

IBM. **O que é o ciclo de vida de desenvolvimento de software (SDLC)?** IBM, 2026. Disponível em: https://www.ibm.com/br-pt/think/topics/sdlc. Acesso em: 18 ago. 2026.

MDPI. **Usability testing of mobile applications: a methodological framework.** Applied Sciences, v. 14, n. 5, 2024. Disponível em: https://www.mdpi.com/2076-3417/14/5/1792. Acesso em: 18 ago. 2026.

NIELSEN NORMAN GROUP. **How to conduct usability studies.** [S. l.], [s. d.]. Disponível em: https://www.nngroup.com/reports/how-to-conduct-usability-studies/. Acesso em: 18 ago. 2026.

PROCEEDINGS OF THE XVIII BRAZILIAN SYMPOSIUM ON SOFTWARE QUALITY. **Performance testing in mobile application.** Association for Computing Machinery (ACM), 2019. Disponível em: https://dl.acm.org/doi/10.1145/3364641.3364653. Acesso em: 18 ago. 2026.

SPRINGER LINK. **Mobile application testing in industrial contexts: an exploratory multiple case-study.** [S. l.], [s. d.]. Disponível em: https://link.springer.com/chapter/10.1007/978-3-319-22689-7_3. Acesso em: 18 ago. 2026.

SPRINGER LINK. **Towards unit testing of user interface code for Android mobile applications.** [S. l.], [s. d.]. Disponível em: https://link.springer.com/chapter/10.1007/978-3-642-22203-0_15. Acesso em: 18 ago. 2026.
