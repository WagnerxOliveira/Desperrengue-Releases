# Desperrengue — Canal Oficial de Distribuição Binária & OTA (Android)

Este repositório é dedicado **exclusivamente à distribuição de binários compilados e assinados (desperrengue.apk)** e ao feed de atualização automática *Over-The-Air* (**OTA Zero-Browser**) do aplicativo **Desperrengue**.

> **Isolamento de Propriedade Intelectual:** Todo o código-fonte, infraestrutura de backend, motores antifraude e pipelines de compilação residem em cofre privado isolado. Nenhum código-fonte é armazenado neste repositório.

---

## Download Direto (Android Beta)

- **Instalador Oficial Rolante (eta-latest):**  
  [**Baixar desperrengue.apk**](https://github.com/WagnerxOliveira/Desperrengue-Releases/releases/download/beta-latest/desperrengue.apk)

---

## Atualização Automática e Segurança Criptográfica

1. **Verificação Automática ETag (304 Not Modified):** O aplicativo instalado consulta periodicamente o canal eta-latest sem consumo desnecessário de franquia de dados.
2. **Integridade SHA-256 & Certificado Digital X.509:** Antes de acionar o PackageInstaller nativo do Android, o aplicativo valida em *streaming* TLS 1.3 o hash SHA-256 publicado nas notas da versão e a assinatura criptográfica oficial do pacote.