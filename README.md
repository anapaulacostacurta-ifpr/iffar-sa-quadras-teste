# IFFar Santo Augusto — Reservas esportivas

Manual de instalação e manutenção — revisão de 27/11/2026.
Versão inicial para homologação. HTML/CSS/JS sem compilação, Firebase SDK via CDN e GitHub Pages. Agenda diária pública; dados pessoais em coleção privada. Não há envio de e-mail.

## 1. Pré-requisitos

Conta Google autorizada a administrar os projetos Firebase e conta GitHub com permissão de publicação. Navegador atualizado e pacote ZIP extraído. Não é necessário instalar Node.js, NPM, Firebase CLI, Git ou servidor local. Utilize contas institucionais quando possível.

## 2. Criar os ambientes Firebase

1. Acesse https://console.firebase.google.com/ e crie um projeto exclusivo de testes. Sugestão: `iffar-sa-quadras-teste` (ID sujeito à disponibilidade).
2. Em Build > Firestore Database, crie o banco padrão em modo produção. Escolha a região conforme a política institucional; a localização não pode ser alterada posteriormente.
3. Em Authentication > Sign-in method, habilite Google, selecione o e-mail de suporte e salve.
4. Em configurações do projeto > Geral > Seus aplicativos, registre um aplicativo Web (ícone </>). Não é necessário habilitar Firebase Hosting.
5. Copie os valores apiKey, authDomain, projectId e appId para o objeto firebaseConfig do arquivo `config.js`, preservando a exportação JavaScript. Confira o projectId. A chave Web não é uma senha; nunca publique credenciais de conta de serviço ou tokens privados.
6. Crie um segundo projeto exclusivo para produção, repetindo os passos quando o sistema estiver homologado. Não compartilhe bancos, usuários autorizados ou configurações entre ambientes.

## 3. Publicar as regras de segurança pelo navegador

1. No Firebase Console, confirme que está no projeto de testes.
2. Abra Build > Firestore Database > Regras (Rules).
3. Abra o arquivo `firestore.rules` do pacote em um editor de texto ou visualize-o no GitHub. Copie seu conteúdo integral (no GitHub, use Raw para visualizar o texto sem formatação).
4. Substitua todo o conteúdo do editor de regras do Firestore pelo texto copiado.
5. Clique em Publicar (Publish). Se houver erro, não libere acesso geral: revise o texto e tente novamente.
6. Use o simulador de regras (Rules Playground), quando disponível, para verificar acessos permitidos e negados. Ele não substitui testes integrados de transações e concorrência.
7. Na aba Índices, não é necessário criar índices compostos para o pacote atual: `firestore.indexes.json` contém listas vazias. Se uma consulta futura exigir índice, use o link de criação apresentado pelo Firestore e aguarde sua ativação.

Nunca use regras abertas como `allow read, write: if true`. Repita a publicação no projeto definitivo somente após homologação. Os arquivos firebase.json e firestore.indexes.json permanecem como referência técnica; não precisam ser executados.

## 4. Cadastrar o primeiro administrador

No Firestore Database > Dados, clique em Iniciar coleção. Informe `members` como ID da coleção. Crie um documento cujo ID seja exatamente o e-mail Google do administrador. Adicione o campo `role`, tipo string, valor `admin`, e salve. Repita separadamente em produção. Não use ID automático. Proteja o acesso ao console Firebase.

## 5. Publicar no GitHub Pages

1. Acesse https://github.com/ e crie um repositório de testes, por exemplo `quadras-teste`. Verifique se o plano e a visibilidade permitem GitHub Pages; em repositórios públicos, o código será público.
2. Em Add file > Upload files, envie os arquivos extraídos da pasta `iffar-quadras`, não o ZIP nem a pasta externa. O index.html deve ficar na raiz. Inclua `.nojekyll` se disponível. Confirme o commit na branch main.
3. Edite `config.js` pelo ícone de lápis do GitHub, se ainda não configurado, e salve o commit. Confira que aponta ao Firebase de testes.
4. Em Settings > Pages, escolha Deploy from a branch, main e / (root). Salve e aguarde a publicação. Abra a URL exibida pelo GitHub Pages.
5. No Firebase Console > Authentication > Settings > Authorized domains, adicione o domínio da página, por exemplo `SEU-USUARIO.github.io`, sem https:// e sem o caminho do repositório.
6. Abra o site publicado e entre com a conta do administrador. Cadastre um espaço e usuários de teste. Se o login falhar, confira o domínio autorizado, o provedor Google, o config.js e a permissão de pop-ups.

