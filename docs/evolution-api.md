# Evolution API (evolution.binaryten.com.br)

API nao oficial do WhatsApp (Baileys) para testar o que da para fazer com um numero proprio:
enviar e ler mensagens, midia, grupos, webhooks.

| Item | Onde |
|---|---|
| compose (API + Postgres + Redis) | `evolution-api/docker-compose.yml` (projeto compose proprio) |
| segredos | `/opt/vps-infra/evolution-api/.env` (fora do Git) |
| vhost 80/443 | `nginx/templates/evolution.conf.template` |
| variavel do dominio no Nginx | `EVOLUTION_DOMAIN` no `/opt/vps-infra/.env` (obrigatoria: sem ela o compose do vps-infra nao sobe) |
| rede | `vps-apps` (so a API entra; Postgres e Redis ficam na rede interna) |
| versao | `evoapicloud/evolution-api:v2.3.8` (fixa; a 2.4.0 exige ativacao de licenca) |

## Riscos

- **Banimento:** o WhatsApp pode banir o numero. Evite envio em massa e mensagens para quem nao tem
  o seu numero salvo.
- **Acesso total:** quem tem a `EVOLUTION_API_KEY` le e envia mensagens como voce. Nao cole a chave em
  chat, issue ou repositorio.
- **Dados guardados:** a imagem grava mensagens, contatos e chats (inclusive o historico sincronizado)
  no Postgres da VPS.

## 1. DNS

Zona servida pela Vercel (Domains -> binaryten.com.br -> DNS Records):

| Tipo | Nome | Valor | TTL |
|---|---|---|---|
| `A` | `evolution` | IP da VPS | `60` |

Confirme com `dig +short evolution.binaryten.com.br`.

## 2. Nginx (sem derrubar o MinIO)

O nginx nao sobe se um vhost 443 apontar para um certificado inexistente. Por isso o dummy vem antes.
A variavel entra no `.env` antes do `git pull`, porque o compose novo (e o cron do `renew.sh`) exige ela.

```bash
cd /opt/vps-infra
grep -q '^EVOLUTION_DOMAIN=' .env || echo 'EVOLUTION_DOMAIN=evolution.binaryten.com.br' >> .env
git pull --ff-only
docker network inspect vps-apps >/dev/null 2>&1 || docker network create vps-apps

bash certbot/scripts/create-dummy-certs.sh evolution.binaryten.com.br
docker compose up -d --build nginx
```

## 3. Subir a Evolution

```bash
cd /opt/vps-infra/evolution-api
cat > .env <<EOF
EVOLUTION_DOMAIN=evolution.binaryten.com.br
EVOLUTION_API_KEY=$(openssl rand -hex 32)
POSTGRES_PASSWORD=$(openssl rand -hex 24)
EOF
chmod 600 .env

docker compose up -d
docker compose logs -f evolution-api    # espera "HTTP - ON: 8080"; Ctrl+C para sair
```

A senha do Postgres e so hex porque entra na URI de conexao. Nao troque a senha depois do primeiro
`up`: o Postgres guarda a senha no volume e a API para de conectar.

## 4. Certificado real

So depois que o DNS apontar para a VPS. O dummy ocupa `live/<dominio>` sem arquivo de renovacao e o
Certbot recusa emitir ("live directory exists"). Por isso ele sai do caminho antes e volta se a emissao
falhar (sem certificado o Nginx nao sobe e derruba o MinIO junto).

```bash
cd /opt/vps-infra
D=evolution.binaryten.com.br
V="docker run --rm -v vps-infra-certbot-conf:/etc/letsencrypt alpine:3.20 sh -c"

$V "rm -f /etc/letsencrypt/renewal/$D.conf && mv /etc/letsencrypt/live/$D /etc/letsencrypt/dummy-$D"
if bash certbot/scripts/init-cert.sh $D; then
  $V "rm -rf /etc/letsencrypt/dummy-$D"
  docker compose exec nginx nginx -s reload
else
  $V "rm -rf /etc/letsencrypt/live/$D /etc/letsencrypt/renewal/$D.conf && mv /etc/letsencrypt/dummy-$D /etc/letsencrypt/live/$D"
fi

curl -s https://evolution.binaryten.com.br/    # JSON com "version": "2.3.8"
```

A renovacao segue automatica (cron do `renew.sh`).

## 5. Parear o numero

Pelo manager: abra `https://evolution.binaryten.com.br/manager`, informe a URL
`https://evolution.binaryten.com.br` e a chave (`grep ^EVOLUTION_API_KEY= /opt/vps-infra/evolution-api/.env`),
crie uma instancia `WHATSAPP-BAILEYS` e leia o QR code no celular em
WhatsApp -> Dispositivos conectados -> Conectar dispositivo.

Pela API (na VPS, sem colar a chave no terminal):

```bash
KEY=$(grep ^EVOLUTION_API_KEY= /opt/vps-infra/evolution-api/.env | cut -d= -f2)
URL=https://evolution.binaryten.com.br

# Cria a instancia; a resposta traz o QR em base64 (o manager mostra o mesmo QR)
curl -s -X POST "$URL/instance/create" -H "apikey: $KEY" -H "Content-Type: application/json" \
  -d '{"instanceName":"pessoal","integration":"WHATSAPP-BAILEYS","qrcode":true}'

# Estado da conexao ("open" depois de ler o QR)
curl -s "$URL/instance/connectionState/pessoal" -H "apikey: $KEY"

# Mensagem de teste (numero com DDI e DDD, so digitos)
curl -s -X POST "$URL/message/sendText/pessoal" -H "apikey: $KEY" -H "Content-Type: application/json" \
  -d '{"number":"5511999999999","text":"teste da Evolution"}'
```

Referencia dos endpoints: https://doc.evolution-api.com/v2/api-reference

## Parar e remover

```bash
KEY=$(grep ^EVOLUTION_API_KEY= /opt/vps-infra/evolution-api/.env | cut -d= -f2)

# Desconecta o numero (o mesmo que remover o aparelho em Dispositivos conectados)
curl -s -X DELETE https://evolution.binaryten.com.br/instance/logout/pessoal -H "apikey: $KEY"

cd /opt/vps-infra/evolution-api
docker compose down       # para os containers e mantem sessao e banco
docker compose down -v    # IRREVERSIVEL: apaga sessao, mensagens e banco
```

Com a Evolution parada, o vhost continua no Nginx e responde 502. Para tirar o dominio de vez, remova
`nginx/templates/evolution.conf.template` e a variavel `EVOLUTION_DOMAIN` do compose e rode
`docker compose up -d --build nginx`.
