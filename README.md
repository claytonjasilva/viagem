# Viagem de moto — versão final 2.1

Roteiro revisado em 13/12/2026, de 26/12/2026 a 03/02/2027.

## Abrir e publicar

Abra `index.html` ou `Planejamento_Geral_Viagem.html`. Os arquivos desta pasta devem ocupar a raiz do repositório `viagem`; não crie outra pasta `viagem` dentro dele. Publique pelo fluxo já configurado no GitHub Pages. O endereço depende da configuração do repositório; o caminho usual é `/viagem/`.

Esta entrega não executa commit, push ou publicação. Não contém instaladores, backups ou registros de testes.

## Arquivos mantidos

- `index.html`: entrada principal.
- `Planejamento_Geral_Viagem.html`: planejamento, reservas, orçamento, 17 mapas e diário. CSS, módulos JavaScript, linha de base e programação atual estão incorporados neste HTML. Arquivos externos separados de módulos, JSON e mapas eram duplicatas dispensáveis para a publicação.
- `viagem-sw.js`: cache para reabertura offline em HTTPS/localhost.
- `Mapas_Interativos.html`: encaminha o endereço antigo à seção dos mapas atuais.
- `roteiro-nordeste/index.html`: encaminha o endereço anterior do roteiro ao planejamento atual.
- `.gitignore`: evita incluir temporários e arquivos pessoais em commits futuros.
- `README.md`: estas instruções.

## Uso durante a viagem

No celular, abra a página com internet e aguarde “Pronto para consulta offline neste aparelho”. Salve o endereço completo do HTML nos favoritos/tela inicial. Mapas incorporados funcionam offline; detalhe online e cálculo de novas rotas exigem conexão.

Registros são locais ao navegador do aparelho. Não sincronizam por GitHub ou OneDrive. Exportar backup do diário continua disponível: a limpeza da pasta do projeto não remove essa função nem a linha de base preservada no aplicativo. O modo de teste também permanece nesta versão.

Antes de mudar de domínio, navegador ou aparelho, exporte os registros pelo aplicativo e restaure no destino. O redirecionamento da página antiga não converte registros de outros aplicativos ou esquemas de armazenamento.

## Conteúdo preservado

Natal substitui Pipa; João Pessoa com noite inicial de 07–08/01 pendente; Milagres 10–13/01; Maceió em 18/01, Aracaju em 19/01, Salvador em 20/01 (Carlinhos), hotel em 21–25/01; Arraial 29/01–01/02; retorno pelo Espírito Santo e Campos ao Rio em 03/02. Linha de base original R$ 34 mil e previsão revisada R$ 30.733,92. Nenhum sinal ou parcela foi presumido pago.

## Verificação desta limpeza

HTML principal e service worker mantidos byte a byte em relação aos arquivos atuais enviados. Removidos backups, temporários, ZIPs, instaladores, documentos de instalação/testes, script de recompilação e duplicatas externas já incorporadas ao HTML. Os redirecionamentos e o funcionamento do diário, mapas e uso offline foram conferidos na pasta final. Validação em Chromium com tela móvel simulada.
