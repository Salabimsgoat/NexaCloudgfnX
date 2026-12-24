# NexaCloudgfnX

Cliente **GeForce NOW** para **Windows e Linux**, baseado na interface Qt/QML do OpenNOW, otimizado também para PCs antigos (Intel HD Graphics 3000, sem Vulkan). Login e assinatura oficiais da NVIDIA — o streaming acontece dentro do cliente.

![Windows](docs/preview-windows.png)
![Linux](docs/preview-linux.png)

## Download — v1.0.8

Na [Release v1.0.8](https://github.com/Salabimsgoat/NexaCloudgfnX/releases/tag/v1.0.8):

- **Windows x64 portátil** — `NexaCloudgfnX-1.0.8-windows-x64-portable.zip` (76 MB): extraia tudo numa pasta e abra `bin\OpenNOW.exe`. Sem instalar dependências. Por não ter assinatura digital, o SmartScreen pode avisar.
- **Linux x86_64 AppImage** — `NexaCloudgfnX-1.0.8-x86_64.AppImage` (91 MB):
  ```fish
  chmod +x NexaCloudgfnX-1.0.8-x86_64.AppImage
  ./NexaCloudgfnX-1.0.8-x86_64.AppImage
  ```
- **Fonte completa** — `NexaCloudgfnX-1.0.8-fonte.tar.gz`
- Hashes em `SHA256SUMS.txt`.

## Gravação: gravou, salvou

![Gravação](docs/preview-gravacao.png)

- **F12** inicia/para a gravação; **Ctrl+G** abre o menu em jogo (gravação, qualidade, salvar clipe); **Ctrl+F12** salva clipe do buffer de replay, se ativado.
- **Se o tempo da sessão GFN acabar no meio da gravação** (ou desconectar), tudo até ali é **salvo automaticamente na hora**, arquivo válido com a duração integral.
- **Sem ficar processando**: parou, o arquivo já está salvo e válido na pasta. Se o preset escolhido não acompanha o tempo real, a cópia completa na qualidade original é publicada instantaneamente e a conversão pro preset roda em segundo plano, substituindo ao terminar — sem bloquear outra gravação.
- Presets de qualidade: Original, 480p, 720p, 768p, 900p e 1080p a 30/60 FPS, em qualquer qualidade selecionada, sem precisar ativar nada antes.
- Gravações em `Pictures/NexaCloudgfnX/Recordings`, screenshots em `Pictures/NexaCloudgfnX/Screenshots`.

## Destaques

- Interface em português (parcial) e idioma do jogo selecionável, inclusive **pt-BR**.
- Resolução do stream respeitando o monitor (ex.: 1366×768), sem teto rígido no modo legado.
- HD 3000 abre direto em OpenGL com VA-API i965; PCs novos usam Vulkan.
- Instância única que nunca fecha em silêncio.

## Código-fonte

A fonte completa da 1.0.8 está no asset `NexaCloudgfnX-1.0.8-fonte.tar.gz` da release (interface Qt/QML, streamer nativo Rust, empacotamento). Créditos e licenças dos componentes upstream em `THIRD_PARTY_NOTICES` dentro do pacote de fonte.

Projeto pessoal, sem afiliação com a NVIDIA. GeForce NOW é marca da NVIDIA; é preciso conta/assinatura própria.
