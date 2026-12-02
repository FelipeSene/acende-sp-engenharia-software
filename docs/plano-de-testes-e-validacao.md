# ACENDE SP — Plano de testes, validação e contribuição

Este documento orienta a validação dos artefatos e das funcionalidades planejadas para o marketplace ACENDE SP. Os cenários são critérios para uma implementação futura; não afirmam que a plataforma já esteja implementada.

## 1. Objetivos e escopo

Verificar se o catálogo, a busca e os filtros ajudam consumidores a encontrar soluções solares; se as páginas de produto e os contatos apresentam informações compreensíveis; se fornecedores conseguem solicitar cadastro; e se usuários conseguem gerenciar favoritos. Também validar a proposta de divulgação patrocinada e comissões sem confundir publicidade com resultados orgânicos ou apresentar cobrança sem informação e consentimento adequados.

O escopo funcional inclui catálogo, busca, filtros, página de produto, contato com fornecedor, cadastro de fornecedor, conta do usuário e favoritos. Inclui ainda a clareza das regras de monetização e a experiência dos perfis consumidor, fornecedor e instalador. Segurança, acessibilidade, usabilidade, compatibilidade e desempenho básico serão avaliados como atributos de qualidade. Pagamento, contratação, dimensionamento técnico e integração com fornecedores só serão testados se forem incluídos nos requisitos e implementados.

**Fora do escopo:** certificar a qualidade ou a segurança elétrica dos produtos, garantir economia/geração de energia, auditar a operação comercial dos fornecedores ou simular transações financeiras reais. Usar dados fictícios ou anonimizados em testes.

## 2. Tipos e níveis de teste

Adotar os níveis de teste de software associados a Sommerville, começando pelo comportamento de cada parte e avançando até a validação com usuários:

1. **Teste de componentes/unidade:** validar isoladamente regras de busca e filtros, validação de campos, cálculo/apresentação de comissão quando especificado e inclusão/remoção de favoritos.
2. **Teste de integração:** verificar a comunicação entre interface, catálogo e dados; conta e favoritos; formulário de fornecedor e armazenamento; e, se existir, contato e serviço de mensagens. Usar serviços simulados quando integrações externas não estiverem disponíveis.
3. **Teste de sistema:** percorrer os fluxos completos em ambiente semelhante ao de uso, verificando requisitos funcionais e atributos de qualidade, inclusive acessibilidade básica, compatibilidade e tempos de resposta acordados.
4. **Teste de aceitação/validação:** confirmar com consumidores e fornecedores representativos se os fluxos atendem às necessidades e se as informações comerciais são claras. O aceite é baseado nos critérios definidos nos requisitos, não apenas na ausência de erros.

Executar testes **positivos** (entradas e fluxos válidos), **negativos** (dados inválidos, ausentes ou situações de falha) e **regressivos** (repetir os casos relevantes após uma correção para evitar reincidência).

## 3. Casos de teste essenciais

Pré-condição geral: ambiente de teste isolado com produtos e fornecedores fictícios, uma conta de teste e, quando aplicável, um serviço de contato simulado. Registrar resultado esperado e obtido, versão/build e evidência sem dados pessoais reais.

