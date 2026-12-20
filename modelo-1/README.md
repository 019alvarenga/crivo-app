# Modelo de reconhecimento do Crivo

Baixado pelo app uma única vez, para reconhecer momentos e assuntos nas fotos. Roda no Mac: nenhuma foto é enviada.

É o [SigLIP 2 base patch16 224](https://huggingface.co/google/siglip2-base-patch16-224), do Google, revisão `75de2d55ec2d0b4efc50b3e9ad70dba96a7b2fa2`, sob a licença Apache 2.0 (arquivo `LICENSE`).

Mudanças em relação ao original: convertido para Core ML, pesos compactados em 8 bits e vocabulário reduzido ao alfabeto latino.
