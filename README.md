# Buscador de Países (TypeScript + DOM)

Aplicação em TypeScript puro que consulta a API REST Countries e exibe nome, capital, população e bandeira de um país. UI com tema escuro e efeito de glassmorphism.

## Requisitos do projeto
- `src/` com código TypeScript
- `dist/` com JavaScript transpilado pelo `tsc`
- `tsconfig.json` configurado com `rootDir: src` e `outDir: dist`

## Instalação
```bash
npm install
```

## Desenvolvimento
- Compilar uma vez:
```bash
npm run build
```
- Assistir alterações (watch):
```bash
npm run dev
```

Em seguida, abra `index.html` no navegador (recomendado usar um servidor estático local para evitar restrições do navegador).

Sugestões de servidores estáticos (opcional):
- Usando Node (npx):
```bash
npx http-server -c-1 -p 8080
# depois acesse http://localhost:8080
```
- Usando Python 3:
```bash
python3 -m http.server 8080
# depois acesse http://localhost:8080
```

## Como usar
1. Digite o nome de um país (ex.: Brazil, Portugal, Japan)
2. Pressione Enter ou clique no botão de busca
3. Veja as informações renderizadas no card abaixo

## Tecnologias
- TypeScript (DOM + Fetch API)
- REST Countries v3
- CSS moderno (tema escuro + glassmorphism)

## Estrutura
```
./
├─ index.html            # UI principal
├─ styles.css            # Estilos (dark + glassmorphism)
├─ src/
│  └─ index.ts           # Lógica da aplicação
├─ dist/
│  └─ index.js           # Saída compilada pelo tsc (gerado)
├─ tsconfig.json         # Configuração do TypeScript
└─ package.json          # Scripts e dependências de dev
```

## Notas
- Tratamento de erros incluído: mensagens amigáveis quando o país não é encontrado ou ocorre falha na requisição.
- Tipos/Interfaces: `Country`, `CountryName`, `CountryFlags` definem a tipagem mínima usada pela UI.
