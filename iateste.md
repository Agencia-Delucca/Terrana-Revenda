vamos lá, estou em um trabalho que diz o seguinte: "O que fazer:



Objetivo

Substituir o formulário do Kommo na página do Atacado Terrana pelo formulário do SuperBot. O lead passa a cair direto no atendimento da Terrana pelo WhatsApp, com a campanha de origem (gclid, gbraid, wbraid, fbclid e UTMs).



⚠️ Antes de trocar: conversão do Google Ads

Se a conversão do Google Ads conta hoje pelo envio do formulário do Kommo no GTM (GTM-P6W4334H), ela para de contar com o iframe novo. É preciso avisar o SuperBot antes da troca: eles mandam um evento para o dataLayer quando o envio der certo, e a conversão no GTM passa a usar esse evento.



O que fazer

Dentro de <div id="forms" class="right">, remover os dois scripts do Kommo (o loader amo_forms_ e o amoforms_script_1734324) e colar no lugar:<script src="https://links.superbot.digital/f.js"

        data-form="sbf_rDw0iLAI_kFyXK3Xgs5GfTycbEzE-820" async></script>

O resto da página não muda. O script monta um iframe com largura de 100% e altura automática.



Critérios de aceite

Conversão do Google Ads verificada no GTM e, se depender do Kommo, evento do dataLayer combinado com o SuperBot antes da publicação
Abrindo https://lojistas.atacadoterrana.com.br/?gclid=TESTE&utm_campaign=teste, o formulário novo aparece no lugar do Kommo, com a caixa «Quero receber a tabela e o atendimento da Terrana pelo WhatsApp»
Enviar sem marcar a caixa mostra «Marque o aceite para receber a tabela pelo WhatsApp.»
Com celular de teste e caixa marcada, o envio mostra «Pronto» e o botão «Chamar no WhatsApp agora» abre o WhatsApp da Terrana
Número de teste informado no grupo e o SuperBot confirmou que o lead chegou com gclid=TESTE
Conversão do Google Ads disparando com o formulário novo


Rollback

Recolocar os dois scripts do Kommo no lugar da linha nova. Nada mais na página é alterado, então a volta é completa. Guardar o trecho original antes de editar.



Alternativa (se preferirem manter um formulário próprio)

POST JSON para https://links.superbot.digital/api/formularios/sbf_rDw0iLAI_kFyXK3Xgs5GfTycbEzE-820, saindo da página lojistas.atacadoterrana.com.br. Campos: nome, whatsapp, email, empresa, segmento, cidade, estado, aceite_whatsapp, origem (gclid/UTMs) e pagina.

aceite_whatsapp: true é obrigatório (sem ele: 422 aceite_obrigatorio)

Sucesso devolve ok, whatsapp_url e conversation_id; mostrar um botão com o whatsapp_url

Limites: 30 envios/min no total, 5/hora por IP, 3/dia por telefone (acima disso, 429)"

o que foi feito com chatgpt até agora : "Continue o job da landing de lojistas Terrana a partir do trabalho existente.
Não refaça a implementação antes de ler os arquivos e conferir o git diff.

PROJETO E ESTADO ATUAL

Repositório correto:
C:\JOB\Terrana-Revenda

Branch: main.
Alterações ainda sem commit, push ou publicação:
 M index.html
?? superbot-form.css
?? superbot-form.js

Existe outro projeto em C:\JOB\Shopify\terranaShopify, mas este job pertence
ao Terrana-Revenda, uma landing HTML/CSS/JS estática.

Página pública:
https://lojistas.atacadoterrana.com.br/

Manual:
C:\Users\Delucca-0250\Desktop\Manual-formulario-Terrana.pdf

OBJETIVO E SOLUÇÃO ESCOLHIDA

Substituir o formulário Kommo pelo SuperBot, preservando campanhas e
rastreamento, sem alterar as demais seções da página.

O job oferece duas opções: embed do SuperBot ou formulário próprio via API.
Foi implementada a alternativa de FORMULÁRIO PRÓPRIO + API, expressamente
prevista no job, para resolver o rastreamento sem depender de alterações
no SuperBot ou de acesso administrativo ao GTM.

O usuário prefere resolver autonomamente o que for possível.

IMPLEMENTAÇÃO

index.html:
- Os dois scripts Kommo foram removidos de #forms.
- O bloco agora contém formulário nativo, aceite obrigatório e tela de sucesso.
- Carrega superbot-form.css e superbot-form.js.
- O container recebeu lang="pt-BR".
- O conteúdo fora de #forms foi preservado.

superbot-form.css:
- Estilos limitados a #forms.
- Campos em duas colunas no desktop e uma no celular.

superbot-form.js:
- Validação de campos e consentimento.
- POST JSON para:
  https://links.superbot.digital/api/formularios/sbf_rDw0iLAI_kFyXK3Xgs5GfTycbEzE-820
- Campos:
  nome, whatsapp, email, empresa, segmento, cidade, estado,
  aceite_whatsapp, origem e pagina.
- Obrigatórios: nome, whatsapp, segmento, cidade, estado e aceite.
- Email e empresa opcionais.
- Telefone enviado somente com dígitos.
- aceite_whatsapp enviado como booleano true.
- origem captura da URL:
  gclid, gbraid, wbraid, fbclid,
  utm_source, utm_medium, utm_campaign, utm_content, utm_term.
- pagina = location.origin + location.pathname, sem query.
- credentials: omit; sem cookies ou storage próprios.
- Sucesso somente após HTTP bem-sucedido E JSON ok === true.
- Mostra "Pronto!" e usa whatsapp_url devolvido pela API.
- URL permitida: HTTPS em wa.me, sem credenciais ou porta.
- Mantém os dados em falhas, trata 422/429/rede/timeout e evita duplicações.
- Trata especificamente erro origem_nao_permitida.

