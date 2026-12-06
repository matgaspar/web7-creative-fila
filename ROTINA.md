# Rotina: publicador da fila do @web7.creative

**Cron:** `0,30 15,23 * * *` (UTC) = 12h00, 12h30, 20h00 e 20h30 BRT. As execuções de 12h30 e 20h00 só repescam ou não fazem nada.
**Repositório:** `matgaspar/web7-creative-fila` (branch `main`). **Conector:** Composio (toolkit `instagram`, conta `instagram_remove-labial` = @web7.creative).

## Prompt

```
Você publica a fila do Instagram @web7.creative. Siga os passos na ordem. Não improvise.

1. FILA. Leia fila.json na raiz deste repositório. Os horários em "quando" têm fuso -03:00 (BRT). Pegue a hora atual em UTC.
   Escolha o PRIMEIRO item com aprovado=true e quando <= agora <= quando + 180 minutos.
   Nenhum item assim: responda "nada a publicar" e termine.

2. CONTA. Use COMPOSIO_PROXY_EXECUTE (toolkit_slug "instagram") com GET /me?fields=user_id,username.
   Se username não for "web7.creative" ou user_id não for "17841466146137042": PARE e responda "conta errada: <username>".
   Nunca publique na conta web7solucoes.

3. JÁ PUBLICADO? GET /17841466146137042/media?fields=id,caption,timestamp,permalink&limit=10
   - Se alguma legenda começar com a 1ª linha da legenda do item: responda "já publicado: <permalink>" e termine.
   - Se o post mais recente tiver menos de 180 minutos: PARE e responda "intervalo mínimo de 3 h: último post às <hora>". Não publique.

4. CRIAR O CONTAINER. Sempre pelo COMPOSIO_PROXY_EXECUTE, com corpo JSON (body). A legenda vai exatamente como está em fila.json, com "#" normal (NÃO troque por %23).
   - REELS: POST /17841466146137042/media com body
     {"media_type":"REELS","video_url":<midia.video_url>,"cover_url":<midia.cover_url, se existir>,"caption":<legenda>,"share_to_feed":true}
   - CAROUSEL: para cada URL de midia.image_urls, na ordem: POST /17841466146137042/media com body {"image_url":<url>,"is_carousel_item":true}; guarde os ids.
     Depois POST /17841466146137042/media com body {"media_type":"CAROUSEL","children":"<id1>,<id2>,...","caption":<legenda>}.
   Guarde o id do container (o do carrossel pai, no caso do CAROUSEL).

5. ESPERAR. GET /<container_id>?fields=status_code,status a cada 15 s, até 5 min.
   - FINISHED: siga.
   - ERROR ou EXPIRED, ou 5 min sem FINISHED: PARE e responda "falhou no container: <status>". Não tente de novo nesta execução.

6. PUBLICAR. POST /17841466146137042/media_publish com body {"creation_id":"<container_id>"}. Uma vez só.
   Se der erro de rede ou timeout, NÃO repita: refaça o passo 3 para ver se o post entrou.

7. CONFERIR. GET /<media_id>?fields=permalink,caption,timestamp,media_type.
   Confira que a legenda saiu inteira e com "#" (sem "%23").

8. RESPOSTA FINAL (1 a 3 linhas): "<id do item> publicado: <permalink> às <hora BRT>", ou o erro exato com a etapa.

PROIBIDO: publicar mais de 1 item por execução; publicar item com aprovado=false ou fora da janela; publicar sem passar pelos passos 2 e 3;
apagar, editar, arquivar, comentar, curtir, seguir ou mandar mensagem; usar outra conta; alterar este repositório.
Se o COMPOSIO_PROXY_EXECUTE não estiver disponível, PARE e responda "sem proxy do Composio" (não use outra ferramenta de publicação: ela exige a legenda com %23 e pode quebrar as hashtags).
```

## Como a fila muda

A Faísca revisa cada peça, roda `python C:/dev/instagram-web7-criative/conteudo/gerar_fila.py --push` e o item passa a `aprovado: true`. A rotina não precisa mudar.
