# Explicação do Funcionamento
Esta página explica de uma maneira geral o funcionamento de um drone, seu hardware, dentre outros conhecimentos necessários para seu desenvolvimento.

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

## Baterias
Pode se dizer que as baterias são a vida do drone pois sem elas não é possível que nenhuma das ações descritas abaixo sejam executadas. No nosso drone utilizamos duas baterias de polímero de lítio(LIPO), uma com maior capacidade para os motores e uma com menor capacidade para os controladores.

### Carga e descarga de baterias
No geral, pode se dizer que as baterias de lítio funcionam em uma faixa de 3.2V a 4.2V por célula, com sua tensão nominal situada em aproximadamente 3.7V (por célula)[Tutorial#O-que-é-um-C]. 
Isso significa que, na maioria das baterias, se você deixar uma bateria de lítio descarregar abaixo de 3.2V, há a chance de a bateria ser danificada permanentemente, e quanto mais abaixo dessa tensão maior a chance de danos.
Também quer dizer que se você elevar a tensão da bateria acima de 4.2V por célula as chances da bateria explodir e pegar fogo aumentam proporcionalmente.
Logo, no geral, é recomendado carregar a bateria até 4.2V por célula e utilizar sua carga até 3.7V por célula.


### Saída máxima de corrente 

### O que é um C

### O que é um S

## Pixhawk4
Utilizamos a [controladora de vôo](https://fusion.engineering/flight-controllers-explained-for-everyone/), de hardware aberto, [Pixhawk4](https://holybro.com/collections/autopilot-flight-controllers/products/pixhawk-4) da holybro que roda o firmware open source de autopiloto [px4](https://px4.io/)
A controladora de vôo pode ser considerada o cérebro do drone, ela tem a função de receber os dados dos sensores, analisar esses dados e depois comandar o drone para que ele faça aquilo que foi pedido.

### Sensores
A pixhawk4 vem com diversos sensores que auxiliam na sua odometria, são alguns deles:
- Barometro, auxilia na medida de altitude
- Giroscópio, possibilita a medição de rotação relativa do drone
- Acelerômetro, provê a medição de aceleração do drone

## Jetson Nano
Para a execução do controle em tempo hábil é necessário uma capacidade de processamento que não está presente na pixhawk4, por isso utilizamos a jetson nano "onboard" para executar o processamento mais intensivo requisitado pelo ros e pela visão computacional.
Na jetson nano são conectados o optflow, o lidar e a realsense. Ela coleta os dados desses sensores, os processa e os envia por meio da biblioteca mavros esses dados para a pixhawk4, que executa os comandos pedidos pelo softare de controle por meio do controle preciso dos motores.

## Power Management Module
A pixhawk4, por si só, não tem a capacidade de chavear a corrente necessária para ligar os motores, por isso é utilizado o Power Management Module(PMM) para fazer ese trabalho. A bateria de lítio é conectada diretamente no PMM que se comunica diretamente com a pixhawk4 recebendo as informações sobre 

![Ilustração demonstrando cabeamento do PMM](fotos/tutorial/pixhawk4_pmm_board.png)
## ESC's

ESC(Eletronic Speed Controler) é um componente essêncial para o funcionamento do drone. Cada ESC recebe um [sinal pwm](https://www.citisystems.com.br/pwm/) da PMM da pixhawk4 e modula a saída de energia que vai para os motoresde acordo com esse sinal, para gerar a potência necessária para propiciar o vôo. 


