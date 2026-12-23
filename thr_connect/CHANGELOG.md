# Changelog

## 0.2.4
- O código também é apagado da aba **Configuração** quando o complemento já estava ativado antes (quem atualizou da 0.2.2).

## 0.2.3
- **Restauração pela THR:** num Home Assistant recém-instalado, um código de restauração da THR colado em **Código de ativação** traz de volta o último backup da casa. O complemento baixa o backup, confere se chegou inteiro e restaura com a sua chave. O Home Assistant reinicia como era antes, já com o acesso remoto.
- Depois de usado, o código é apagado sozinho da aba **Configuração**.

## 0.2.2
- Segurança: o add-on só aceita pedidos de atualização de add-on com um nome válido. Um pedido fora do formato é recusado e não chega ao Supervisor.

## 0.2.1
- A THR passa a ver também as atualizações do **Marketplace** (HACS), de integrações e de firmware, iguais às da tela Atualizações do Home Assistant, e pode instalá-las (com backup antes, quando o item permite).
- O Registro mostra cada item enquanto atualiza.

## 0.2.0
- Saúde do Home Assistant para a THR: versões, atualizações disponíveis, disco e backups (nada de dados pessoais).
- Opção **Permitir que a THR atualize o Home Assistant** (desligada por padrão): atualização com backup antes.
- Opção **Backup na THR** (desligada por padrão): backup diário completo, criptografado com a sua chave; a THR guarda os 3 últimos.
- A ativação pode ser repetida com segurança se a resposta do servidor se perder.

## 0.1.0
- Primeira versão de teste: ativação por código, túnel WireGuard até o servidor THR e acesso remoto ao Home Assistant.
