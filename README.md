<div align="center">

# 🏛️ Solicitações para Prefeituras

### Portal e apps para o cidadão abrir pedidos de serviço público e a prefeitura encaminhar, acompanhar e mapear cada um

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-Expo-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

**[🔗 Ver demonstração](https://prefeitura.final.jsatecsistemas.com.br)**

> 🔒 **Código privado**: sistema desenvolvido para prefeituras. Este repositório apresenta o projeto (portal web e dois apps): problema, solução, arquitetura e telas. Posso demonstrar o código em entrevista.

</div>

---

## 📸 Telas

| Painel com estatísticas | Mapa das solicitações |
|---|---|
| ![Estatísticas](assets/dashboard-estatisticas.png) | ![Mapa](assets/mapa-localizacao.png) |

| Nova solicitação | Encaminhamento entre setores |
|---|---|
| ![Solicitação](assets/cadastro_solicitacao.png) | ![Encaminhamento](assets/encaminhamento.png) |

<details>
<summary>Administração: secretarias, funcionários, campos dinâmicos e logs</summary>

| | |
|---|---|
| ![Secretarias](assets/cadastro-secretarias-setores.png) | ![Associação](assets/associacao-setores-funcionarios.png) |
| ![Campos dinâmicos](assets/cadastro_tabela_sql.png) | ![Funcionários](assets/funcionarios.png) |
| ![Painel](assets/dashboard.png) | ![Logs](assets/logs.png) |

</details>

---

## 🎯 Problema

Pedidos como poda de árvore, buraco na rua ou iluminação chegavam à prefeitura por telefone, papel ou e-mail. Era difícil saber em que setor cada pedido estava, o cidadão não tinha como acompanhar e não havia visão de onde os problemas se concentravam.

## 💡 Solução

Três aplicações sobre o mesmo banco:

- **Portal web:** o cidadão escolhe o serviço, descreve o problema, anexa **fotos e documentos**, marca o local no mapa e recebe um **protocolo** para acompanhar.
- **App do cidadão (React Native):** o mesmo fluxo no celular, com câmera, galeria e consulta das próprias solicitações.
- **App do funcionário (React Native):** consulta e resposta dos encaminhamentos do seu setor.

Na administração, a prefeitura cadastra **secretarias e setores**, associa funcionários, **encaminha** pedidos entre setores, vê tudo num **mapa** e em gráficos e consulta o **log** de cada ação.

O ponto central é o **formulário dinâmico**: cada serviço pode ter campos próprios (ex.: "profundidade do buraco"), criados pela tela de administração. O sistema cria e altera as tabelas do banco sozinho, sem precisar de programador para cada serviço novo.

---

## 🏗️ Arquitetura

```mermaid
graph TD
    C1["🧑 Cidadão<br/>portal web"] --> W["Portal PHP"]
    C2["📱 App do cidadão<br/>React Native"] -->|"REST + token"| API["API PHP"]
    F["📱 App do funcionário<br/>React Native"] -->|"REST + token"| API
    ADM["🏛️ Prefeitura<br/>administração"] --> W
    W <--> DB[("MySQL<br/>tabelas por serviço")]
    API <--> DB
    API <--> R[("Redis<br/>cache")]
    W --> M["Leaflet<br/>mapa"]
    W --> V["ViaCEP"]
```

### Decisões técnicas

- **Tabelas criadas pela interface:** a tela de campos dinâmicos gera `CREATE TABLE` e `ALTER TABLE` para cada serviço.
- **Uma API para os dois apps**, com login por token, upload de imagens e cache em Redis para dados que mudam pouco (serviços, secretarias, cores da prefeitura).
- **Identidade visual por prefeitura:** cores e dados vêm da API, então o mesmo app atende mais de uma cidade.
- **Log de auditoria** das ações de usuários e funcionários.

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Portal | PHP · MySQL · jQuery · Bootstrap · Chart.js · Leaflet |
| Apps | React Native · Expo · TypeScript · React Navigation · Axios |
| API | PHP · Redis |
| Integrações | ViaCEP · câmera e galeria (Expo Image Picker) |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>
