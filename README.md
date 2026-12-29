# Indicador de ponto

Painel semanal de **licenças**, **faltas** e **horas extras** feito a partir do relatório
"Apuração Colaborador" (HRAP101) em PDF. Separa a **equipe administrativa** da **equipe operacional**,
mostra gráficos por colaborador e por dia, compara semanas, filtra por empresa, exporta para Excel e guarda o histórico de todas as semanas.

Tudo roda no navegador. Os PDFs **não são enviados a nenhum servidor**: são lidos no próprio computador.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (pode ser **privado** se o seu plano permitir Pages privado; em repositório público qualquer pessoa com o link abre o painel, mas **os dados dos PDFs nunca ficam no repositório**).
2. Envie todos os arquivos desta pasta para o repositório (botão **Add file > Upload files**, arrastando o conteúdo; o `index.html` já traz tudo dentro, não depende de nenhuma outra pasta).
3. Vá em **Settings > Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
4. Em um ou dois minutos o endereço aparece nessa mesma tela, no formato `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Como usar toda semana

1. Extraia o relatório do sistema e salve o PDF numa pasta (a mesma de sempre).
2. Abra o painel e clique em **Escolher pasta** (ou arraste a pasta para a caixa).
3. O painel lê só os PDFs novos, pula os que já leu e atualiza os indicadores.

No Chrome e no Edge, use **Lembrar uma pasta neste computador**. O painel passa a guardar o histórico num arquivo
`indicador-ponto-dados.json` dentro dessa pasta. Se a pasta for compartilhada (rede ou OneDrive), todos que usarem
a mesma pasta veem o mesmo histórico.

## Só você atualiza, todo mundo visualiza

- **Link normal** (para todos): abre só para visualização e exportação para Excel. Não tem envio de PDFs nem botões que alterem dados.
- **Link de administração** (só você): o mesmo endereço terminando em `#admin`, por exemplo `https://SEU-USUARIO.github.io/REPO/#admin`. Nele você escolhe a pasta com os PDFs e atualiza.

**Configurar uma vez (publicação automática):**
1. No GitHub, vá em *Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token*.
2. Em *Repository access*, escolha **Only select repositories** e marque só este repositório.
3. Em *Permissions > Repository permissions*, deixe **Contents: Read and write**. Defina um prazo de validade.
4. Abra o link com `#admin`, expanda *Semanas carregadas e dados*, preencha **usuario/repositorio** e o **token**, e clique em **Guardar**. O token fica só neste navegador, nunca no repositório.

**Toda semana:** abra o link com `#admin`, escolha a pasta com os PDFs novos. Os dados são publicados sozinhos (arquivo `indicador-ponto-dados.json`) e em 1 ou 2 minutos o link normal mostra tudo atualizado. O botão **Publicar agora** repete a publicação quando necessário.

Se a publicação automática falhar, use **Salvar dados** e envie o arquivo `indicador-ponto-dados.json` para a raiz do repositório (Add file > Upload files).

**Privacidade:** o arquivo de dados contém nomes, matrículas e ocorrências de ponto. Em repositório **público**, qualquer pessoa com o link consegue ler. Prefira repositório privado com Pages restrito à organização (disponível em planos pagos).

## Onde ficam os dados

- Cada navegador guarda o histórico em si mesmo (IndexedDB). Limpar os dados do navegador apaga esse histórico.
- Para levar o histórico a outro computador: em **Semanas carregadas e dados**, use **Salvar dados** e, no outro
  computador, **Abrir dados**.
- Reenviar a mesma semana substitui os dados dela. Se houver duas extrações da mesma semana, vale a mais recente.

## Mudar a lista da equipe administrativa

Edite o arquivo `equipe-administrativa.json` aqui no GitHub (ícone de lápis), uma linha por pessoa:

```json
{ "matricula": 9636, "nome": "Emily Cristiny de Lima Miranda", "cargo": "Assistente Administrativo" }
```

Quem está nessa lista aparece em **Administrativo**; todos os outros do relatório aparecem em **Operacional**.
O nome precisa ser igual ao do relatório, sem se preocupar com acentos nem maiúsculas.
Depois de salvar (commit), o GitHub Pages leva um ou dois minutos para atualizar.

## Novidades

- **Filtro por empresa** em cada aba (Todas as empresas ou uma empresa).
- **Resumo por colaborador**: tabela ao lado do gráfico, ordenável, com total e botão **Exportar Excel** (abas Resumo, Detalhe, Semanas e Filtros).
- **Filtro por período**: calendário suspenso (De / até) para escolher qualquer intervalo de dias, com atalhos "Última semana", "Últimos 30 dias" e "Tudo". Períodos de até 31 dias aparecem dia a dia; maiores, semana a semana.
- **Comparativo de semanas**: variação contra a semana anterior nos indicadores e no gráfico/tabela de semanas.
- **Exportar base completa (Excel)** em *Semanas carregadas e dados*.

## Versão para usar sem internet

`indicador-ponto-offline.html` é o mesmo painel em um único arquivo (o `index.html` também é autônomo).
Baixe e abra com duplo clique no Chrome ou Edge. Essa versão tem a lista de administrativos embutida (não lê `equipe-administrativa.json`).

## Pontos de atenção na leitura dos dados

- O código 501 ("Faltas e Atrasos e Saídas") mistura falta de dia inteiro e atraso/saída. O painel trata como
  falta de dia inteiro quando não há marcação e o tempo é de 7h00 ou mais; o resto entra em "Atrasos e saídas".
- Se a extração for feita no último dia do período, esse dia ainda está em aberto. Há uma opção para ignorá-lo.
- Colaboradores que aparecem com falta em todos os dias úteis, sem nenhuma marcação, são sinalizados: vale conferir
  se eles batem ponto nesse sistema.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O painel (autônomo: a biblioteca pdf.js já está dentro dele) |
| `indicador-ponto-dados.json` | (você cria) Dados publicados para o modo de visualização |
| `equipe-administrativa.json` | Lista da equipe administrativa |
| `indicador-ponto-offline.html` | Versão de arquivo único com a equipe embutida |
| `LICENSE-pdfjs.txt` | Licença do pdf.js (Mozilla, Apache 2.0) |
| `.nojekyll` | Diz ao GitHub Pages para servir os arquivos como estão |
