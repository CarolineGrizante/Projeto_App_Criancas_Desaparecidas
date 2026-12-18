<h1 align="center"> Aplicativo de Apoio ao Registro e à Localização de Crianças Desaparecidas (Protótipo) </h1>

<p align="center">
  <strong>Protótipo acadêmico</strong> de uma aplicação mobile voltada ao apoio na busca imediata por crianças desaparecidas, com simulador interativo de smartphone desenvolvido em HTML5, CSS3 e JavaScript puro.
</p>

<p align="center">
  <a href="README.md">🇺🇸 Read in English</a>
</p>

> ⚠️ **STATUS DO PROJETO: PROTÓTIPO / SIMULAÇÃO ACADÊMICA**  
> Este repositório contém **exclusivamente um protótipo demonstrativo de interface**. Os dados apresentados são **fictícios**, não há back-end ou banco de dados real, e **nenhum registro real deve ser criado ou compartilhado** por meio desta versão.

---

## Integrantes do grupo

- **Caroline da Silva Grizante** — RA: 114105
- **Emilly Emanuelly R. dos Santos** — RA: 114095
- **Marcela Lovatto** — RA: 113626

---

## Sobre o projeto

A proposta do aplicativo é aproximar familiares, cidadãos colaboradores e instituições em uma rede de informação responsável. A interface prioriza a comunicação rápida de emergências, a validação por Boletim de Ocorrência e o encaminhamento de pistas aos canais oficiais.

O protótipo utiliza um **simulador de smartphone centralizado na página**, permitindo que o professor ou avaliador navegue pelas telas diretamente no navegador sem precisar instalar um aplicativo mobile.

---

## Objetivos

- Demonstrar o fluxo de um aplicativo de busca imediata.
- Organizar as informações de crianças desaparecidas em cards de fácil leitura.
- Destacar os canais oficiais de emergência, como **190** e **181**.
- Mostrar a importância da validação por Boletim de Ocorrência.
- Simular o uso de recursos nativos, como GPS, câmera e sensores.
- Apresentar uma interface mobile com navegação simples e visual consistente.

---

## Funcionalidades demonstradas

### 1. Home e emergência
- Alerta de emergência com orientação para não esperar 24 horas.
- Acesso rápido para ligação ao **190**.
- Acesso ao canal de pistas **181**.
- Atalho para registrar um novo caso.
- Atalho para buscar crianças desaparecidas.
- Lista de alertas ativos da região.

### 2. Login e autenticação *(Simulado)*
- Entrada por e-mail ou CPF.
- Campo de senha e opção para lembrar o dispositivo.
- Aceite dos termos de uso e política de privacidade.
- Acesso à tela de criação de conta.

### 3. Criação de conta *(Simulado)*
- Nome completo, CPF, telefone e aceite dos termos de uso.
- Tipo de vínculo com a plataforma:
  - Familiar
  - Cidadão colaborador
  - Representante institucional

### 4. Registro de desaparecimento
Dividido em etapas didáticas:
- Dados básicos da criança e idade.
- Último local visto.
- Características físicas e roupas usadas.
- Número do Boletim de Ocorrência e delegacia responsável.
- Simulação de marcação por GPS e adição de foto.
- Autorização de uso da imagem.

### 5. Lista de casos
Permite consultar casos simulados por nome, cidade, bairro ou número do Boletim de Ocorrência. Cada registro apresenta:
- Iniciais da criança, nome e idade.
- Cidade, bairro e horário/data do desaparecimento.
- Indicador de B.O. validado.
- Detalhes completos do caso.

### 6. Detalhes do caso
Abre um painel com:
- Nome, idade, local aproximado e data do desaparecimento.
- Número do B.O. e características informadas.
- Última localização conhecida.
- Botão para encaminhar uma pista e botão para ligar para o Disque-Denúncia **181**.

### 7. Perfil do usuário *(Simulado)*
- Dados do usuário, e-mail, telefone e quantidade de B.O.s cadastrados.
- Permissões simuladas de localização, câmera e notificações.
- Encerramento da sessão.

### 8. Laboratório de sensores *(Simulado)*
- Acelerômetro simulado com eixos X, Y e Z.
- Valores atualizados em tempo real via JavaScript.
- Gráfico de movimento em HTML Canvas.
- Botão para pausar a leitura e explicação didática sobre os sensores.

---

## Interface visual

- Simulador de celular centralizado com moldura e Dynamic Island simulada.
- Tema escuro em azul-marinho com **vermelho** para emergências e elementos perolados em bege claro.
- Cards com efeito glassmorphism e navegação inferior estilo mobile.
- Alternância entre tema escuro/claro e layout responsivo.

---

## Tecnologias utilizadas

- **Estrutura e Estilo:** HTML5, CSS3 (Grid e Flexbox)
- **Lógica:** JavaScript puro
- **Gráficos:** HTML Canvas (para o gráfico dos sensores)
- **Tipografia:** Google Fonts
- **Versionamento:** Git e GitHub

> *Não é necessário utilizar React, Vue, Angular, Node.js ou banco de dados para executar esta versão do protótipo.*

---

## Estrutura do projeto

```text
criancas-desaparecidas/
│
├── index.html          # Estrutura principal, simulador, seletor de telas e navegação inferior
├── README.md           # Documentação (Inglês)
├── README.pt-BR.md     # Documentação (Português)
├── LEIA-ME.txt         # Instruções rápidas locais
│
├── css/
│   └── styles.css      # Cores, temas, glassmorphism, animações e responsividade
│
└── js/
    └── app.js          # Troca de telas, login/cadastro simulados, filtros, tema e gráfico de sensores
```

---

## Limitações atuais (Escopo de Protótipo)

Por se tratar de um protótipo de interface:
- Não possui banco de dados nem autenticação real.
- Não envia registros para autoridades nem valida B.O.s em sistemas oficiais.
- Não acessa GPS real, câmera real ou notificações push.
- O gráfico de sensores utiliza valores simulados em JavaScript.
- Os links 190 e 181 dependem do dispositivo e do navegador utilizados.

---

## Possíveis melhorias futuras

- Criar uma API para armazenar os casos.
- Adicionar autenticação com níveis de acesso e painel para instituições autorizadas.
- Integrar mapa real, câmera/upload de imagens e sensores nativos mobile.
- Implementar criptografia, histórico de alterações, notificações push e testes automatizados.
- Adicionar suporte a leitores de tela e recursos avançados de acessibilidade.

---

## Segurança e privacidade

Uma aplicação real para desaparecimento de crianças deve tratar dados pessoais e imagens de menores com extremo cuidado. Antes de uma implementação real, seria necessário considerar:
- Lei Geral de Proteção de Dados — **LGPD**.
- Controle de acesso por perfil, registro de auditoria e consentimento dos responsáveis.
- Criptografia dos dados e armazenamento seguro de imagens.
- Validação com autoridades competentes e proteção contra trotes/denúncias falsas.
- Política de retenção/exclusão de dados e não exposição de localização exata publicamente.

---

## 📄 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](LICENSE) para fins educacionais, apresentações e estudos. Caso seja utilizado como base para uma aplicação real, recomenda-se revisar completamente a arquitetura, a segurança, a privacidade e os requisitos legais antes da publicação.
