# 🍽️ efood

Frontend de uma plataforma de delivery de comida: o utilizador escolhe um restaurante, adiciona pratos ao carrinho e conclui a encomenda com morada de entrega e pagamento, tudo integrado com uma API REST.

🔗 **Demo:** [efood-hs.vercel.app](https://efood-hs.vercel.app)

![Página inicial do efood](screenshots/home.png)

---

## 📸 Ecrãs

| Restaurante e menu | Detalhe do prato |
|---|---|
| ![Página do restaurante](screenshots/restaurante.png) | ![Modal do prato](screenshots/modal-prato.png) |

| Carrinho | Checkout — entrega |
|---|---|
| ![Carrinho lateral](screenshots/carrinho.png) | ![Formulário de entrega](screenshots/checkout-entrega.png) |

## ✨ Funcionalidades

- Listagem de restaurantes obtida a partir de uma API REST
- Página de cada restaurante com o respetivo menu de pratos
- Modal com os detalhes do prato e botão para adicionar ao carrinho
- Carrinho lateral: adicionar e remover pratos, com cálculo do total
- Checkout em duas etapas (morada de entrega → pagamento)
- Validação dos formulários com Formik + Yup e máscaras nos campos (código postal, cartão)
- Envio da encomenda para a API e ecrã de confirmação com o número do pedido
- Loaders durante o carregamento dos dados
- Layout responsivo

## 🛠️ Tecnologias

| Área | Tecnologia |
|---|---|
| Base | React 18 + TypeScript |
| Estado global | Redux Toolkit |
| Pedidos à API | RTK Query |
| Rotas | React Router |
| Formulários | Formik + Yup, react-input-mask |
| Estilos | Styled Components |
| Deploy | Vercel |

## 📁 Estrutura

```
src/
├── Components/   # Componentes reutilizáveis (Header, Cart, Checkout, Payment, Modal…)
├── pages/        # Home e RestaurantPage
├── services/     # Configuração da API com RTK Query
├── store/        # Store Redux e slice do carrinho
├── utils/        # Funções auxiliares (ex.: cálculo do total)
└── routes.tsx    # Definição das rotas
```

## 🔌 API

Os dados vêm da API `https://api-ebac.vercel.app/api/efood`:

| Método | Endpoint | Utilização |
|---|---|---|
| GET | `/restaurantes` | Lista de restaurantes |
| GET | `/restaurantes/:id` | Restaurante e respetivo menu |
| POST | `/checkout` | Envio da encomenda |

## ▶️ Como executar

```bash
git clone https://github.com/hannasampaio/efood.git
cd efood
npm install
npm start
```

A aplicação abre em `http://localhost:3000`.

## 📚 Contexto

Projeto desenvolvido no âmbito da formação **Full Stack Java da EBAC**.

---

Desenvolvido por **Hanna Sampaio** · [LinkedIn](https://www.linkedin.com/in/hannasampaio7/) · [GitHub](https://github.com/hannasampaio)
