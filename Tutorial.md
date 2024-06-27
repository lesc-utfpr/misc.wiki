# Explicação do Funcionamento
Esta página tenta explicar de uma maneira geral o funcionamento de um drone, seu hardware, dentre outros conhecimentos necessários para seu desenvolvimento.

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

### Carga máxima e mínima de baterias de lítio
No geral, pode se dizer que as baterias de lítio funcionam em uma faixa de 3.2V a 4.2V por célula, com sua tensão nominal situada em aproximadamente 3.7V [por célula](Tutorial#O-que-é-um-C). 
Isso significa que, na maioria das baterias, se você deixar uma bateria de lítio descarregar abaixo de 3.2V, há a chance de a bateria ser danificada permanentemente, e quanto mais abaixo dessa tensão maior a chance de danos.
Também quer dizer que se você elevar a tensão da bateria acima de 4.2V por célula as chances da bateria explodir e pegar fogo aumentam proporcionalmente.
Logo, no geral, é recomendado carregar a bateria até 4.2V por célula e utilizar sua carga até 3.7V por célula.
Para fins gerais, **nas baterias que usamos**:
+ Tensão máxima: 4.2V/célula
+ Tensão nominal: 3.7V/célula
+ Tensão mínima: 3.2V/célula

### O que é um S
Talvez você tenha percebido que nos parágrafos anteriores, quando é falado sobretensão máxima, mínima e nominal é dito que aqueles valores são por célula. Mas o que isso significa?
Uma bateria de lítio, devido as caraterísticas químicas dos materiais utilizados para sua construção, não consegue ultrapassar 4.2v sem que o risco de explosão aumente consideravelmente e proporcionalmente.
Porém, se você olhar as baterias que são usadas no nosso drone, perceberá que elas, em sua maioria, possuem uma tensão de 11.2v escrita no seu corpo. Como é possível que a bateria do drone tenha 11.2v se foi dito antes que a bateria tem limitações físicas que a impedem de ultrapassar 4.2v? 
Se você olhar a bateria bem de perto, vai perceber que dentro dela existem 3(no caso das baterias de 11.2v) "tijolos" um em cima do outro. Cada um desses pedaços é uma bateria de lítio, que para fins de discernimento são chamadas de células e abreviadas para "S". Sendo que essas célular são, no geral, ligadas em série, o que aumenta a tensão de saída que se pode obter. Colocando 3 células em série se obtem uma tensão nominal de 11.2v
Isso quer dizer, que se você demontar uma dessas baterias(por favor não faça isso, elas são caras) vai achar varias baterias menores(células) conectadas em série para atingir a tensão nominal da bateria.
Então se você pegar uma bateria e quiser descobrir quantas células ela tem é só dividir a tensão anunciada nela(Geralmente essa é a tensão nominal da bateria, mas pode ser a tensão máxima) por 3.7 e o resultado será a quantidade de células.
Para obter a tensão que você deve carregar a bateria deve multiplicar a quantidade célular por 4.2v
Por exemplo: 
Número de células = $11.2v/3.7v=3$ 
- Tensão Máxima =  $3*4.2v=12.6v$ 
- Tensão Nominal = $3*3.7v=11.2v$
- Tensão Mínima =  $3*3.2V=9.6v$

Logo, você deve carregar essa bateria até 12.6V e, de preferência, usa-la até a tensoa chegar a 11.2v e, após isso, carrega-la novamente para aumento da longevidade. Sendo que abaixo de 9.6v as chances da bateria ser danificada permanentemente aumentam exponencialmente.


### O que é um C
Para entender o próximo tópico, é importante compreender uma medida da bateria que é o C. No caso das baterias, o C se refere a capacidade nominal da bateria, essa informação é encontrada impressa em algum local da bateria e provavelmente etsará escrito como "*número MAh*" o número é a quantidade em mili amperes/hora(MAh) que também pode ser representado como Ah(Ampere Hora) 1 Ah é equivalente a 1000MAh. Logo 5200 MAh podem ser entendidos como 5.2 Ah. 
Essa medida de capacidade expressa que a bateria consegue provar aquela corrente por um período inimterrupto de 1 hora ou a metade dela por 2 horas. 5Ah significa que a bateria consegue entregar 5A por 1 horas, ou 2.5A por 2 horas, ou 1A por 5 horas, e ai segue.
Concluindo, para uma bateria de 5200MAh, C=5200MAh ou 5.2Ah. Para uma bateria de 1600MAh, C=1600MAh ou 1.6Ah. C=Capacidade nominal da bateria. 

### Saída máxima de corrente 
A saída máxima de corrente(E consequentemente potência) está diretamente ligada com o C da bateria



### Como carregar uma bateria de lítio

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


