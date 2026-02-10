# Painel de Gestão - Guarulhos

Este projeto tem como objetivo fornecer um painel de gestão para a **Gestão de Resíduos **, com funcionalidades de conferência e acompanhamento dos contratos e pagamentos.

## Funcionalidades

- Tela de login com autenticação de usuário e senha.
- Exibição de dados de contratos e pagamentos de empresas.
- Geração de gráficos para visualização de gastos e saldo.
- Filtro de empresas por nome.
- Módulo de conferência onde um usuário administrador pode marcar o status de lançamento das empresas.

## Arquivos principais

- `Index.html`: Página principal com o painel de gestão.
- `Outro.html`: Outra página relacionada ao projeto.
- `dados.js`: Arquivo contendo os dados das empresas e os contratos.
- `senha.txt`: Arquivo com informações de credenciais de acesso.

## Demostração

![Painel de Gestão - Google Chrome 2026-02-10 09-44-52](https://github.com/user-attachments/assets/698d7ccc-8c72-4b65-b476-48c6f1f53ecc)


## Como rodar

1. Clone o repositório ou baixe os arquivos.
2. Abra o arquivo `Index.html` em um navegador para acessar o painel.
3. Utilize as credenciais para fazer login:
    - **Administrador**: Usuário: `admin`, Senha: `2025`
    - **Visitante**: Usuário: `visitante`, Senha: `123`

## Estrutura dos Dados

Os dados das empresas são definidos no arquivo `dados.js` no formato JSON, com informações sobre nome da empresa, valor do contrato, valor pago, etc.

### Exemplo de entrada de dados:
```json
{
  "nome": " SISTEMA AMBIENTAL EIRELI.",
  "contrato": 50000,
  "pago": 8000
}
