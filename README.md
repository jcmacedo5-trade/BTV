# Bloqueio TV

Aplicativo para **Google TV / Android TV** que **bloqueia a TV em um horário** e só **libera em outro horário** combinado. Dentro do horário de bloqueio, **só a senha libera**.

## Como funciona

- Você escolhe **Bloquear às** (ex.: 22:00) e **Liberar às** (ex.: 06:00). O período pode atravessar a meia-noite.
- No horário, uma tela escura com relógio cobre **toda a TV**, inclusive a tela inicial e qualquer app. As teclas do controle não chegam aos apps por baixo (só volume e liga/desliga continuam funcionando).
- Para liberar durante o bloqueio, digite a **senha** no teclado da tela, usando as setas e o botão OK do controle.
- Depois da senha, a TV fica liberada por **15 min, 30 min, 1 h, 2 h** ou **até o fim do horário de bloqueio** (você escolhe; o padrão é 30 min). Passado esse tempo, bloqueia de novo.
- Um aviso aparece **1 minuto antes** de a TV bloquear.
- **5 senhas erradas seguidas** travam a digitação por 30 s; novos erros aumentam a espera (1 min, 2 min... até 15 min).
- A senha (4 a 8 números) é guardada só como hash, nunca em texto.
- As configurações do app também pedem a senha.
- O botão **Bloquear agora** bloqueia na hora, até alguém digitar a senha. Serve para testar.

## 1. Gerar o APK

Este projeto é o código-fonte; o APK (o instalador) precisa ser gerado uma vez. Escolha um caminho:

**A) Pelo GitHub, sem instalar nada no computador**

1. Crie uma conta gratuita em github.com e um repositório novo (pode ser privado).
2. Envie todo o conteúdo desta pasta para o repositório, **incluindo** a pasta oculta `.github`, a pasta `gradle` e o arquivo `gradlew`. Pelo site: *Add file → Upload files*. Se a pasta `.github` não subir, use *Add file → Create new file*, digite `.github/workflows/build-apk.yml` como nome e cole o conteúdo do arquivo de mesmo nome deste projeto.
3. Abra a aba **Actions**, escolha **Build APK** e clique em **Run workflow**. Leva uns 5 minutos.
4. Entre na execução concluída e baixe o arquivo **BloqueioTV-apk** (em *Artifacts*). Dentro dele está o `app-debug.apk`.

**B) Pelo Android Studio:** abra esta pasta, espere a sincronização terminar e use *Build → Build APK(s)*. O arquivo fica em `app/build/outputs/apk/debug/app-debug.apk`.

**C) Pela linha de comando:** com JDK 17 e o Android SDK instalados (`ANDROID_HOME` definido), rode `./gradlew assembleDebug`.

## 2. Instalar na Google TV

Primeiro ative o modo desenvolvedor: *Configurações → Sistema → Sobre*, e clique 7 vezes em **Compilação do Android TV OS** (o nome pode variar). Depois, em *Sistema → Opções do desenvolvedor*, ligue **Depuração USB** (ou **Depuração sem fio**). O endereço IP da TV aparece em *Configurações → Rede*.

**Com ADB (recomendado)**, a partir de um computador na mesma rede:

```
adb connect IP_DA_TV:5555
adb install -r app-debug.apk
adb shell pm grant br.com.bloqueiotv android.permission.WRITE_SECURE_SETTINGS
```

Na depuração sem fio, o endereço e a porta aparecem na tela da TV; use `adb pair IP:PORTA` antes do `connect`.

O último comando é opcional, mas recomendado: ele deixa o botão **Ativar o serviço de bloqueio** do app ligar o serviço sozinho. Em algumas TVs o menu de Acessibilidade é difícil de achar, e no Android 13 ou mais novo a TV pode bloquear a Acessibilidade de apps instalados fora da loja ("configuração restrita"). Esse comando evita os dois problemas.

**Sem computador:** instale o app **Downloader** pela loja da TV, permita a instalação de apps desconhecidos e baixe o APK por um link (por exemplo, um arquivo no Google Drive ou no GitHub). Também dá para copiar por pendrive e abrir com um gerenciador de arquivos. Nesse caso o serviço precisa ser ligado pelo menu de Acessibilidade.

