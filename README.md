# Finanças

Controle de gastos e receitas pessoais, feito para o celular. Um único arquivo HTML, sem cadastro, sem servidor e sem instalar nada.

**Acesse:** `https://cauas410.github.io/financas/`

## O que faz

- **Saldo do mês** com quanto entrou, quanto saiu e a comparação dos gastos com o mês anterior.
- **Gráfico por categoria** ("Para onde foi"). Toque numa categoria para filtrar a lista.
- **Lançamentos** de gastos e receitas com valor, categoria, descrição e data. Há botões Hoje e Ontem, e a descrição sugere o que você já usou antes (a categoria é preenchida sozinha).
- **Recorrentes**: cadastre aluguel, salário ou assinaturas uma vez e o app lança todo mês. Veja os próximos vencimentos na tela inicial e edite ou encerre quando quiser.
- **Busca** por descrição ou categoria.
- **Desfazer** ao excluir um lançamento, e **duplicar** para repetir um parecido.
- **Backup** em arquivo `.json` e **exportação em CSV** para Excel ou Google Planilhas.
- **Tema** claro, escuro ou automático.

## Privacidade

Os dados ficam só no navegador do seu aparelho (`localStorage`). Nada é enviado para servidor nenhum. Por isso:

- Limpar os dados do navegador apaga os lançamentos.
- Os dados não passam de um aparelho para outro sozinhos.
- Faça backup de vez em quando: **Menu (⋯) → Salvar backup**. Para restaurar, use **Restaurar backup**, que junta o arquivo aos lançamentos atuais.

## Como publicar no GitHub Pages

1. Envie os arquivos `index.html` e `README.md` para o repositório. Pelo site: **Add file → Upload files**.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`, e salve.
4. Espere cerca de um minuto. O endereço aparece no topo da mesma página: `https://cauas410.github.io/financas/`.

Para usar como app no celular, abra o endereço no navegador e escolha **Adicionar à tela inicial**.

## Rodar no computador

Basta abrir o `index.html` no navegador. Não precisa de build nem de dependências.

## Tecnologia

HTML, CSS e JavaScript puros, num arquivo só. A única coisa externa é a fonte Bricolage Grotesque, do Google Fonts. Sem internet, o app usa a fonte padrão do sistema e continua funcionando.
