# Changelog

## 1.0.1

### Corrigido

- **Delphi 13: a janela encaixada na lateral não aumentava** ([#3](https://github.com/AnaLauraCorrea/ShellDelphi/issues/3)).
  O Delphi 13 limita painéis laterais a cerca de 45% da largura da IDE, e a janela já abria acima disso, com 900 px. Agora abre com 560 px.
- **O terminal era redesenhado várias vezes ao redimensionar** ([#3](https://github.com/AnaLauraCorrea/ShellDelphi/issues/3)).
  Cada passo do arrasto fazia o ConPTY repintar a tela inteira. Agora o tamanho só é aplicado quando fica 120 ms parado. Num arrasto de teste, foram de 80 ajustes para 1.
- Menos linhas perdidas do histórico ao redimensionar.

### Documentação

- Limite de largura do Delphi 13 explicado no README.
- Requisito do Windows 10 1809 em destaque na instalação ([#2](https://github.com/AnaLauraCorrea/ShellDelphi/issues/2)).

### Problemas conhecidos

- Ao diminuir a altura com a tela cheia, algumas linhas do topo ainda podem se perder.
- Fechar uma aba com um programa escrevendo sem parar pode levar até 2 segundos.

## 1.0.0

Primeira versão pública.
