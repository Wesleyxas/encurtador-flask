# Encurtador de URLs com Observabilidade

Este projeto implementa um serviço de encurtamento de URLs usando Flask, com instrumentação para observabilidade usando Prometheus e Grafana.

## 📋 Estrutura do Projeto

- `app.py`: Aplicação Flask com endpoints para encurtar URLs e redirecionamento
- `requirements.txt`: Dependências do projeto
- `prometheus.yml`: Configuração do Prometheus
- `docker-compose.yml`: Configuração do ambiente de monitoramento

## 🚀 Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/Wesleyxas/encurtador-flask.git
   cd encurtador-flask
   ```

2. Crie um ambiente virtual (recomendado):
   ```bash
   python -m venv venv
   ```

3. Ative o ambiente virtual:
   - Windows: `venv\Scripts\activate`
   - Linux/macOS: `source venv/bin/activate`

4. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

## ▶️ Executando a Aplicação

Inicie a aplicação Flask:
```bash
flask run --host=0.0.0.0 --port=5000
```

Ou diretamente:
```bash
python app.py
```

## 🧪 Testando a API

### Criar um link curto:
```bash
curl -X POST http://localhost:5000/encurtar -H "Content-Type: application/json" -d '{"url_longa": "https://www.google.com"}'
```

### Acessar métricas:
Acesse `http://localhost:5000/metrics` para ver todas as métricas expostas.

### Listar todos os links:
```bash
curl http://localhost:5000/api/links
```

## 📊 Configurando o Ambiente de Monitoramento

1. Inicie o ambiente de monitoramento (com a aplicação Flask rodando):
   ```bash
   docker-compose up -d
   ```

2. Acesse o Prometheus:
   - URL: `http://localhost:9090`
   - Verifique em "Status" > "Targets" se o job `Flask-url-shortener` está com status "UP"

3. Acesse o Grafana:
   - URL: `http://localhost:3000`
   - Login padrão: `admin` / `admin`

## 🔧 Configurando o Grafana

1. **Configurar Fonte de Dados:**
   - Acesse "Data sources" no menu (ícone de engrenagem)
   - Adicione uma nova fonte Prometheus
   - URL: `http://prometheus:9090`
   - Clique em "Save & test"

2. **Criar Dashboard:**
   - Crie um novo dashboard e adicione visualizações
   - Métricas sugeridas:
     - `links_criados_total` - Total de links criados
     - `rate(redirecionamentos_total[1m]) * 60` - Redirecionamentos por minuto
     - `rate(flask_http_requests_total[1m])` - Requisições por segundo
     - `histogram_quantile(0.95, sum(rate(flask_http_requests_latency_seconds_bucket[1m])) by (le))` - Latência P95
     - `rate(flask_http_requests_total{status="404"}[1m])` - Erros 404 por minuto

## 📡 Endpoints da API

- `POST /encurtar`: Cria um novo link curto
- `GET /<codigo_curto>`: Redireciona para a URL longa
- `GET /api/links`: Lista todos os links armazenados
- `GET /metrics`: Endpoint de métricas do Prometheus (automático)

## 📈 Métricas Expostas

### Métricas Customizadas:
- `links_criados_total`: Contador total de links encurtados criados
- `redirecionamentos_total`: Contador total de redirecionamentos realizados

### Métricas Automáticas (prometheus-flask-exporter):
- `flask_http_requests_total`: Total de requisições HTTP
- `flask_http_requests_latency_seconds`: Latência das requisições
- E outras métricas padrão do Flask

## 🛠️ Tecnologias Utilizadas

- **Flask**: Framework web Python
- **Prometheus**: Sistema de monitoramento e alertas
- **Grafana**: Plataforma de visualização e análise
- **Docker Compose**: Orquestração de containers
- **prometheus-flask-exporter**: Biblioteca para expor métricas do Flask

## 📝 Licença

Este projeto é parte de uma atividade prática sobre observabilidade em APIs Python/Flask.

