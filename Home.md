# Modelagem framework
## Diagrama
![diagrama de classes](https://github.com/danielsmithm/Home-Control/blob/diagrama_classes/Modelo%201.png)
### Explicação
- Um imóvel é uma ```propriedade``` que possui um ```component```
- ```component``` pode ser um ```leaf``` ou ```módulo```, ```módulo``` pode ter outros ```módulos``` dentro dele
- ```usuários``` são ligados à esses ```módulo```
- ```leaf``` terão ```dispositivos```, ```embarcado``` e um ```monitor```

## Pontos de extensão
### Comportamentos de Interruptores:
- Verificar se está ligado.
- Ligar/Desligar interruptor.

### Comportamentos de Sensores:
- Verificar valor atual.

### Comportamentos de Potenciometros:
- Alterar valor.
- Recuperar valor atual.

## Aplicações
- [Controle de uma casa](#controle-de-uma-casa)
- [Controle de um condomínio](#controle-de-um-condomínio)
- [Controle de um shopping](#controle-de-um-shopping)

### Controle de uma casa
- Uma casa é uma ```propriedade``` ***residência***
- ***residência*** tem um ```módulo público``` ***home***
  - ***home*** terá os ```leafs``` ***sala***, ***cozinha***, ***jardim***, ***entrada*** e etc
  - ***home*** terá os ```módulos privados``` ***quarto de fulano***, ***quarto de cicrano*** e etc
    - ***quarto de fulano*** terá o ```leaf``` ***dispositivos quarto de fulano***

### Controle de um condomínio
- Um condomínio é uma ```propriedade``` ***propriedade_condomínio***
- ***propriedade_condomínio*** terá o ```módulo público``` ***condomínio*** 
  - ***condomínio*** terá os ```leafs``` ***jardim***, ***piscina***, ***sauna***, ***entrada*** e etc
  - ***condomínio*** terá os ```módulos privados``` ***prédio a***, ***prédio b***, ***prédio b*** e etc
    - ***prédio a*** terá os ```leafs``` ***elevador***, ***entrada***, ***escada*** e etc
    - ***prédio a*** terá os ```módulos privados``` ***andar 1***, ***andar 2***, ***andar 3***, ***apt 101***, ***apto 203*** e etc
      - ***apto 101*** terá os ```leafs``` ***sala***, ***cozinha***, ***entrada*** e etc
      - ***apto 101*** terá os ``módulos privados``` ***quarto de fulano***, ***quarto de cicrano*** e etc
        - ***quarto de fulano*** terá o ```leaf``` ***dispositivos quarto de fulano***

### Controle de um shopping
