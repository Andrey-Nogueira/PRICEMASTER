# Infinity Price

## Executar localmente

O aplicativo usa SQLite e não precisa de um serviço MySQL nem de pacotes Python externos. Com Python 3.9 ou superior:

1. Abra um terminal nesta pasta do projeto.
2. Inicie o servidor:

   ```powershell
   python server.py
   ```

3. Acesse <http://localhost:5173>.

O servidor cria as tabelas necessárias em `data/infinity_price.db` quando inicia. Esse banco já pode conter contas, catálogo, vendas e outros dados do aplicativo; faça uma cópia de segurança antes de movê-lo ou removê-lo.

## Recursos

- Calculadora com validação de margem e impostos, composição do preço, histórico editável e opção de salvar o detalhamento como PDF pela impressão do navegador.
- Catálogo de produtos e serviços com preços e controle opcional de estoque.
- Registro e acompanhamento de vendas do catálogo ou avulsas, com preço unitário próprio, atualização de pagamento e histórico automático no extrato.
- Cadastro e edição de clientes com CPF, contatos, endereço, forma de pagamento e situação da cobrança.
- Cadastro local de integrantes da equipe, sem criação de contas ou permissões de acesso.
- Entrar: qualquer e-mail válido e senha preenchida abrem a área isolada de demonstração deste navegador; essas credenciais não são verificadas nem usadas para acessar dados de contas cadastradas.
- Após um cadastro bem-sucedido, a sessão é iniciada automaticamente e o aplicativo é aberto.
- Visão geral com saldo, vendas recentes e gráfico dos últimos seis meses.
- Links demonstrativos para compartilhar o resumo de uma venda pendente. Eles não processam pagamentos e só podem ser abertos neste computador.

O cadastro continua criando contas com senhas armazenadas como hashes; após o cadastro, o usuário entra automaticamente nessa conta. A opção Entrar não verifica nem salva a senha digitada e usa uma área separada das contas cadastradas. O navegador mantém apenas a sessão local. Contas e histórico antigos ainda guardados no navegador podem ser importados para o banco local no próximo acesso. O valor da hora informado na calculadora é apenas informativo e não altera o preço. Para exportar o extrato ou um cálculo em PDF, escolha “Salvar como PDF” na janela de impressão. O servidor foi projetado para uso local; não o publique na internet sem implementar controles de autenticação e autorização apropriados.
