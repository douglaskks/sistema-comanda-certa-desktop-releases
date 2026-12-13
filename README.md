# Comanda Certa para Windows — Distribuição e Atualizações

Repositório de **distribuição** do Comanda Certa para Windows. Aqui ficam os instaladores
oficiais e os arquivos que permitem a **atualização automática** do aplicativo. O código-fonte
fica em repositório próprio e privado.

> Este repositório **não contém código**: só os arquivos de cada versão publicada
> (`.exe`, `.blockmap` e `latest.yml`).

## 📥 Instalação

1. Acesse a aba **[Releases](../../releases)** e baixe o instalador mais recente:
   `ComandaCerta-Setup-<versão>.exe`.
2. Execute o instalador. Ele pede a permissão de administrador do Windows e instala em
   `C:\Program Files\Comanda Certa`, com atalho na área de trabalho.
3. Como o instalador ainda não tem assinatura digital, o Windows pode mostrar o aviso
   **"O Windows protegeu o computador"**. Clique em **Mais informações → Executar assim mesmo**.
4. Abra o **Comanda Certa** e entre com o login da sua loja.

## 🖨️ Impressora e ⚖️ balança

No app, em **Configurações › Impressoras e balança**:

- **Impressoras:** os pedidos saem sozinhos na impressora escolhida, sem a janela de impressão.
- **Balança** (Urano ou Toledo, pelo cabo serial ou adaptador USB-serial): escolha a porta
  (COM1, COM3…) e a velocidade (normalmente **9600**; se não ler, tente **2400**). No PDV, ao
  escolher um produto vendido por peso, o peso aparece sozinho.

## 🔄 Atualização automática

O app se atualiza sozinho; não é preciso baixar e instalar de novo a cada versão:

- Ao abrir (e a cada 4 horas), o app confere se há uma versão mais nova aqui.
- Se houver, ele **baixa em segundo plano**, sem atrapalhar o atendimento.
- A versão nova é instalada **quando o app é fechado**, nunca no meio do expediente.

## 🧾 Versões

Versionamento **MAIOR.MENOR.CORREÇÃO**:

| Mudança | Exemplo | Quando |
|---|---|---|
| CORREÇÃO | `1.0.0 → 1.0.1` | Correção de erro |
| MENOR | `1.0.0 → 1.1.0` | Recurso novo, compatível |
| MAIOR | `1.0.0 → 2.0.0` | Mudança que quebra compatibilidade |

---

## 📔 Histórico de versões

### v1.0.0 — primeira versão pública

- Abre o painel do Comanda Certa numa janela própria, sem barra de navegador.
- **Impressão automática** dos pedidos e comandas, com fila que não perde cupom: se a impressora
  estiver desligada ou sem papel, o app tenta de novo sozinho; se continuar falhando, o cupom fica
  marcado como "Falhou" no painel para mandar de novo. A fila continua guardada mesmo se o computador desligar.
- **Venda por peso:** lê o peso direto da balança **Urano** ou **Toledo**.
- **Atualização automática** por este repositório.

---

<sub>Comanda Certa — sistemacomandacerta.com.br</sub>
