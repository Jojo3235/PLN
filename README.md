# Tema 5.2-Arquitecturas basadas en Atención y Transformadores (Transformer, BERT, GPT)

# Preparación del entorno
Para la ejecución de estos cuadernos vamos a necesitar las librerías PyTorch y Transformers.
Pytorch puede dar algunos problemas de instalación relacionados con las características del hardware sobre el que nos encontremos.
Se recomienda visitar la [página oficial de Pythorch](https://pytorch.org/get-started/locally/) para determinar el repositorio correcto desde donde instalar el paquete.

![alt text](assets/PyTorch-Get-Started.png)

Algunos ejemplos:
```bash
pip installl torch torchvision --index-url https://download.pytorch.org/whl/cu128 # Instalación de PyTorch con sorporte GPU CUDA 12.8
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu    # Instalación de PyTorch con soporte solo para CPU (si no dispones de GPU).
```

Para instalar la librería Transformers:

```bash
pip install transformers`
```

**NOTA:** Es posible que al instalar la librería Transformers nos de un problema con otra librería que utiliza internamente (Keras). Si esto se produce probar a hacer: 

```bash
pip install tf-keras
```

# Enlaces y Referencias
- [HuggingFace-Transformers](https://huggingface.co/docs/transformers/index): Página oficial en HugginFace sobre la librería Transformers.
- [HuggingFace LLM Course](https://huggingface.co/learn/llm-course/chapter1): Curso sobre LLMs en HuggungFace.