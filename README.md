# IFFar Santo Augusto — Reservas esportivas

Versão inicial para homologação. HTML/CSS/JS sem compilação. Firebase SDK via CDN. Agenda diária pública; dados pessoais em coleção privada. Não há envio de e-mail.

## Instalação
1. Crie dois projetos exclusivos em https://console.firebase.google.com/ (teste e produção). Em cada um, crie Firestore em modo produção e registre um aplicativo Web. Ative Authentication > Sign-in method > Google e informe o e-mail de suporte.
2. Copie a configuração Web para config.js. A chave Web não é uma senha; nunca publique credenciais de conta de serviço.
3. Instale Node.js LTS e execute `npx firebase-tools login`. Na pasta do projeto execute `npx firebase-tools deploy --only firestore --project ID_DO_PROJETO_TESTE`. Repita para produção apenas após homologação, usando o ID correto. Não use regras em modo teste.
4. No console Firestore crie a coleção `members`, documento cujo ID é exatamente o e-mail Google do primeiro administrador, campo string `role` com valor `admin`. Faça isso separadamente em cada ambiente.
5. Crie dois repositórios GitHub, um por ambiente. Publique os arquivos com config.js apontando ao projeto correspondente. Settings > Pages > Deploy from a branch > main > / (root). Em Authentication > Settings > Authorized domains adicione o domínio `SEU-USUARIO.github.io` (sem caminho). Para teste local adicione localhost se necessário.
6. Abra o endereço fornecido pelo Pages. Para teste local use `python -m http.server 8000` e abra http://localhost:8000 (não abra via file://).

## Operação
Entre com Google. Autorize usuários e comissão pelo e-mail exato; role disabled revoga acesso. Cadastre espaços com identificadores únicos, horário, duração em minutos e dias da semana. A agenda pública não mostra nomes ou finalidades. Solicitações ocupam o horário até rejeição ou cancelamento. Comissão aprova ou rejeita; usuário cancela a própria reserva. Administrador bloqueia horários livres. Atualize a página para consultar mudanças feitas por outras pessoas.

## Manutenção e limitações
- index.html: interface; style.css: aparência; app.js: lógica; config.js: ambiente; firestore.rules: autorização no servidor; firebase.json: implantação das regras.
- A configuração de horários e duração é definida no cadastro. Por segurança as regras só permitem alterar o nome de um espaço existente; para nova grade, cadastre outro identificador. A interface ainda não oferece arquivamento. Não altere a grade diretamente no console enquanto houver reservas.
- A validação de dias da semana e datas passadas é feita no navegador, não é uma garantia de segurança. Antes da produção, implemente validação confiável dessas políticas (por exemplo, Cloud Functions). Não há auditoria imutável separada; cada reserva guarda a última decisão. Não há agenda semanal/mensal, exportação ou notificações push nesta versão.
- Faça backup antes de mudanças: use exportação gerenciada do Firestore (pode exigir faturamento), proteja o bucket e teste restauração em projeto separado. Mantenha inventário dos administradores e política de retenção LGPD. Nunca copie dados pessoais reais para teste sem autorização.
- Versione alterações no Git; publique primeiro no repositório de teste, depois replique código e regras em produção preservando config.js de produção. Para rollback reverta o commit e reimplante as regras correspondentes. Revise custos e cotas do Firebase.

## Roteiro de homologação (manual, ainda não executado)
- Visitante consulta agenda mas não lê reservas privadas; conta não autorizada não reserva.
- Administrador cadastra espaço e autoriza duas contas; usuário reserva; outra conta tenta reservar simultaneamente o mesmo horário (apenas uma deve conseguir).
- Usuário não consegue aprovar nem mudar seu perfil; comissão aprova/rejeita; cancelamento libera horário; bloqueio impede reserva.
- Teste acesso direto via SDK, regras com Emulator Suite, datas inválidas, concorrência, revogação e isolamento dos projetos. Não use em produção antes de validar as regras e corrigir as limitações acima.
