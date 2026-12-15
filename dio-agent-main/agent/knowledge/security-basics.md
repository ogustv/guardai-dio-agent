# Fundamentos de Cibersegurança

Base de conceitos de segurança da informação para orientar as análises do DIO Agent.

## Conceitos Essenciais
- **Vulnerabilidade:** falha ou fraqueza em um sistema, código ou configuração que pode ser explorada (ex.: consulta SQL montada com entrada direta do usuário).
- **Ameaça:** agente ou evento com potencial de explorar uma vulnerabilidade e causar dano (ex.: um atacante ou malware).
- **Risco:** probabilidade de uma ameaça explorar uma vulnerabilidade multiplicada pelo impacto que isso causaria no negócio ou nos dados.

## Tríade CID (Pilares da Segurança)
- **Confidencialidade:** garantir que a informação só seja acessada por quem tem permissão.
- **Integridade:** garantir que os dados não sejam alterados ou corrompidos sem autorização.
- **Disponibilidade:** garantir que sistemas e dados estejam acessíveis quando pessoas autorizadas precisarem.

## Boas Práticas Defensivas
- Sempre entender o ambiente (produção vs laboratório) antes de recomendar comandos.
- Aplicar o **princípio do menor privilégio** e **defesa em camadas**.
- Validar e sanitizar entradas de usuário (ex.: usar consultas parametrizadas em bancos de dados).
- Autenticação Multifator (MFA). Exigir um segundo fator de verificação (como aplicativos autenticadores ou chaves físicas) além da senha bloqueia acessos mesmo que a credencial vaze.
- Gestão de Senhas Fortes e Únicas. Utilizar senhas longas e exclusivas para cada serviço, gerenciadas por cofres de senhas confiáveis, e revogar imediatamente o acesso de colaboradores desligados.