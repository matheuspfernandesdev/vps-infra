# Painel Binary Ten (painel.binaryten.com.br)

O nginx deste repositório publica o painel (`marketing-panel`) e roteia o webhook do Instagram para o
worker de marketing posts. Os containers do painel e dos workers vivem em repositórios próprios e entram
na rede Docker externa `vps-apps`.

## O que existe aqui

| Item | Onde |
|---|---|
| vhost 80/443 do painel | `nginx/templates/panel.conf.template` |
| variável do domínio | `PANEL_DOMAIN` no `.env` da VPS (obrigatória: sem ela o compose não sobe) |
| rede dos apps | `vps-apps` (externa; o nginx entra nela) |
| buckets e políticas | `minio/init-buckets.sh`, `minio/policies/` (`captacao-prod`, `marketing-posts-prod`, `backups`) |

`PANEL_DOMAIN` precisa estar no `/opt/vps-infra/.env`. Esse arquivo não é versionado e o `.env.example`
deve ganhar a linha:

```env
PANEL_DOMAIN=painel.binaryten.com.br
```

## Ordem de aplicação (evita derrubar o MinIO)

O nginx não sobe se um vhost 443 apontar para um certificado inexistente, e o mesmo nginx serve o MinIO.
Por isso o certificado (nem que seja o dummy) vem antes de recriar o nginx.

```bash
cd /opt/vps-infra
docker network inspect vps-apps >/dev/null 2>&1 || docker network create vps-apps
grep -q '^PANEL_DOMAIN=' .env || echo 'PANEL_DOMAIN=painel.binaryten.com.br' >> .env
git pull --ff-only

bash certbot/scripts/create-dummy-certs.sh painel.binaryten.com.br   # certificado autoassinado provisório
docker compose up -d --build nginx                                    # recria o nginx (poucos segundos)
```

## DNS

A zona `binaryten.com.br` é servida pela Vercel (`ns1/ns2.vercel-dns.com`). Crie na Vercel
(Domains → binaryten.com.br → DNS Records):

| Tipo | Nome | Valor | TTL |
|---|---|---|---|
| `A` | `painel` | IP da VPS | `60` |

Confirme com `dig +short painel.binaryten.com.br`.

## Certificado real

Só depois que o DNS apontar para a VPS (o desafio HTTP-01 precisa chegar ao nginx):

```bash
cd /opt/vps-infra
bash certbot/scripts/init-cert.sh painel.binaryten.com.br
docker compose exec nginx nginx -s reload
```

A renovação segue automática (cron do `renew.sh`).

## Testar antes do DNS

Com o certificado provisório, aponte o nome para a VPS só na sua máquina e aceite o aviso do navegador:

```bash
curl -k --resolve painel.binaryten.com.br:443:IP_DA_VPS -I https://painel.binaryten.com.br
```

(no Windows, uma linha em `C:\Windows\System32\drivers\etc\hosts`: `IP_DA_VPS painel.binaryten.com.br`).

## Buckets dos apps

```bash
cd /opt/vps-infra && bash minio/init-buckets.sh
```

Depois crie um usuário por app limitado à política do bucket (`mc admin user add` e
`mc admin policy attach`) e guarde as chaves no `.env` do app. Não use o usuário root nos apps.