| ID | Fluxo | Tipo | Ação | Resultado esperado |
|---|---|---|---|---|
| CT-01 | Catálogo e busca | Positivo | Abrir o catálogo e buscar um termo presente nos dados de teste. | Produtos compatíveis são exibidos com nome e informações coerentes; estado vazio não aparece indevidamente. |
| CT-02 | Filtros | Positivo | Aplicar um filtro disponível e combinar dois filtros. | A listagem respeita todos os critérios e permite removê-los. |
| CT-03 | Busca | Negativo | Pesquisar termo sem correspondências e submeter uma busca vazia ou só com espaços. | Exibir estado vazio/ orientação clara; não travar nem apresentar resultados incompatíveis. |
| CT-04 | Produto | Positivo | Abrir um produto a partir do catálogo. | Detalhes, fornecedor e chamada para contato correspondem ao item selecionado. |
| CT-05 | Contato | Positivo | Acionar o contato em um produto com fornecedor de teste ativo. | Exibir o canal ou confirmação previstos, sem perder o contexto do produto. |
| CT-06 | Contato | Negativo | Tentar contato sem canal configurado ou após falha do serviço simulado. | Informar que o contato não pôde ser concluído e oferecer próximo passo; não indicar envio bem-sucedido. |
| CT-07 | Cadastro de fornecedor | Positivo | Enviar formulário válido com campos obrigatórios e consentimentos requeridos. | Confirmar recebimento ou revisão pendente; não afirmar aprovação automática se ela não ocorreu. |
| CT-08 | Cadastro de fornecedor | Negativo | Omitir campo obrigatório ou informar e-mail inválido. | Indicar os campos a corrigir, preservar entradas não sensíveis e impedir envio inválido. |
| CT-09 | Favoritos | Positivo | Autenticar uma conta de teste, favoritar e desfavoritar um produto. | Estado é atualizado e permanece consistente ao navegar ou recarregar, conforme o requisito. |
| CT-10 | Favoritos | Negativo | Tentar favoritar sem autenticação ou abrir lista sem favoritos. | Solicitar autenticação quando necessária ou exibir estado vazio; não alterar favoritos de outra conta. |
| CT-11 | Patrocínio e comissão | Positivo | Visualizar produto patrocinado e informação de comissão aplicável. | Identificar claramente o conteúdo patrocinado e explicar a comissão no contexto definido pelo requisito. |
| CT-12 | Patrocínio e comissão | Negativo | Exibir resultados mistos e procurar indicação de patrocínio ou informação de comissão ausente. | Não apresentar anúncio como resultado orgânico; sinalizar informação comercial ausente para correção, sem inventar valores. |

Adaptar os casos aos requisitos aprovados e adicionar critérios mensuráveis (por exemplo, navegadores suportados e limite de resposta) antes da execução. Nenhuma comissão deve ser calculada ou exibida sem regra de negócio definida.

## 4. Validação com usuários reais

Convidar, com consentimento, pessoas que representem consumidores interessados em energia solar e fornecedores/instaladores. Registrar o perfil de uso de forma agregada, sem coletar dados desnecessários. Realizar sessões moderadas com protótipo ou sistema de teste e tarefas como:

- encontrar uma solução para uma necessidade apresentada e comparar opções;
- localizar detalhes e identificar como contatar o fornecedor;
- iniciar o cadastro de fornecedor e entender quais informações são solicitadas;
- localizar um produto patrocinado e explicar como o reconheceu;
- salvar e recuperar um favorito (quando o fluxo estiver disponível).

Observar conclusão da tarefa, erros, pedidos de ajuda, tempo aproximado e comentários. Ao final, perguntar se informações, rótulos e próximos passos foram compreendidos. Não sugerir respostas durante a tarefa. Apresentar resultados agregados, limitações da amostra e problemas encontrados; obter autorização antes de gravar áudio ou imagem. Corrigir bloqueios antes de ampliar o teste e repetir a validação dos fluxos afetados. O número de participantes e os critérios de sucesso devem ser combinados com a equipe conforme o tempo e o estágio do projeto, sem alegar representatividade estatística indevida.

## 5. Registro, correção e reteste de falhas

Registrar cada falha em uma issue com: identificador, resumo, ambiente/versão, pré-condições, passos para reproduzir, resultado esperado e obtido, evidência sem dados pessoais, impacto e severidade. Classificar severidade em bloqueadora, alta, média ou baixa; prioridade de correção é definida separadamente pela equipe. Não incluir credenciais, tokens ou dados reais.

Fluxo: **reportar → reproduzir e confirmar → priorizar/atribuir → corrigir em branch → revisar via PR → executar o caso original e regressão → fechar a issue com referência à correção**. Se não for reproduzível, registrar o que foi tentado e pedir dados adicionais seguros. Se a correção não resolver ou causar regressão, reabrir a issue e documentar o novo resultado. Não fechar falhas apenas por haver uma alteração de código.

## 6. Organização do repositório e fluxo Git

Estrutura sugerida para os artefatos do projeto:

```text
README.md
docs/
  requisitos/
  modelagem/
  plano-de-testes-e-validacao.md
prototipos/
testes/
```

