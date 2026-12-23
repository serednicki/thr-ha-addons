# THR Connect

Dá acesso remoto ao seu Home Assistant pelo endereço `https://<seu-nome>.thrcontrol.com.br`, inclusive pelo app oficial do Home Assistant. Não precisa abrir portas no roteador nem mexer no `configuration.yaml`.

## Como ativar

1. A THR envia um **código de ativação** (vale uma vez só e tem validade).
2. Em **Configurações → Complementos → Loja de complementos → ⋮ → Repositórios**, adicione `https://github.com/serednicki/thr-ha-addons`.
3. Instale o **THR Connect**.
4. Na aba **Configuração**, cole o código em **Código de ativação** e salve.
5. Na aba **Informações**, clique em **Iniciar**. No **Registro** aparece o endereço quando a conexão estiver pronta.

## Cuidados da THR (opcionais)

Na aba **Configuração** há duas opções, **desligadas por padrão**:

- **Permitir que a THR atualize o Home Assistant**: a equipe THR pode atualizar o Home Assistant, o sistema e os complementos. O Home Assistant faz um backup antes de cada atualização. Desligada, a THR só vê as versões instaladas.
- **Backup na THR**: uma vez por dia, de madrugada, o complemento faz um backup completo **criptografado aqui, com a sua chave**, e guarda no servidor da THR (os 3 últimos). Se o seu aparelho estragar, a THR restaura a sua casa.

A chave dos backups aparece uma vez na aba **Registro** quando é criada: guarde em lugar seguro. A THR guarda uma cópia protegida para poder restaurar por você.

## Restaurar num aparelho novo

Se o aparelho estragar, a THR instala o Home Assistant num aparelho novo, instala este complemento e cola um **código de restauração** em **Código de ativação**. O complemento baixa o último backup da THR, confere e restaura. O Home Assistant volta como era, com os seus usuários e o acesso remoto. O código vale uma vez só e por poucas horas.

O complemento manda para a THR só versões, espaço em disco e a lista de backups, nunca os dados da sua casa.

## Segurança

- A chave do túnel é gerada no seu Home Assistant e nunca sai dele.
- O túnel só alcança o servidor da THR, e o servidor só alcança a porta do Home Assistant (8123).
- O login continua sendo o do seu Home Assistant. Recomendamos ativar a autenticação em dois fatores no seu perfil.

## Se a THR não estiver no ar

O Home Assistant continua funcionando normalmente em casa. Só o acesso de fora fica indisponível até o servidor voltar; o complemento reconecta sozinho.
