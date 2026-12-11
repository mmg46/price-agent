# price-agent: monitor pessoal de preços de hardware

Bot pessoal, hospedado no meu próprio servidor (self-hosted), que consulta anúncios de equipamentos de informática no Mercado Livre (SSDs, memórias RAM, teclados, consoles e similares) e me avisa pelo Telegram quando encontra bons preços.

> **Status:** em desenvolvimento. Este projeto é pessoal, sem fins comerciais, e não é afiliado ao Mercado Livre.

## Objetivo

Acompanhar o preço de itens que quero comprar, sem precisar abrir o site todos os dias. Eu peço pelo Telegram o que quero acompanhar e o bot consulta a API do Mercado Livre e me avisa quando o preço ficar abaixo do valor que defini.

## Uso da API do Mercado Livre

- **Tipo de uso:** pessoal, para uso exclusivo do próprio desenvolvedor. Não há outros usuários, não há revenda e não há redistribuição de dados.
- **Acesso:** somente leitura.
- **Site:** MLB (Brasil).
- **Recurso consultado:** busca pública de anúncios (`/sites/MLB/search`), usando o título, o preço, a condição e o link de cada anúncio.
- **Autenticação:** OAuth 2.0 (fluxo `authorization_code`), autorizado uma única vez pela minha própria conta. O token é renovado automaticamente com o `refresh_token` e fica guardado apenas no meu servidor.
- **Volume de consultas:** baixo, com intervalo configurável entre as verificações, respeitando os limites da API.
- **Dados armazenados:** apenas os termos que quero monitorar, o preço-alvo e o histórico de preços dos anúncios (título, preço e link). Nenhum dado pessoal de compradores ou vendedores é coletado.

## Como funciona

1. Eu envio um comando ao bot no Telegram (por exemplo, `/buscar ssd nvme 1tb`).
2. O bot consulta a API do Mercado Livre, filtra apenas itens novos e ordena pelo menor preço.
3. O resultado volta no Telegram, com o preço e o link do anúncio.
4. Nas próximas etapas, o bot passará a verificar os preços periodicamente e avisar sozinho quando cair abaixo do valor definido.

## Comandos do bot

| Comando | Função |
|---|---|
| `/start` | Mostra a ajuda |
| `/status` | Mostra se o agente está online e quantos itens monitora |
| `/ml_auth` | Autoriza o acesso à conta do Mercado Livre (feito uma vez) |
| `/buscar <produto>` | Mostra os anúncios novos mais baratos encontrados |

O bot responde somente ao meu usuário do Telegram. Mensagens de qualquer outra pessoa são ignoradas.

## Tecnologias

- Python 3.12
- [python-telegram-bot](https://python-telegram-bot.org/)
- httpx (requisições à API)
- SQLite (armazenamento local)
- Docker, gerenciado pelo Portainer, em uma máquina virtual no Proxmox

## Roadmap

- [x] Bot do Telegram com acesso restrito ao meu usuário
- [x] Autenticação OAuth e busca de anúncios no Mercado Livre
- [ ] Lista de itens monitorados com preço-alvo
- [ ] Verificação periódica e alertas automáticos
- [ ] Interpretação de pedidos em linguagem natural com um modelo de linguagem (LLM)



## Contato
Mauricio Machado Gomes

