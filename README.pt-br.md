# Projeto: Treinamento de um Modelo YOLOv3 com Transfer Learning

![Linguagem](https://img.shields.io/badge/Linguagem-Python-blue.svg)
![Framework](https://img.shields.io/badge/Framework-Darknet-lightgrey.svg)
![Técnica](https://img.shields.io/badge/T%C3%A9cnica-Transfer%20Learning-orange)
![Ambiente](https://img.shields.io/badge/Ambiente-Google%20Colab%20(GPU)-yellow.svg)
![Dataset](https://img.shields.io/badge/Dataset-COCO-green.svg)

---

## 📖 Sobre o Projeto

O objetivo principal é aplicar a técnica de **Transfer Learning** para treinar um modelo de detecção de objetos de última geração, o **YOLOv3 (You Only Look Once)**. O projeto foi inteiramente desenvolvido no ambiente Google Colab, aproveitando o acesso a GPUs para acelerar o processo de treinamento, e utilizou uma parte do famoso dataset COCO.

---

## 🎯 Conceitos e Tecnologias

Este projeto demonstra a aplicação prática dos seguintes conceitos e ferramentas:

* **Detecção de Objetos:** A tarefa de localizar e classificar múltiplos objetos em uma imagem.
* **YOLO (You Only Look Once):** Uma arquitetura de rede neural extremamente rápida e eficiente para detecção de objetos em tempo real.
* **Darknet:** O framework de código aberto, escrito em C e CUDA, que serve de base para o YOLO. Foi utilizada a versão mantida por **AlexeyAB**, que é compatível com ambientes modernos.
* **Transfer Learning:** A técnica de iniciar o treinamento a partir de pesos pré-treinados em um grande dataset (ImageNet), acelerando a convergência e melhorando a performance.
* **Dataset COCO:** Um dos maiores e mais utilizados datasets para detecção, segmentação e outras tarefas de visão computacional.
* **Google Colab (GPU):** Ambiente de notebook baseado em nuvem, essencial para treinar modelos de Deep Learning sem a necessidade de um hardware local potente.

---

## 🛠️ Metodologia

O pipeline desenvolvido no notebook seguiu os seguintes passos:

1.  **Configuração do Ambiente:** Preparação do Google Colab, habilitando o acelerador de GPU.
2.  **Compilação do Darknet:** Clonagem do repositório de AlexeyAB e compilação do framework com as flags corretas para `GPU`, `CUDNN` e `OpenCV`, incluindo a especificação das arquiteturas de GPU do Colab para evitar erros de compatibilidade CUDA.
3.  **Preparação dos Dados:** Download de uma parte do dataset COCO (imagens de 2014) e dos rótulos já convertidos para o formato YOLO.
4.  **Configuração do Treinamento:** Edição dos arquivos de configuração do YOLO (`.cfg` e `.data`) para ajustar os parâmetros de treinamento (como `batch size` e `subdivisions`) e para apontar para os caminhos corretos do dataset e da pasta de backup no Google Drive.
5.  **Treinamento:** Execução do processo de treinamento usando Transfer Learning a partir dos pesos convolucionais pré-treinados (`darknet53.conv.74`).
6.  **Teste e Inferência:** Utilização do modelo recém-treinado para fazer detecções em imagens de teste e visualizar os resultados.

---

## ⚙️ Como Executar

O notebook `Object_Detection_with_YOLO_and_Darknet.ipynb` contém todo o código e as instruções. Para executá-lo:

1.  Abra o notebook no Google Colab.
2.  Certifique-se de que o ambiente de execução está configurado para usar **GPU**.
3.  Execute as células em ordem. O notebook é autossuficiente e irá baixar o Darknet, compilar, baixar os dados e iniciar o treinamento.

---

## ⚠️ Desafios e Soluções

Durante o desenvolvimento, alguns desafios comuns em ambientes de Deep Learning foram encontrados e solucionados:

* **Erro de Compilação CUDA (`unsupported toolchain`):** Resolvido ao compilar a versão do Darknet de AlexeyAB e especificando as arquiteturas de GPU do Colab no `Makefile`.
* **Erros de Configuração (`batch=1`):** Corrigido ajustando o arquivo `.cfg` para usar parâmetros adequados para treinamento, em vez de inferência.
* **Links de Datasets Quebrados:** O script original de download de dados estava desatualizado. A solução foi substituir o script por comandos `wget` diretos, apontando para fontes de dados confiáveis e ativas.
* **Caminhos de Arquivos Inválidos:** Solucionado ao criar um script para gerar os arquivos de lista (`.txt`) localmente e ao editar o arquivo `.data` para usar caminhos absolutos do ambiente Colab, incluindo um caminho de backup para o Google Drive para garantir a persistência dos pesos.

---

## 👨‍💻 Author

<img 
  align=left 
  margin=10 
  width=80 
  src="https://avatars.githubusercontent.com/u/188269406"
/>
<p>&nbsp&nbsp&nbsp&nbspLuciano Grossi<br/><br/>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/grossitech"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
    <a href="https://twitter.com/lucianogrossi"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter"></a>
    <a href="https://www.linkedin.com/in/lucianogrossi"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## 📜 License

This project is under the MIT License. See the [LICENSE](LICENSE) file for more details.