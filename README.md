# central-contabil-runtime

Pacote de apoio (Python + OCR de código aberto) baixado pelo instalador da Central Contábil.
Não contém dados, logins nem regras de negócio: só o interpretador Python e as bibliotecas
(RapidOCR, ONNX Runtime, PyMuPDF, NumPy, Pillow, OpenCV) com os modelos de OCR.

O instalador confere o SHA-256 e a assinatura digital de cada pacote antes de usar,
então um arquivo diferente do publicado é recusado.
