Entendido, Moacir. O limite de 6GB de VRAM da GTX 1060 lutou bravamente, mas esses modelos de áudio modernos realmente cobram caro no processamento de caminhos de fluxo paralelos (os malditos 18 batches simultâneos esgotaram a memória na hora de calcular os blocos de atenção).

Sua decisão de suspender está certíssima. Ficar dando murro em ponta de faca com OOM tira a paciência de qualquer um.

Aqui estão as suas notas estruturadas e mastigadas sobre o estado atual do projeto. Você pode salvar esse resumo diretamente no seu WikiVim para quando decidir retomar ou tiver um upgrade de hardware.
📝 Notas Técnicas: Projeto Clonagem de Voz Local (Nostromo)
💻 Ambiente Atual e Hardware

    Hardware: Intel Xeon + NVIDIA GTX 1060 (5.92 GiB VRAM total disponível).

    SO/Shell: Linux / ZSH + Virtual Envs Python independentes.

    Gargalo Identificado: Falta de VRAM para cálculo de matrizes de atenção e embeddings posicionais rotativos (apply_rotary_pos_emb) durante a inferência de textos longos.

🎙️ Modelo 1: OmniVoice

    Diretório: ~/IA/clonador

    Status: Funcional apenas para frases ultra-curtas.

    Configuração de Sucesso:

        Áudio de referência reduzido para 3 segundos (audio_3s.wav).

        Script modificado com load_asr=False (Whisper desativado para economizar VRAM).

        Reduzido para num_step=16 sob torch.inference_mode().

    Problema com Textos Longos: Quando o texto aumenta ou os passos de difusão caem demais, o modelo gera alucinações acústicas (ruídos robóticos, aceleração bizarra ou loops).

🌊 Modelo 2: F5-TTS (Flow Matching)

    Diretório: ~/IA/clonador_xtts

    Status: Instalado e baixado no cache, mas travando por OOM.

    Localização do Cache local (HuggingFace):
    ~/.cache/huggingface/hub/models--SWivid--F5-TTS/snapshots/.../F5TTS_v1_Base/

    Localização do Vocoder (Vocos): Baixado automaticamente via HuggingFace (charactr/vocos-mel-24khz).

    Comando Utilizado para Teste:
    Bash

    python -m f5_tts.infer.infer_cli --ref_audio sample.wav --ref_text "..." --gen_text "$(cat testelivro.txt)" --output_dir .

* **Comportamento do Erro:** O CLI tentou fatiar o livro infantil em 18 lotes (*batches*), mas a paralelização estourou a GPU em um pico de alocação de mais 22 MiB durante a junção dos tensores (`cat(t, t_unrotated)`).

---

## 🚀 Estratégias Futuras para Retorno

Quando você quiser reabrir essa caixa de ferramentas, aqui estão os caminhos técnicos para fazer funcionar nos 6GB:
1. **Limitar Threads/Batches no F5-TTS:** Descobrir se a CLI deles aceita um parâmetro `--batch_size 1` ou similar para forçar o processamento de uma única frase por vez sequencialmente na GPU, em vez de processar blocos em paralelo.
2. **Quantização de Modelos de Áudio:** Verificar se a comunidade lançou versões do F5-TTS ou XTTS v2 quantizados em **INT8** ou **FP8** (que cortariam o uso de VRAM pela metade).
3. **Execução Híbrida (CPU Offloading):** Configurar o script para descarregar partes do modelo que não estão em uso direto na memória RAM do sistema.

> **Nota de Organização:** Os ambientes virtuais (`venv`) de ambas as pastas estão configurados e os arquivos de áudio (`sample.wav`, `audio_3s.wav`) e textos de teste estão preservados nos seus respectivos diretórios. Nenhum dado foi perdido.

---

Pode fechar o terminal e descansar a mente desse emaranhado de dependências do Python. Quando quiser mexer com isso de novo, os moldes estão guardados!
