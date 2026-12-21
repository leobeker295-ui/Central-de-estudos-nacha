# Central de Estudos

Dashboard de estudos para concurso público (Prefeitura de Curitiba): cronograma importado da planilha, semanas, caderno de erros, revisões (lista e Kanban), desempenho, horas líquidas, biblioteca, mapas mentais, fechamentos semanais e lembretes.

Publicado em https://central-de-estudosnacha.vercel.app/

## Como funciona

- Tudo fica em um único arquivo, `index.html` (HTML, CSS e JavaScript, sem etapa de build).
- Os dados ficam no **Supabase**, com login: a tabela `docs` guarda os registros e o bucket privado `mapas` guarda as imagens dos mapas mentais. Cada login só acessa os próprios dados (RLS).
- A chave que aparece no código é a chave pública (publishable) do Supabase; quem protege os dados é o login.
- **Concursos:** cada concurso tem cronograma, semanas, erros, revisões, simulados, horas, fechamentos e lembretes próprios (campo `concurso` em cada registro; os registros sem esse campo são do primeiro concurso). Biblioteca, mapas mentais e configurações valem para todos. Um conteúdo que cai em vários concursos é um registro só: o campo `concursos` lista todos e `semanas` diz a semana dele em cada um; horas, erros e revisões ligados a ele contam em cada concurso até a data da prova, e uma vez só nas somas gerais. **Fechar concurso** lança o resultado da prova (campo `prova`) e deixa o concurso encerrado (`arquivadoEm`), em modo só leitura, com a opção de liberar a edição. Vários concursos podem ficar ativos ao mesmo tempo: a aba **Todos os concursos** mostra os ativos lado a lado, o seletor avisa de revisões vencidas nos outros, a aba **Semanas** mostra por padrão os conteúdos de todos os concursos em andamento (“Todos juntos”), as abas **Horas líquidas** e **Desempenho** têm a opção “Todos somados”, e as metas por dia e os intervalos de revisão podem ser de cada concurso (campo `metas` do concurso; sem ele vale o geral).
- Sem conexão com a nuvem, o dash funciona em modo local (só no navegador) e oferece enviar esses registros para a nuvem depois.

## Publicação

O projeto no Vercel está ligado a este repositório: cada alteração na branch `main` é publicada automaticamente.