Se o `adb install -r` reclamar de assinatura diferente (APK gerado em outro computador), rode `adb uninstall br.com.bloqueiotv` e instale de novo. Isso apaga a senha e as configurações.

## 3. Primeiro uso

1. Abra **Bloqueio TV** na lista de apps da TV.
2. **Crie a senha** (4 a 8 números). Setas e OK escolhem os números, **←** apaga e **OK** na tela confirma. O botão Voltar do controle também apaga o último número.
3. Escolha **Ativar o serviço de bloqueio**. Se você deu a permissão por ADB, liga na hora. Senão, abre a Acessibilidade: ligue **Bloqueio TV** e confirme.
4. Ajuste **Bloquear às** e **Liberar às** (horas de 1 em 1, minutos de 5 em 5) e deixe **Bloqueio programado** em LIGADO.
5. **Teste:** escolha **Bloquear agora**. A TV deve ser coberta; digite a senha para liberar.

Sem o serviço ligado o bloqueio não funciona. A tela de configurações mostra o estado em verde ou vermelho.

Sem ADB, o serviço também pode ser ligado por comando (se a TV já usa outros serviços de acessibilidade, acrescente o nome com `:` no fim do valor atual, que você vê com `adb shell settings get secure enabled_accessibility_services`):

```
adb shell settings put secure enabled_accessibility_services br.com.bloqueiotv/br.com.bloqueiotv.LockService
adb shell settings put secure accessibility_enabled 1
```

## Esqueci a senha

- No bloqueio por horário, a TV libera sozinha quando chega a hora de **Liberar às**.
- No **Bloquear agora** não há fim automático. Para zerar a senha e as configurações: `adb shell pm clear br.com.bloqueiotv`. O serviço de acessibilidade continua ligado; se não, ligue de novo.

## Limitações (leia antes de confiar)

- **Não foi testado em uma TV de verdade.** Não havia o Android SDK no ambiente em que o projeto foi escrito, então o código não foi compilado nem instalado em aparelho. Os testes automáticos cobrem os horários (inclusive a virada da meia-noite), a senha, a liberação e as tentativas erradas; o visual e o comportamento na TV precisam do seu teste. Se aparecer erro no build ou algo não funcionar, envie a mensagem de erro ou descreva o que viu.
- O bloqueio cobre a tela do Google TV. Em TVs com entradas HDMI ou antena próprias, o resultado depende do modelo: teste com uma entrada HDMI aberta.
- Som de apps que continuam tocando em segundo plano (por exemplo, uma transmissão do celular) pode não parar. O app volta para o início e pede o foco de áudio, mas isso não é garantido.
- Fora do horário de bloqueio, quem usa a TV ainda consegue abrir as Configurações e desligar o serviço ou desinstalar o app. O app não impede isso.
- Deixe **Data e hora automáticas** ligadas na TV. Com o relógio manual, dá para mudar a hora e escapar do horário. A tela de configurações avisa quando isso estiver desligado.
- Vem como APK de teste (*debug*), suficiente para uso pessoal.

## Estrutura do projeto

```
app/src/main/java/br/com/bloqueiotv/
  LockService.java     serviço de acessibilidade: confere o relógio e liga/desliga o bloqueio
  LockOverlay.java     tela de bloqueio sobre a TV e tratamento das teclas do controle
  PinPadView.java      teclado numérico para o controle remoto
  MainActivity.java    telas de senha do app
  SettingsScreen.java  tela de configurações
  TimeRow.java         escolha de horário com o controle
  Config.java          configurações e estado (SharedPreferences)
  Schedule.java        contas de horário (Java puro)
  PinHash.java         hash da senha (Java puro)
  AccessUtil.java      ligar/conferir o serviço de acessibilidade
app/src/main/res/      layouts, textos (pt-BR), cores e ícones
.github/workflows/     gera o APK no GitHub (build-apk.yml)
```

O projeto não usa bibliotecas externas: só o próprio Android. Android 8.0 (API 26) ou mais novo.
