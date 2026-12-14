# RogueQuak em três cores

Um roguelite de sobrevivência em pixel art para Windows e Android. A versão 1.3.0 traz a Sálvia de lenço vermelho, dois cenários, sete heróis, seis chefes e novas animações para armas e habilidades.

## Baixar a versão 1.3.0

[**Windows x64 · ZIP portátil**](https://github.com/willians4078-maker/roguequak-tres-cores/releases/download/v1.3.0/RogueQuak-1.3.0-Windows-x64.zip) · [**Android · APK**](https://github.com/willians4078-maker/roguequak-tres-cores/releases/download/v1.3.0/RogueQuak-1.3.0.apk) · [Notas da versão](https://github.com/willians4078-maker/roguequak-tres-cores/releases/tag/v1.3.0)

Entre no GitHub com uma conta que tenha acesso a este repositório privado.

### Windows

Extraia todo o conteúdo do ZIP em uma pasta e abra `RogueQuak.exe`. Mantenha `data.win` e `options.ini` na mesma pasta. O executável portátil dispensa instalação e não tem assinatura digital do Windows.

| Ação | Controle |
| --- | --- |
| Mover | W, A, S, D |
| Escolher uma carta | Clique ou use as setas laterais e confirme com Enter ou Espaço |
| Pausar | Esc |
| Alternar tela cheia | F11 |

O progresso desta edição fica em `%LOCALAPPDATA%\RogueQuakTresCores`.

### Android

Abra o APK no dispositivo e instale o jogo. Em modo retrato, arraste para mover o personagem. Ao subir de nível, segure uma carta para ler o efeito e toque duas vezes para escolher. O APK inclui ARM64 e x86-64 e usa o identificador `com.willians4078.roguequak3`.

## Como jogar

Escolha **Modo História** ou **Modo Infinito**, selecione o personagem e a arma e comece a partida. Os ataques são automáticos. Cada edição mantém o próprio progresso.

## Verificação

Para verificar o download, compare a soma SHA-256 do ZIP com o arquivo `.zip.sha256` e a do APK com `SHA256SUMS.txt` na [release](https://github.com/willians4078-maker/roguequak-tres-cores/releases/tag/v1.3.0).

No Windows, o executável abriu após a extração do ZIP. Os 241 testes automatizados passaram, incluindo combate e progressão. Uma partida automatizada também confirmou o salvamento e a retomada. O APK passou na verificação de assinatura e alinhamento. A execução em um aparelho Android ainda precisa ser confirmada.
