O projeto SecureFlow visa proteger uma API de gerenciamento de pedidos construída em Node.js com Express. O objetivo principal é blindar os dados e garantir que apenas o front-end oficial da organização tenha acesso.

Para isso, foram implementadas diversas medidas de segurança:

CORS Restrito: A API foi configurada para aceitar solicitações apenas do domínio http://frontend.secureflow.com. Isso impede que outros sites utilizem a API, garantindo que apenas o front-end autorizado possa interagir com ela.
Autenticação por Token: Para acessar informações confidenciais, como os pedidos, é necessário apresentar um token válido no cabeçalho Authorization. Isso garante que apenas usuários autenticados e autorizados possam consultar os dados. A autenticação verifica a identidade do usuário, enquanto a autorização define o que ele pode acessar.
Monitoramento de Acesso: Um sistema de monitoramento registra todas as solicitações recebidas, incluindo tentativas de acesso não autorizado. Esse registro permite identificar atividades suspeitas e potenciais ameaças. Durante os testes, acessos sem token ou com token inválido resultaram em erro 401, enquanto acessos com token válido foram permitidos sem problemas.
