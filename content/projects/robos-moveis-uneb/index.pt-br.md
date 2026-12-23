---
title: "Robôs móveis para a UNEB"
translationKey: "robos-moveis-uneb"
date: 2023-03-06
apenasAno: true
description: "Robôs autônomos de futebol e um curso técnico para a equipe BahiaRT, da Universidade do Estado da Bahia."
portfolio:
  ordem: 1
  periodo: "2023"
  destaque: true
  serve: "equipes que precisam receber a tecnologia funcionando e aprender a mantê-la."
  capa_alt: "Três robôs montados sem a tampa, com a placa eletrônica à mostra, e atrás deles os uniformes pretos."
  stack: ["ESP32", "ESP-NOW", "Python", "OpenCV", "Fusion 360", "Impressão 3D"]
---

A BahiaRT, equipe de robótica da UNEB, queria uma plataforma nova para o IEEE Very Small Size Soccer: três robôs pequenos por time, jogando sozinhos. Em 2023, a Project Neon (UFABC) foi contratada para construir os robôs e transferir a tecnologia, para a BahiaRT conseguir manter e evoluir o projeto sem ajuda.

**Entregue:** robôs montados, baseados no BERG (LARC 2022) com placa nova; um curso técnico com slides, apostilas, videoaulas e código; e monitoria para colocar o código para rodar com os alunos.

## O robô

{{< figure src="robo-pecas.webp" alt="Três peças do robô em modelo 3D: o chassi com quatro colunas, a placa com o suporte dos motores e o uniforme, uma caixa que envolve o robô." caption="Chassi, suporte dos motores sobre a placa e uniforme." >}}

{{< galeria >}}
{{< figure src="robo-aberto.webp" alt="Robô sem o uniforme: a placa preta no topo, quatro colunas cinza e duas rodas nas laterais." caption="Robô montado, sem o uniforme." >}}
{{< figure src="placa.webp" alt="Placa vista de cima, com a ESP32 à direita, o driver de motores vermelho no centro, o sensor azul acima dele e o botão liga/desliga no canto." caption="A placa de 2023, vista de cima." >}}
{{< /galeria >}}

{{< figure src="uniformes.webp" alt="Seis uniformes pretos empilhados em pirâmide, com o símbolo da BahiaRT em relevo." caption="Uniformes impressos em 3D, com o símbolo da BahiaRT em relevo." >}}

A estrutura é impressa em PLA (Fusion 360) e foi pensada para aguentar batida e ser fácil de consertar. A placa reúne ESP32, driver de motores (TB6612FNG) e sensor de movimento (MPU-6050), todos em módulos encaixados: se um queimar, basta trocar.

## Como joga

Uma câmera filma o campo e o software de visão calcula posição e ângulo de cada robô e da bola. Um programa em Python decide o movimento, converte a direção em velocidade para cada roda e manda os comandos por uma ESP32 (ESP-NOW). O simulador FIRASim permite testar a estratégia antes de ter o hardware.

## O curso

Três aulas: simulação com FIRASim (UDP, Protobuf, campos potenciais), visão computacional (VSS-Vision, calibração, identificação) e comunicação com ESP-NOW. O material da primeira aula está em [Introdução ao IEEE VSSS com FIRASim]({{< ref "/lessons/intro-ieee-vsss-firasim/index.pt-br.md" >}}).

## Meu papel

Fui o responsável pelo projeto diante do cliente: assinei a proposta e defini o escopo e a ementa. Também respondi pelo conteúdo de simulação e controle de robôs móveis. Eletrônica, mecânica, montagem e as aulas de visão e comunicação ficaram com os colegas da Project Neon.

## Resultado

Entregue em 2023. Em outubro do mesmo ano, a BahiaRT [disputou a categoria](https://www.acso.uneb.br/bahiart/index.php?n=Main.Achievements) na Competição Brasileira de Robótica, em Salvador.
