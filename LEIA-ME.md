# Treino 2027: gerar o APK

## Caminho A: GitHub (sem instalar nada, só precisa de conta gratuita)
1. Crie uma conta em github.com e um repositório novo (pode ser privado), por exemplo "treino2027".
2. Extraia este zip no computador. Na página do repositório, clique em "uploading an existing file" e arraste TODO o conteúdo da pasta (inclusive a pasta oculta .github e a pasta www).
   Se a pasta .github não subir, clique em Add file > Create new file, digite o nome  .github/workflows/apk.yml  e cole o conteúdo do arquivo apk.yml.
3. Vá na aba Actions. Se pedir, habilite os workflows. Escolha "Gerar APK" > Run workflow.
4. Espere uns 5 a 8 minutos. Abra a execução concluída e baixe "treino2027-apk" em Artifacts (vem num zip com o app-debug.apk).
5. Envie o app-debug.apk para o celular (WhatsApp para você mesmo, Drive, cabo). No Android, abra o arquivo e permita "instalar apps desconhecidos" para o app usado.

## Caminho B: no computador (precisa de Node 18+, Java 17 e Android Studio)
npm install
npx cap add android
npx cap sync android
npx cap open android   (no Android Studio: Build > Build APK)

## Atualizar o app depois
Troque o arquivo www/index.html e gere o APK de novo. Antes de reinstalar, faça backup dentro do app (aba Mais), porque desinstalar apaga os dados.
