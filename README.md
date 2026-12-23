# Ransomware - estudo educacional

Projeto em Python criado para estudar os fundamentos de criptografia simétrica com `cryptography/Fernet` e o fluxo de um ransomware em ambiente controlado.

> **Uso exclusivamente educacional.** Execute somente em arquivos e máquinas de teste que você possua ou tenha autorização explícita para usar. Não utilize este código para afetar sistemas de terceiros.

## Estrutura

```text
ransoware/
├── ransoware.py       # gera a chave e criptografa os arquivos de teste
├── descriptografar.py # restaura os arquivos usando a chave
└── LEIA ISSO.txt      # mensagem gerada pelo script de demonstração
```

## Pré-requisitos

- Python 3
- Biblioteca `cryptography`

```bash
python3 -m pip install cryptography
```

## Uso seguro

1. Use uma pasta isolada e dedicada a testes.
2. Coloque cópias de arquivos fictícios em `ransoware/test_files`.
3. Execute o script a partir da pasta `ransoware`:

```bash
cd ransoware
python3 ransoware.py
```

4. Para restaurar os arquivos, mantenha o arquivo `chave.key` gerado pelo primeiro script:

```bash
python3 descriptografar.py
```

Não execute os scripts em diretórios com dados pessoais, profissionais ou documentos sem backup.

## Tecnologias

- Python
- Biblioteca cryptography
- Fernet symmetric encryption