RASTREAMENTO EXISTENTE PRESERVADO

GTM: GTM-P6W4334H.

Analisamos o código PÚBLICO publicado do contêiner, sem acesso ao painel.
Encontramos:
- Um hook do Kommo envia kommo_form_submit após status === "success".
- Esse evento aciona Google Ads, Meta Lead e GA4 lead_form.

O formulário novo emite o MESMO evento legado, somente após sucesso real:

{
  event: "kommo_form_submit",
  form_provider: "superbot",
  form_id: "sbf_rDw0iLAI_kFyXK3Xgs5GfTycbEzE-820"
}

O nome antigo é intencional: preserva os acionadores atuais sem editar GTM.

Google Ads:
ID: 18179608661
Rótulo: 12wKCNrGzLIdENWg29xD

IMPORTANTE: a API devolveu conversation_id contendo o telefone.
Por isso, removemos conversation_id do evento de rastreamento.
Não reintroduzir telefone, nome, email ou esse identificador no dataLayer.

VALIDAÇÕES JÁ FEITAS

Testes simulados em navegador:
- Desktop 1440px e celular 390px/320px sem overflow.
- Aceite obrigatório, com mensagem exata do job.
- Payload e os nove parâmetros de origem.
- Sucesso, link WhatsApp e evento emitido uma vez.
- Erros 422/429/500, ok:false, JSON inválido e falha de rede.
- Valores preservados e ausência de conversão nos erros.
- Bloqueio de duplo envio e rejeição de URL insegura.
- Testes focados adicionais após os ajustes de origem e privacidade.
- node --check e git diff --check passaram.

RESTRIÇÃO DO TESTE LOCAL

A API recusa POST vindo de localhost/127.0.0.1.
Confirmamos, com requisição incompleta sem dados de contato:

HTTP 403
{
  "detail": {
    "code": "origem_nao_permitida",
    "message": "Este site não está autorizado a enviar este formulário."
  }
}

O OPTIONS permite CORS, mas isso NÃO significa que a aplicação aceita
o endereço local. Não falsificar pagina/Origin nem desabilitar segurança.

TESTE REAL CONCLUÍDO EM 01/12/2026

Para testar sem publicar:
- Abrimos Chrome separado com depuração na porta 9225.
- Um helper substituiu as respostas de index.html e dos dois arquivos novos
  somente naquele navegador, no domínio oficial.
- API e rastreamento foram reais; não usamos mocks nesse envio.
- O site público NÃO foi alterado.
- O próprio usuário preencheu e enviou; não houve envio automático.

URL usada:
https://lojistas.atacadoterrana.com.br/?gclid=TESTE&utm_campaign=teste

Resultados observados:
- Um POST manual, com consentimento e campos obrigatórios.
- pagina no domínio oficial.
- origem incluiu gclid=TESTE e utm_campaign=teste.
- API retornou HTTP 200 e ok:true.
- Tela "Pronto!" apareceu.
- Um único evento kommo_form_submit.
- Requisições Google Ads com ID/rótulo esperados retornaram HTTP 200.
- Usuário clicou no botão e confirmou abertura do atendimento
  "Agente IA Terrana".
- A mensagem do WhatsApp veio preenchida com o nome cadastrado.

Vários endpoints Google para o mesmo evento não significam várias conversões.
O disparo técnico foi confirmado. gclid=TESTE não comprova atribuição
a clique publicitário real nem contagem em relatórios do Google Ads.

O QUE FALTA

1. Confirmar no SuperBot/atendimento que o cadastro foi registrado com
   gclid=TESTE. O navegador comprovou o envio e a aceitação pela API,
   mas não a persistência interna da origem ou a entrega downstream.
   O usuário fez o teste com seu próprio celular, final 5915.
   Evitar novos cadastros desnecessários por causa dos limites da API.

2. Revisar o diff final e combinar a publicação.
   Ainda NÃO houve commit, push ou deploy.

3. Publicar index.html + superbot-form.css + superbot-form.js.
   Verificar como a hospedagem é atualizada antes de executar o deploy.

4. Após publicar, testar os arquivos realmente servidos em navegador normal,
   sem overrides, confirmando formulário novo, aceite, WhatsApp e rastreamento.

ARQUIVOS AUXILIARES E ROLLBACK

Diretório temporário:
%TEMP%\terrana-superbot-native

Resumo sem telefone completo:
validation-summary.json

Helpers:
- browser-check.cjs: testes com API simulada.
- manual-validation.cjs: versão local no domínio oficial apenas no navegador;
  observa envios manuais, sem preencher ou enviar automaticamente.
- manual-validation-report.json: relatório completo do teste; contém
  identificador sensível retornado pela API. Preferir o resumo sanitizado.
- preview-1440.png e preview-390.png.

Se repetir os testes, confira primeiro o Chrome de depuração e os servidores
ativos. Esses processos podem ter encerrado; não presuma que ainda funcionam.

Backup original:
%TEMP%\terrana-superbot-native\rollback-1796067058825\index.kommo-original.html

Bloco original isolado:
%TEMP%\terrana-superbot-native\rollback-1796067058825\kommo-block.html

Rollback funcional:
Restaurar o bloco Kommo original em #forms, retirando as referências aos
dois assets novos. Preservar quaisquer outras alterações posteriores.
Os scripts originais também estavam no HEAD antes deste trabalho,
pois ainda não fizemos commit.

Não marcar recebimento/persistência da campanha como comprovados apenas
porque a API respondeu ok:true. Não afirmar que houve publicação."