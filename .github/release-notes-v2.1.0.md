# NexaCloudgfnX 2.1.0 — Advanced Performance Engine (Linux + Windows + Android)

Cliente GeForce NOW não oficial (desktop: interface Qt/QML do OpenNOW, tema preto/roxo), otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60. Login e assinatura oficiais da NVIDIA, sem afiliação com a NVIDIA e sem trava artificial nossa — limites são os da sua conta/plano/região.

> **Release conjunta:** **Linux 2.1.0** e **Windows 2.1.0** (desktop completo) + **Android 0.1.0** (primeira versão, ver limitação abaixo). SmartRouter e Discord Rich Presence estão nas três plataformas. **Prova até aqui é na VM** — reteste no hardware real (HD 3000/CachyOS, Windows 11 e celular) ainda pendente; nenhuma melhoria de latência real é declarada sem essa medição. Os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.

## Downloads

- **Linux x86_64 AppImage** — `NexaCloudgfnX-2.1.0-x86_64.AppImage` (99 MB):
  ```fish
  chmod +x NexaCloudgfnX-2.1.0-x86_64.AppImage
  ./NexaCloudgfnX-2.1.0-x86_64.AppImage
  ```
- **Windows x64 portátil** — `NexaCloudgfnX-2.1.0-windows-x64-portable.zip` (75 MB): extrair e abrir `bin\NexaCloudgfnX.exe`. Sem assinatura digital (o SmartScreen pode avisar). Feche OpenNOW/NexaCloudgfnX antigo antes (instância única).
- **Android 0.1.0** — `NexaCloud-Android-0.1.0.apk` (18 MB, Android 8+/minSdk 26, arm64-v8a + x86_64): instalar por sideload; assinatura local/debug, não é release da Play Store.
- **Fonte desktop 2.1.0** — `NexaCloudgfnX-2.1.0-fonte.tar.gz` (39 MB, fonte mais recente, já com a paridade Windows; créditos/licenças upstream em `THIRD_PARTY_NOTICES`).
- **Fonte Android 0.1.0** — `NexaCloud-Android-0.1.0-fonte.tar.gz` (72 KB).
- **Hashes** — `SHA256SUMS.txt` conjunto (confira com `sha256sum -c SHA256SUMS.txt`).

## Desktop (Linux + Windows) — Advanced Performance Engine

Automático, em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. NVST nativo preservado; sessão ativa nunca é tocada; GPU antiga não precisa de Vulkan (Linux: OpenGL/EGL; Windows: presenter D3D11 FL10.1).

- **Painel Performance Engine** em Configurações → Rede (preto/roxo): hardware real medido, rota de decoder e zero-copy honesto, SmartBitrate com botão Apply e Latency Analyzer. Linha leve `PERF` no overlay de estatísticas (Ctrl+N), desligável.
- **SmartHardware / SmartDecoder**: detecta o hardware real (inclusive HD 3000); no legado, H.264 SDR sem fingir zero-copy (upload NV12 é 1 cópia; DMA-BUF zero-copy só em GPU moderna no Linux).
- **SmartFrame**: política latest-ready com late-drop (1,5× vsync) e filas rasas — frame velho não segura os novos.
- **SmartInput**: coalescência de mouse relativo **só sob backlog** (>4 ms, deltas somados); botões e teclas nunca são mesclados nem reordenados.
- **SmartBitrate**: recomendação pré-sessão a partir de jitter/perda medidos pelo SmartRouter, limitada ao teto negociado; aplicar escreve o teto só fora de sessão e é reversível. Sem medição, nenhuma recomendação.
- **Latency Analyzer**: orçamento por parcela (rede, jitter buffer, fila, decode, apresentação, upload, vsync, input), cada uma rotulada **medido / estimado / indisponível**; total só aparece quando tudo é medido.
- **SmartRouter** (da 2.0.2, preservado): RTT/jitter/perda até endpoints oficiais, diagnóstico, histórico, failover pré-sessão e buffer de jitter. Sem VPN/proxy, sem mudar rota nem sessão ativa.
- **Gravação instantânea** (Ctrl+G/F12) em qualquer preset, finalize em qualquer fim — inclusive a sessão acabando no meio — "gravou, salvou", sem pós-transcode.
- **Parar sessão não trava mais**: workers de vídeo/áudio encerrados com teto de 3 s.
- **Windows/HD 3000**: abertura pelo caminho rápido (sem o crash de abertura da 1.0.9), stream H.264 por software (OpenH264 → NV12) no presenter nativo D3D11 FL10.1 com vsync e filas rasas, sem raster WARP do vídeo.

