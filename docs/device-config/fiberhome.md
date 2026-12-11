# FiberHome (OLTs série 5000/6000 — AN5116/AN5516 e AN6000/AN6001) — apontar para o H2NODE Auth (TACACS+)

Hoje o fabricante **FiberHome** no painel só está preparado para **TACACS+**: não
há VSA RADIUS mapeado.

No painel: grupo **FiberHome** → *Chave TACACS+* (o *Protocolo AAA* já vem como
`tacacs`). No cadastro da OLT, use o **IP de origem** com que ela sai para o
servidor (VLAN de gerência inband ou porta outband).
`10.0.0.254` = IP do host que roda o container `tacacs` (tac_plus-ng).

> Sintaxe tirada dos manuais FiberHome, ainda não validada em campo com o H2NODE
> Auth. Confirme com `?` na sua versão de firmware.

## Antes de ativar

Com o TACACS+ ativo e o servidor no ar, **o usuário local da OLT não loga**; o
login local só volta se o servidor ficar inacessível. Por isso:

1. Cadastre o usuário no painel e a OLT no grupo FiberHome.
2. Mantenha uma segunda sessão aberta na OLT.
3. Ative só a **autenticação**, teste login e `enable` em outra sessão, e só
   então ative a autorização e o `save`.

Para desfazer, na sessão aberta: `aaa authentication-mode local`.

## Série 6000 (AN6000-17/15/7, AN6001-G16)

```
Admin#config
Admin(config)#aaa
Admin(config-aaa)#tacacs-server host 10.0.0.254 port 49
Admin(config-aaa)#tacacs-server host 10.0.0.254 key <chave-cadastrada-no-painel>
Admin(config-aaa)#aaa authentication-mode tacacs
! depois de testar o login:
Admin(config-aaa)#aaa authorization-mode command tacacs
Admin(config-aaa)#aaa accounting-mode command tacacs
```

## Série 5000 (AN5116-06B, AN5516-04/06)

Firmware com a árvore de CLI nova (RP07 ou mais recente, diretório `aaa`):

```
Admin#cd aaa
Admin\aaa#tacacs-server host 10.0.0.254 port 49
Admin\aaa#tacacs-server host 10.0.0.254 key <chave-cadastrada-no-painel>
Admin\aaa#aaa authentication-mode tacacs
! depois de testar o login:
Admin\aaa#aaa authorization-mode command tacacs
Admin\aaa#aaa accounting-mode command tacacs
```

AN5516 com a CLI estilo `config` usa os comandos da série 6000. Firmware anterior
à RP07 não tem o diretório `aaa`: atualize antes.

Nas duas séries, grave com `save` no final.

## Nível de privilégio e comandos

O `priv-lvl` do perfil de privilégio (15 / 10 / 1) é entregue no login; não é
necessário nenhum VSA. Se a OLT mandar o `enable` para o TACACS+, vale a **senha do
login**, até o *Nível de enable* do perfil; senão, vale a senha de enable local.

`aaa authorization-mode command tacacs` faz cada comando ser consultado no H2NODE
Auth e é o que faz valer os *Comandos permitidos* do perfil. Com
`aaa accounting-mode command tacacs`, os comandos aparecem em **Authorization /
Accounting** do painel.
