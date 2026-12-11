# EF Soluções – Contador de Suínos | Android 0.1.0

Este pacote contém a base nativa Android em Kotlin + Jetpack Compose para iniciar a construção do APK.

## Estado real desta entrega
- Interface Android: implementada.
- Tela de total, seleção Entrada/Saída e modo de demonstração: implementados.
- Dependências CameraX declaradas: sim.
- Prévia real da câmera: ainda não integrada.
- Modelo YOLO/TFLite: não incluído; a base de imagens ainda está sem anotações aprovadas.
- Rastreamento de IDs, linha virtual, reversão de contagem e operação offline automática: ainda não implementados.

Os botões `Teste +1` e `Zerar` servem somente para testar a interface. Não são contagem automática.

## Como gerar o APK
Requer Android Studio recente, JDK 17 ou 21 e Android SDK Platform 35.
1. Abra a pasta `EF_Solucoes_Android_Etapa_119` no Android Studio.
2. Aguarde a sincronização do Gradle e a instalação das dependências.
3. Selecione Build > Build Bundle(s) / APK(s) > Build APK(s).
4. O APK de depuração será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

## Próximas etapas técnicas
1. Integrar prévia CameraX e seleção de vídeo para teste.
2. Concluir e revisar as caixas YOLO das imagens e adicionar vídeos independentes.
3. Treinar e validar o detector em condições semelhantes à instalação real.
4. Converter/exportar modelo para execução Android offline (TFLite ou runtime compatível).
5. Implementar tracking, linha virtual, estados de cruzamento e reversão sem duplicação.
6. Testar em vídeos completos com contagens de referência antes de liberar como versão operacional.

## Alternativa de compilação em nuvem
O arquivo `.github/workflows/android-apk.yml` permite compilar o APK no GitHub Actions após o projeto ser enviado a um repositório GitHub. Em seguida, execute a ação `Build EF Contador APK` na aba Actions e baixe o artefato `EF-Contador-Suinos-debug-apk`. Isso gera um APK de demonstração da interface, não a versão com detecção automática.
