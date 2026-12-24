# NexaCloudgfnX 1.0.8 — Windows + Linux

Cliente GeForce NOW (interface Qt/QML do OpenNOW) agora nos dois sistemas, otimizado também para PCs antigos como a Intel HD Graphics 3000.

## Downloads

- **Windows x64 portátil** (76 MB): extraia tudo e abra `bin\OpenNOW.exe`, logue na NVIDIA. Sem dependência manual; SmartScreen pode avisar por falta de assinatura.
- **Linux x86_64 AppImage** (91 MB): `chmod +x` e rode.
- **Fonte completa** e `SHA256SUMS.txt`.

## Gravação — gravou, salvou

- Se o tempo da sessão GFN acabar no meio da gravação (ou desconectar), tudo até ali salva automaticamente na hora, duração integral.
- Parou de gravar, o arquivo já está salvo e válido — nada de esperar processar. Conversão pro preset roda em segundo plano sem bloquear.
- Presets Original/480p/720p/768p/900p/1080p × 30/60 em qualquer qualidade, F12 grava, Ctrl+G menu em jogo, Ctrl+F12 salva clipe do replay.
- Teste sintético de 12 min (768p→720p): finalize ~0,5 s, 719,9 s preservados.

## Provado / reteste

Provado na VM: Windows abrindo com UI/login (Wine), Linux AppImage abrindo, testes de gravação (sessão cortada no meio salva tudo instantaneamente). Login/stream no Windows real e gravação longa no hardware real: reteste do Yuri é o juiz final.

Sem afiliação com a NVIDIA; conta/assinatura própria necessárias.
