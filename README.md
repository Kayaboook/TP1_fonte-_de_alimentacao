# Fonte de alimentação de 12 V

Fonte linear regulada de 12 V em corrente contínua, com LM7812, numa placa de duas camadas. Desenhada em KiCad.

![Vista 3D da placa](docs/images/placa-3d.png)

## Características

| | |
|---|---|
| Saída | 12 V DC |
| Corrente considerada no projeto | 250 mA (3 W) |
| Entrada | Transformador de baixa tensão, AC (ver [avisos](#avisos)) |
| Regulador | LM7812 com dissipador |
| Proteção | Fusível de 500 mA na entrada |
| Dimensões | 90 × 60 mm, duas camadas |

O que era pedido está em [docs/enunciado.md](docs/enunciado.md).

## Como funciona

```text
Transformador → fusível → ponte de díodos → filtragem → LM7812 → interruptor → saída de 12 V
```

1. **Fusível (F1):** corta a alimentação se a corrente for demasiado alta.
2. **Ponte de díodos (D1 a D4):** transforma a corrente alternada em corrente contínua pulsada.
3. **Filtragem (C1, C3, C4):** o condensador de 470 µF reduz a ondulação, e os cerâmicos atenuam o ruído de alta frequência.
4. **Regulador (IC2):** mantém a saída nos 12 V.
5. **Interruptor e LED (SW1, D5):** ligam a saída e mostram que está ligada.

![Esquema elétrico](docs/images/esquema.png)

## Como foi feito

**1. Esquema.** Ligámos os blocos pela ordem do percurso da energia e escolhemos os encapsulamentos pedidos.

**2. Contas.** O pior caso é uma entrada de 25 V AC, com cerca de 0,7 V em cada díodo:

- Tensão à entrada do regulador: 25 × √2 − 2 × 0,7 ≈ **34 V**
- Calor no regulador, com 250 mA: (34 − 12) × 0,25 ≈ **5,5 W**

O regulador dissipa mais do que os 3 W que chegam à carga. Foi por isso que juntámos um dissipador.

**3. Placa.** A entrada e a saída ficaram em lados opostos, o interruptor junto ao bordo e o regulador na margem, com espaço para o dissipador. As pistas usam as duas camadas.

![Pistas nas duas camadas](docs/images/pistas.png)

**4. Fabrico.** Exportámos os Gerbers, a furação com e sem metalização, a lista de materiais e a posição dos componentes.

## Avisos

Este projeto é académico e não inclui resultados de montagem nem de ensaios. Antes de fabricar ou ligar:

- **Nunca ligar a placa diretamente à rede de 230 V.** Usar sempre um transformador isolado de baixa tensão.
- **Não usar 25 V AC sem rever o projeto.** Os 34 V calculados ficam quase no limite absoluto de 35 V do LM7812, e um transformador sem carga dá mais do que a tensão nominal.
- **O condensador C1 tem de ser de 35 V, no mínimo.** O esquema indica 35 V, mas o ficheiro da placa ainda mostra 25 V, valor que não serve para esta entrada. Um de 50 V dá mais margem, desde que caiba no espaço previsto.
- Seguir a lista de verificação em [docs/VALIDACAO.md](docs/VALIDACAO.md).

## Pastas

- `hardware/`: esquema e placa editáveis em KiCad
- `docs/`: esquema em PDF, relatório técnico, enunciado resumido e verificação
- `bom/`: lista de materiais
- `fabrication/`: Gerbers, furação e posição dos componentes

## Autores

Echarme Kaya e Daizi Monteiro. Sistemas Embebidos, Licenciatura em Engenharia Eletrotécnica e das Telecomunicações, EST, Castelo Branco, 2026/2027.

Não foi atribuída uma licença a este projeto. As bibliotecas e os modelos de terceiros mantêm as suas próprias licenças.