## 6. Operação
Entre com Google. Autorize usuários e comissão pelo e-mail exato; role disabled revoga acesso. Cadastre espaços com identificadores únicos, horário, duração em minutos e dias da semana. A agenda pública não mostra nomes ou finalidades. Solicitações ocupam o horário até rejeição ou cancelamento. Comissão aprova ou rejeita; usuário cancela a própria reserva. Administrador bloqueia horários livres. Atualize a página para consultar mudanças feitas por outras pessoas.

## 7. Manutenção pelo navegador

Edite arquivos pelo GitHub (ícone de lápis > Commit changes). Teste primeiro no repositório de homologação. Para alterar regras, mantenha `firestore.rules` versionado no GitHub e publique o conteúdo correspondente manualmente na aba Regras do Firebase Console. Alterar o arquivo no GitHub não atualiza as regras do Firebase automaticamente.

Para promover uma versão, crie o repositório definitivo (por exemplo `quadras`), publique os arquivos homologados, configure o `config.js` exclusivo de produção, publique as regras no projeto correto, cadastre o administrador e autorize o domínio. Não copie dados de teste. Registre a versão e a data de publicação.

Para rollback, recupere os arquivos da versão anterior pelo histórico de commits do GitHub e publique-os novamente, preservando o config.js do ambiente. Restaure as regras compatíveis pelo console; avalie a compatibilidade com os dados existentes antes da reversão.

A exportação gerenciada do Firestore pode ser acessada pelo Google Cloud Console, conforme permissões e faturamento. Proteja o bucket, defina retenção e teste restauração em projeto separado. Não confunda exportação de dados com backup do código ou das regras. Revise cotas, custos e acessos administrativos.

## 8. Limitações e cuidados técnicos
- index.html: interface; style.css: aparência; app.js: lógica; config.js: ambiente; firestore.rules: autorização no servidor; firebase.json: referência de configuração das regras.
- A configuração de horários e duração é definida no cadastro. Por segurança as regras só permitem alterar o nome de um espaço existente; para nova grade, cadastre outro identificador. A interface ainda não oferece arquivamento. Não altere a grade diretamente no console enquanto houver reservas.
- A validação de dias da semana e datas passadas é feita no navegador, não é uma garantia de segurança. Antes da produção, implemente validação confiável dessas políticas (por exemplo, Cloud Functions). Não há auditoria imutável separada; cada reserva guarda a última decisão. Não há agenda semanal/mensal, exportação ou notificações push nesta versão.
## 9. Roteiro de homologação (manual, ainda não executado)
- Visitante consulta agenda mas não lê reservas privadas; conta não autorizada não reserva.
- Administrador cadastra espaço e autoriza duas contas; usuário reserva; outra conta tenta reservar simultaneamente o mesmo horário (apenas uma deve conseguir).
- Usuário não consegue aprovar nem mudar seu perfil; comissão aprova/rejeita; cancelamento libera horário; bloqueio impede reserva.
- Teste acesso direto via SDK, datas inválidas, concorrência, revogação e isolamento dos projetos. Use o simulador de regras no console como verificação complementar. Testes automatizados de segurança podem exigir ferramentas adicionais em ambiente de desenvolvimento, mas não são requisito para publicar pelo navegador. Não use em produção antes de validar as regras e corrigir as limitações acima.

## Revisão 2 — navegação, cadastro e agenda semanal

Publique novamente `firestore.rules` na aba Regras do Firebase Console antes de atualizar os arquivos do GitHub Pages. Não é necessário Node.js. Preserve o config.js de cada ambiente. Faça backup antes da atualização. Novas coleções: `institutions` (name), `campuses` (name, institution), `profiles` (uid, name, institution, campus, registration, desired), com documento de perfil identificado pelo e-mail Google. `members` continua sendo a fonte de autorização efetiva; a função desejada não concede privilégios.

Primeiro administrador: mantenha o documento members com role admin conforme o manual. Após entrar, acesse Administração mesmo sem perfil, cadastre a instituição e o campus, depois clique em Meu cadastro para completar o perfil. Os demais usuários preenchem o cadastro no primeiro login; o administrador autoriza na tabela de usuários. Perfis são de cadastro único nesta versão. Para corrigir um perfil, um operador autorizado do Firebase Console deve verificar a identidade e editar o documento. A comissão pode consultar os dados de identificação para decidir reservas, mas não conceder permissões.

Espaços existentes devem receber institution e campus pela tela de edição. A grade de um espaço existente permanece imutável para evitar sobreposição de reservas; para outra grade, planeje a migração com a equipe técnica antes de criar outro identificador. Não mantenha dois identificadores ativos para a mesma quadra física. Campi não podem mudar de instituição após cadastro. Reservas antigas permanecem no histórico; informações de perfil ausentes aparecem como traço. A agenda semanal inicia no domingo e termina no sábado. Os dados de identificação não aparecem na agenda pública.

