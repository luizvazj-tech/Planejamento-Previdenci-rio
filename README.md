# Apuração e Planejamento Previdenciário (CNIS)

Página única (`index.html`), executada integralmente no navegador e sem servidor, destinada à apuração das regras de aposentadoria a partir dos dados do CNIS, à estimativa do valor do benefício com a continuidade das contribuições e ao planejamento contributivo e tributário (empregado, contribuinte individual e MEI).

## Como usar

Acesse a versão hospedada ou baixe o arquivo `index.html` e abra-o em qualquer navegador atualizado. O CNIS pode ser importado de duas formas: enviando o PDF do extrato (Meu INSS → “Extrato de Contribuição (CNIS)” → baixar PDF), por seleção ou arrastando o arquivo, ou colando o texto. A leitura do PDF ocorre inteiramente no navegador; nenhum dado é enviado a terceiros. PDFs digitalizados (imagem) não são lidos.

Não há importação automática a partir do Meu INSS: o INSS não disponibiliza API pública para terceiros, e o acesso exigiria as credenciais gov.br do segurado.

## Advertência

Os resultados são estimativas e dependem das premissas indicadas na própria página (índices de correção, teto, salário mínimo e tabelas de IRPF vigentes). Trechos marcados com ** (dois asteriscos) devem ser conferidos na legislação antes de uso em parecer ou peça.

## Testes automatizados

A pasta `tests/` contém 37 testes executados em navegador real (Chromium, via Playwright): 24 sobre o motor de cálculo, conferidos contra a legislação citada em cada caso, e 13 sobre a interface, abrangendo a leitura de PDFs do CNIS (retrato, paisagem com rotação de página, digitalizado, protegido por senha, arquivo inválido e extrato sem remunerações), o comportamento dos botões, a importação de JSON, a persistência no navegador, o botão Atualizar, a acessibilidade (axe-core, WCAG 2.1 A/AA) e o desempenho. Para executar: `npm install`, `npx playwright install chromium` e `npm test`. Os PDFs de teste, com dados fictícios, são gerados por `tools/gerar_fixtures.py` (requer reportlab). O relatório da auditoria de 08/12/2026 está em `docs/AUDITORIA.md`.

## Componentes de terceiros

O `index.html` embute o [pdf.js](https://github.com/mozilla/pdf.js) 4.10.38, da Mozilla Foundation, sob a licença Apache 2.0, utilizado exclusivamente para extrair o texto do PDF localmente.
