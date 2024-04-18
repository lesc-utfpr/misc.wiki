# GralhaBots
A equipe GralhaBots participa da competição [Flying Robots Trial League](http://www.robocup.org.br/wiki/doku.php?id=flying) organizada pela RoboCup Brasil.

# Drone


# Hardware
O hardware do drone consiste em diversos componentes, alguns são necessários para o funcionamento do drone: 
- Pixhawk 4
- Power Module
- Motores
- Bateria
- ESC's

Outros trabalham juntos para melhorar a estabilidade e proporcionar o vôo autonomo.
- Jetson Nano
- RealSense
- Optflow

## Pixhawk4
Utilizamos a [https://fusion.engineering/flight-controllers-explained-for-everyone/](controladora de vôo), de hardware aberto, [https://holybro.com/collections/autopilot-flight-controllers/products/pixhawk-4](Pixhawk4) da holybro que roda o firmware open source de autopiloto [https://px4.io/](px4)
A controladora de vôo pode ser considerada o cérebro do drone, ela tem a função de receber os dados dos sensores, analisar esses dados e depois comandar o drone para que ele faça aquilo que foi pedido.

### Sensores
A pixhawk4 vem com diversos sensores que auxiliam na sua odometria, são alguns deles:
- Barometro, auxilia na medida de altitude
- Giroscópio, possibilita a medição de rotação relativa do drone
- Acelerômetro, provê a medição de aceleração do drone

## Jetson Nano
Para a execução do controle em tempo hábil é necessário uma capacidade de processamento que não está presente na pixhawk4, por isso utilizamos a jetson nano "onboard" para executar o processamento mais intensivo requisitado pelo ros e pela visão computacional.
Na jetson nano são conectados o optflow, o lidar e a realsense. Ela coleta os dados desses sensores, os processa e os envia por meio da biblioteca mavros esses dados para a pixhawk4, que executa os comandos e faz o controle dos motores.

### ESC's
ESC(Eletronic Speed Controler) é um componente essêncial para o funcionamento do drone,

## ESC's
Após a pixhawk4 receber os dados dos sensores 