Homologação adicional: testar cadastro inicial, usuário sem autorização, aprovação e revogação, acesso da comissão, vínculo instituição/campus, edição de espaço, navegação semanal, cancelamento e histórico. Testar acesso direto ao Firestore com usuário sem privilégios. Esta revisão não foi executada contra Firebase real; permanecem as limitações anteriores de validação temporal no servidor e auditoria independente. A tabela de decisões usa os dados atuais do perfil, não uma cópia histórica. Não publicar em produção antes da homologação.

## Versão 3 — filtros, inativação e períodos

Atualize os arquivos no GitHub e publique as novas regras na aba Regras do Firestore pelo navegador. Preserve config.js. Faça backup antes. Documentos antigos sem `active` são considerados ativos. Inativar instituição ou campus oculta também seus espaços; não apaga históricos nem cancela reservas existentes. Reative os vínculos para voltar a exibi-los. A comissão filtra pelo mês/ano da utilização e por pendentes ou todas; limpe o mês para consultar todo o histórico. Autorizações pendentes, aprovadas e revogadas têm tabelas separadas.

No painel de espaços, o administrador pode bloquear ou reservar horários em um intervalo de datas e horas, respeitando a grade e os dias de funcionamento. A operação aceita até 500 horários, com diferença máxima de 366 dias entre datas. Os horários são verificados previamente e gravados em transações de até quatro horários, sem sobrescrever ocupações. Cada lote é atômico, mas o período completo não é: se houver falha ou concorrência, os lotes anteriores permanecem registrados e a interface informa a quantidade concluída. Confira a agenda e libere os horários individualmente se necessário. Reservas administrativas ficam confirmadas diretamente na agenda, sem registro na fila de solicitações. Para liberar, use o botão na agenda em cada horário administrativo. Horários fora da grade ficam cinza sem texto. Bloqueios explícitos mostram Bloqueado. Reservas novas têm um nome público da atividade/grupo; não informe nomes pessoais, matrícula ou e-mail. Detalhes públicos mostram nome, situação, data e horário. Reservas antigas sem título mostram apenas situação. Dados pessoais permanecem restritos.

Homologação: testar filtros, inativação e reativação em cascata, autorização, conflitos em períodos, liberação, detalhes públicos e regras com usuário não autorizado. Não foram executados testes integrados Firebase; permanecem as limitações anteriores de validação temporal, auditoria e edição de grade. Não publicar em produção antes da homologação.

## V4 — Administrador e comissão

O cadastro e a autorização oferecem o perfil combinado Administrador + Comissão (`admin_commission`). O perfil `admin` administra cadastros e espaços, mas não decide solicitações; `commission` decide solicitações; o combinado acumula ambos. Todos os perfis autorizados podem solicitar reservas. A função desejada não concede permissões.

**Migração:** antes de publicar a V4, no Firebase Console > Firestore > Dados > members, altere `role` de `admin` para `admin_commission` nos administradores que devem continuar decidindo reservas. Para o primeiro administrador com ambas as funções, use `admin_commission` em vez de `admin`. Publique as novas regras e os arquivos do site, preservando config.js. Não é necessário Node.js. Teste os quatro perfis e a revogação. A autorização combinada é uma opção de perfil, não um conjunto de campos independentes. Testes integrados Firebase ainda pendentes.

## V5 — Períodos maiores e autorizações

Após aprovar, o usuário passa à tabela de aprovados, com Alterar perfil e Revogar autorização; Salvar autorização aparece apenas para pendentes ou revogados. A revogação preserva o histórico e impede novas reservas. O administrador não pode revogar o próprio acesso pela interface. Para atualizar, preserve config.js e publique os arquivos no GitHub Pages. As regras Firestore da V4 permanecem iguais. Teste períodos de mais de quatro horas, múltiplos dias, conflitos e revogação no ambiente de homologação.


## V6 — Interface responsiva

Atualização visual da V5. Em telas até 700 px, formulários em uma coluna, menus adaptáveis e controles com altura mínima de 44 px. A agenda mantém sete dias com rolagem horizontal e coluna de horários fixa. Todas as tabelas permitem rolagem horizontal e acesso por teclado. Não há alteração de regras, configuração Firebase ou estrutura de dados. Preserve config.js e publique index.html, style.css e app.js no GitHub Pages.

Teste de homologação: em 320, 375, 768, 1024 e 1366 px, confira menus, formulários, rolagem das tabelas e agenda, foco por teclado e ações de reserva e administração. A atualização não elimina as limitações funcionais da V5.
