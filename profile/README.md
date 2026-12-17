# Análise de imagens de pastagens degradadas para identificação de elementos ambientais

As pastagens ocupam grandes áreas no Brasil e no mundo. Elas podem ser consideradas a
principal fonte de alimentação do gado. Porém, grande parte destas áreas estão com indícios
de degradação, que consiste na queda acentuada e contínua da produtividade da pastagem, no
decorrer do tempo. 

Além disso, ocorre um aumento excessivo do percentual de plantas
daninhas, que ocasiona a diminuição ou inviabilização temporária da capacidade produtiva do
pasto. Isto acontece por conta da competição pelas plantas daninhas no capim e nas
leguminosas forrageiras. 

Para evitar a degradação da pastagem, o manejo preventivo é a
forma mais eficaz, e para isso, é necessário fazer o controle rotineiro da taxa de lotação
(número de animais por área de pasto), analisar anualmente o solo, fazer a manutenção
periódica da sua fertilidade e controlar as plantas daninhas e insetos-praga. 

Dentro deste
contexto, este trabalho desenvolveu um aprendizado de máquina com a arquitetura e o modelo
do YOLO, com o objetivo de reconhecer os elementos ambientais em pastagens, para fornecer
maior controle do nível de degradação, e assim, realizar de forma mais assertiva o manejo de
plantas daninhas e a reposição de nutrientes do solo. 

Para avaliar o resultado, foram feitos acompanhamentos com um
especialista da área a fim de verificar se as detecções estavam corretas, onde a análise do
resultado foi positiva para algumas imagens. 

Entretanto o nível de confiança atribuído às
detecções corretas foi baixo, devido ao conjunto limitado de imagens classificadas.

## Aquisição das imagens

As imagens foram adquiridas através da parceria com o Laboratório de Processamento de Imagens e Geoprocessamento [(LAPIG)](https://lapig.iesa.ufg.br/).

Sendo que elas tem as seguintes caracteristicas:
- Número total de 2042 imagens.
- Capturadas a 50 metros de altura.
- Capturadas pelos drones: Anafis (Parrot), Phantom 4 e Mavic 3 (DJI).
- Capturadas no ano de 2022.

<img width="312" height="483" alt="image" src="https://github.com/user-attachments/assets/89c6fdd9-9d19-4195-ad99-3562d2d631eb" />

> Fonte: o autor.

# Classificação das imagens

Para realizar as marcações nas imagens foi utilizada a ferramenta [Label Studio](https://labelstud.io/guide), na qual permitiu realizar marcações de maneira simultanêa com pessoas de localizações diferentes.

# Visão Geral

<img width="630" height="244" alt="image" src="https://github.com/user-attachments/assets/730b493f-eb63-4a9c-8cdb-b1dc0c7f678e" />

> Fonte: o autor.

# Classes iniciais

- Folhas estreitas.
- Folhas largas.
- Arbusto pequeno.
- Arbusto grande.
- Pasto.
- Navalhão.
  
<img width="803" height="379" alt="image" src="https://github.com/user-attachments/assets/23565492-f117-4844-859a-4691af392911" />

> Fonte: o autor.

# Modelos gerados

Ao longo do treinamento dos modelos foram adaptadas as quantidades de classes e tipos de classificação, pois estavam gerando confusões com relação as detecções, onde as classes representavam a carascterística de tipo e tamanho ao mesmo tempo. Nesse sentido, as seguintes adequações foram aplicadas:

**Remoção de classes:** 
- **Pasto -** Elemento de maior predominância nas imagens.
- **Navalhão -** Removida pois tinham outra planta mais predominante capim-capeta.
- **Arbusto pequeno -** Removida pois tinha pouca quantidade de classificações, e gerava confusão no modelo por definir proporção e tipo de folha ao mesmo tempo.
- **Arbusto grande -** Removida pois tinha pouca quantidade de classificações, e gerava confusão no modelo por definir proporção e tipo de folha ao mesmo tempo.

**Aumento da base de dados**
- Para melhorar os modelos, foram feitos cortes nas classificações com 30px de bordas.
  
<img width="170" height="172" alt="image" src="https://github.com/user-attachments/assets/5f4c7afe-87c6-468d-ad46-521ecc7c6d2c" />

> Fonte: o autor.

**Inclusão de imagens de fundo**
- Para melhorar a confusão com relação ao fundo, foram colocadas imagens de solo exposto e cupim sem marcações.

<img width="124" height="237" alt="image" src="https://github.com/user-attachments/assets/15768ee9-dcd8-4985-8d3d-c829de0a9587" />

> Fonte: o autor.

> [!IMPORTANT]
> Todas as decisões tomadas para as adequações foram aplicadas após analisar os resultados obtidos em cada modelo.

# Modelo final

Para o modelo final, foram aplicadas técnicas de data_augmentation fornecidos pelo próprio YOLO.

<img width="690" height="214" alt="image" src="https://github.com/user-attachments/assets/28d7fbbb-9108-455e-aa03-7f56d9618157" />

> Informações sobre as configurações aplicadas.
> Fonte: o autor.

<img width="352" height="111" alt="image" src="https://github.com/user-attachments/assets/5ff3ee08-c397-4c9e-a671-e7d0eddfb79a" />

> Informações sobre as configurações de treinamento e validação dos modelos 19 e 20.
> Fonte: o autor.

Com todas as adequações aplicadas, o modelo final apresentou um melhor resultado com relação a distinção da própria classe e ao fundo.

<img width="612" height="513" alt="image" src="https://github.com/user-attachments/assets/0d3ce189-7263-4a32-9741-b89cbe150113" />

> Matriz de confusão do modelo 20.
> Fonte: o autor.

No geral, os resultados foram parcialmente satisfatórios onde:
- Várias folhas largadas foram marcadas corretamente, porém com um nível de confiança baixo.
- Marcações de elementos ambientaias incorretos nos cantos.

<img width="4608" height="3456" alt="0d4113a4-5bd6b856-P7100761" src="https://github.com/user-attachments/assets/38260e34-063d-47d7-ac38-bbcb45853ade" />

> Imagem após rodar a predição do modelo 20. Tamanho da imagem: 4.608 x 3.456 pixels.
> Fonte: o autor.

# Considerações finais

Adaptações foram feitas na base de dados, para obter o melhor resultado, mas:
- A quantidade de imagens por classe não foi suficiente.
- Dificuldade na classificação dos elementos ambientais devido a distância longa das imagens.

Para obter melhores resultados seria necessário ter:
- Obter um conjunto de dados maior. Com captura de imagens mais próximas do solo.