## Android 0.1.0 — o que é e o que não é

- Login NVIDIA oficial por device-code (a senha nunca passa pelo app; tokens no cofre AndroidKeyStore AES-GCM), catálogo oficial ao vivo com busca, SmartRouter (RTT/jitter reais até endpoints oficiais, automático e desligável) e tela de Performance com codecs de hardware reais do aparelho (H.264/HEVC/AV1 via MediaCodec), Hz, ABIs e preset de stream salvo.
- **Limitação honesta: é uma sessão web oficial — a sessão de jogo roda no cliente web oficial do GFN (`play.geforcenow.com`) dentro do app, não é streaming nativo NVST/WebRTC nesta 0.1.0**, e não há touch gamepad próprio nem fila nativa. Nada disso é simulado. O fork nativo (OpenNOW Android) é o passo seguinte planejado.

## Discord Rich Presence (todas as plataformas)

Social SDK oficial autenticado embutido (app NEXACLOUD, OAuth2 PKCE Public Client), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local quando o Discord está aberto. Tokens só no cofre do sistema (keyring/cofre do Windows/AndroidKeyStore).
⚠️ **Android: redirect pendente** — falta registrar `nexacloud://discord-callback` no Developer Portal do app; sem isso o Discord recusa o retorno do login no Android e a presence não conecta por lá ainda. Desktop não depende disso.

## Benchmark (condições equivalentes, medido na VM)

Mesmo trace sintético semeado (3600 frames, 60 fps, jitter ±2 ms) nas duas políticas:

| Política | Idade média | p95 | Apresentados | Drops |
|---|---|---|---|---|
| FIFO baseline | 60,83 ms | 68,43 ms | 3600 | 0 |
| SmartFrame late-drop | 16,64 ms | 18,48 ms | 3570 | 30 |

Input: 10.010 eventos → 20 após coalescing, 10/10 botões preservados. Windows: modelo sintético do presenter 1366×768 a 60 fps sem drops (caminho WARP antigo: ~30 fps) — **modelo, não medição na HD 3000**. Isto compara políticas num trace sintético; **não prova ganho em sessão GFN/HD 3000 real**.

## Provado / o que falta provar

Provado na VM: testes do engine 9/9 e input 2/2 (Linux), AppImage abrindo (janela, instância única, plugins xcb/wayland, versão 2.1.0), pacote Windows validado estruturalmente (PE x86-64, fechamento de DLLs, strings/exports do SDK, testes Rust do core 67/67), APK assinado/verificado (`apksigner` v2/v3, `zipalign`, badging) e hashes do conjunto conferidos.
**Ainda depende de reteste real:** sessão GFN de verdade, VAAPI i965/Niri no CachyOS, abertura/stream 768p/gravação no Windows 11/HD 3000, login/sessão/SmartRouter no celular, e a presence do Discord com o Discord fechado nas três plataformas. Se algo falhar no seu hardware, manda o log que a correção sai a partir dele.

Limitações conhecidas: A/B do caminho VAAPI (FFmpeg atual vs decoder nativo em GPU moderna) pendente — o padrão não muda sem medir; algumas parcelas do Latency Analyzer aparecem como indisponíveis até o streamer medi-las; o buffer do SmartRouter só atua no caminho legado do desktop.
