# Clone do TabNews

Projeto de estudo do [Curso.dev](https://curso.dev), inspirado no [TabNews](https://www.tabnews.com.br/). O repositório reúne uma aplicação Next.js, uma rota de status da API, migrações de banco e testes de integração.

## Desenvolvimento local

Requer Node.js na versão indicada em [`.nvmrc`](.nvmrc) e Docker com Compose. Se você usa NVM, instale a versão do projeto com `nvm install`.

```bash
npm ci
npm run dev
```

Abra [localhost:3000](http://localhost:3000). O comando inicia o PostgreSQL, aguarda a conexão, aplica as migrações e sobe o servidor Next.js.

| Comando ou rota | Finalidade |
| --- | --- |
| `GET /api/v1/status` | Consultar o estado da aplicação e do PostgreSQL |
| `npm test` | Rodar os testes com Jest |
| `npm run lint:check` | Conferir a formatação com Prettier |
| `npm run service:down` | Encerrar os serviços do Docker Compose |

## Créditos

O [Curso.dev](https://curso.dev) orienta o desenvolvimento do exercício. O [TabNews](https://github.com/filipedeschamps/tabnews.com.br) é o projeto de referência.

## Licença

As contribuições originais de Miguel Angelo neste repositório estão sob a [licença MIT](LICENSE). O material do Curso.dev, a marca TabNews e o código de terceiros seguem seus respectivos termos.