Manter os diretórios apenas quando houver conteúdo; não versionar dados pessoais, credenciais, arquivos gerados ou dependências. Cada artefato deve indicar versão/data e manter referências aos requisitos relacionados. Caso o produto seja implementado, adicionar diretórios de aplicação conforme a arquitetura acordada, sem misturar código, protótipos e evidências de teste.

1. Manter `main` estável e integrar mudanças por branches curtas: `docs/<assunto>`, `feat/<assunto>`, `fix/<assunto>` ou `test/<assunto>`.
2. Fazer commits pequenos, coerentes e escritos no imperativo, por exemplo: `docs: documenta casos de teste do catálogo`. Cada commit deve representar uma unidade revisável; não incluir alterações não relacionadas.
3. Abrir Pull Request para `main` com objetivo, issue relacionada, arquivos alterados, verificações realizadas e limitações. Solicitar revisão de outro integrante; tratar comentários e confirmar que o escopo continua adequado antes do merge.
4. Após aprovação e verificações, integrar pelo método acordado pela equipe (preferencialmente squash para manter histórico conciso, se essa for a convenção do projeto), remover a branch já integrada e atualizar a cópia local.
5. Ao concluir uma versão validada, criar uma tag anotada seguindo versionamento semântico (`vMAJOR.MINOR.PATCH`) quando aplicável. Para entregas acadêmicas sem software implantável, a equipe pode usar uma tag de marco (`entrega-<marco>`); registrar nela o conteúdo e a data da entrega. Não marcar como release validada uma versão que não passou pelos critérios definidos.

### Contribuição dos integrantes

Distribuir e registrar responsabilidades de forma explícita, sem presumir nomes ou contribuições individuais neste documento. A equipe pode usar uma tabela na entrega:

| Integrante | Responsabilidade acordada | Artefatos/PRs/issues contribuídos | Revisão/validação realizada |
|---|---|---|---|
| Preencher pela equipe | Ex.: requisitos, modelagem, testes, protótipo ou revisão | Links e identificadores verificáveis | Evidência da atividade |

Dividir o trabalho em tarefas revisáveis, compartilhar decisões e registrar a contribuição por artefatos, histórico de commits e revisões, não apenas por quantidade de commits. Cada integrante deve comunicar impedimentos e revisar o trabalho de outra pessoa sempre que possível.

## 7. Roteiro de apresentação (~2 min 30 s)

> Olá! Vamos apresentar o ACENDE SP, um marketplace de energia solar pensado para aproximar consumidores, fornecedores e instaladores. A proposta reúne catálogo, busca e filtros, páginas de produtos, contato com fornecedores, cadastro de empresas e profissionais e uma área de usuário com favoritos. Também considera a divulgação patrocinada e as comissões como formas de monetização, que precisam ser explicadas de forma transparente.
>
> Para verificar se a solução atende aos requisitos, organizamos os testes em níveis. Primeiro, testamos componentes, como a validação de formulários e a lógica de filtros. Depois, verificamos a integração entre catálogo, conta, favoritos e contato. Em seguida, percorremos os fluxos no sistema como um todo. Por fim, fazemos a validação com consumidores e fornecedores, que representam os principais perfis de uso.
>
> Os cenários incluem situações positivas e negativas. Por exemplo: encontrar um produto usando filtros, abrir seus detalhes e iniciar o contato; e também pesquisar algo sem resultados, enviar um cadastro incompleto ou tentar contato quando o serviço está indisponível. Esperamos mensagens claras, sem indicar sucesso quando uma ação falhar. Para conteúdo patrocinado, vamos verificar se a identificação é visível e se informações comerciais não são inventadas ou confundidas com resultados orgânicos.
>
> Na validação com usuários, vamos pedir tarefas concretas, observar dúvidas e dificuldades e registrar os resultados sem coletar dados pessoais desnecessários. Cada falha terá passos para reprodução, impacto, evidência segura, responsável e prioridade. Depois da correção, repetiremos o teste original e os testes de regressão antes de fechar a ocorrência.
>
> Também adotamos um fluxo de colaboração: branches curtas, commits objetivos e Pull Requests revisados antes de integrar à branch principal. As responsabilidades e contribuições dos integrantes serão registradas por tarefas e artefatos verificáveis. Assim, o plano liga requisitos, testes, correções e trabalho em equipe, ajudando a evoluir o ACENDE SP com clareza e confiança. Obrigado!
