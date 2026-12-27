<a href="https://guilhermesalles.github.io/"><img src="capa.svg" width="100%" alt="Guilherme Baltazar, desenvolvedor backend Java. Maquete de um backend que se monta peça por peça, da tela ao banco de dados."></a>

Respondo por sistemas do Governo de Goiás, da arquitetura à produção. Gosto de assumir o problema inteiro, ajudar o time e responder pelo resultado.

**[Portfólio](https://guilhermesalles.github.io/)** · [Portfolio in English](https://guilhermesalles.github.io/?lang=en) · [LinkedIn](https://www.linkedin.com/in/guilhermebaltazar-v/) · [WhatsApp](https://wa.me/5519983223688) · [E-mail](mailto:guibaltazarvs@hotmail.com)

## Sobre mim

Programo em Java desde 2019 e comecei na área como estagiário, em Campinas. Passei por suporte e análise de sistemas, onde desenvolvi sozinho o controle de patrimônio e o ponto eletrônico da FUMEC e orientei estagiários. Em cinco anos cheguei a responsável técnico. Sou formado em Ciência da Computação pela UNIP.

Em 2019 cheguei ao 10º lugar do ranking do Capture the Flag, site da Hacker Security em que o desafio é achar a falha de um sistema. É a base do cuidado que tenho hoje com vazamento de dados.

Participo das reuniões com o cliente, procuro entender o que atrapalha o dia dele e explico sem complicar. Quando vejo que um requisito pode melhorar, eu falo antes de virar código.

## Meu trabalho hoje

Pela Cast Group, presto serviço para a Superintendência de Tecnologia de Goiás, atendendo a Secretaria da Economia.

- **Conversão de Renda:** sou o responsável, e é no que trabalho agora. Lá resolvi um problema de N+1 que pesava no desempenho com grande volume de dados.
- **CPP, Controle de Protesto por PAT:** reúne os autos já inscritos em dívida ativa, gera os lotes e envia para os cartórios, que fazem a cobrança. Sou o responsável técnico. Refiz uma rotina que processa mais de 100 mil autos por dia: ela levava 7 horas e passou a levar 2h40.
- **DIVAT, dívida ativa:** participei do painel de seleção e fiz a tela de inscrição manual.
- **Modernização:** levo dados do Adabas para o Oracle, com rotinas agendadas em Java Batch.

## Como eu evito o N+1

É como ir ao mercado uma vez para cada item da lista, em vez de trazer tudo em uma viagem só. Uma consulta traz os pedidos e, depois, cada pedido dispara mais uma para buscar o cliente.

**Com N+1:** 1.000 pedidos, até 1.001 consultas.

```java
List<Pedido> pedidos = dao.buscarPorLote(lote);

for (Pedido p : pedidos) {
    enviar(p, p.getCliente().getNome()); // mais 1 consulta para cada cliente
}
```

**Sem N+1:** 1.000 pedidos, 1 consulta.

```java
public List<Pedido> buscarPorLote(Long lote) {
    return em.createQuery("""
            select p from Pedido p
            join fetch p.cliente
            where p.lote.id = :lote
            """, Pedido.class)
        .setParameter("lote", lote)
        .getResultList();
}
```

<details>
<summary><b>Como descubro, e onde tomo cuidado</b></summary>

- **Como descubro:** ligo o log de SQL e conto as consultas. Se o número cresce junto com a lista, é N+1.
- **Quando uso DTO:** se preciso só de algumas colunas para leitura, trago apenas elas.
- **Com paginação:** join fetch em uma lista pode trazer tudo para a memória. Aí busco primeiro os ids da página e depois os dados.
- **Na gravação:** o writer do Java Batch grava o bloco inteiro junto, e não de um em um.

</details>

A explicação completa, com o writer, está no [portfólio](https://guilhermesalles.github.io/#n1).

## Projetos

| Projeto | O que é | Feito com |
| --- | --- | --- |
| [Microsserviços com Kafka](https://github.com/GuilhermeSalles/MS-Pratice) | Vendas e estoque que só conversam por eventos. Projeto de estudo que fiz com IA | Java, Spring Boot, Kafka, Docker |
| [E-commerce em Java](https://github.com/GuilhermeSalles/Java-Ecommerce) | Loja com catálogo, checkout e painel de gestão | Java, Spring Boot, PostgreSQL, Docker |
| [DSList](https://github.com/GuilhermeSalles/DSList) | Listas de jogos que você reordena arrastando, com [tela em React](https://github.com/GuilhermeSalles/DS-List-Front) | Java, Spring Boot, PostgreSQL, React |
| [Folha de pagamento](https://github.com/GuilhermeSalles/MS-JAVA) | Quatro serviços com descoberta, gateway, balanceamento e plano B para falhas | Java, Spring Cloud |
| [Agenda de lives](https://github.com/GuilhermeSalles/Agenda-de-Lives) | API REST para agendar e consultar transmissões por data | Java, Spring Boot, PostgreSQL |
| [Cookieland](https://cookieland.uk/) | Site, pedidos e painel de uma loja de cookies na Irlanda do Norte | PHP, MySQL, JavaScript |
| [Bewear](https://bewear-bootcamp-indol.vercel.app/) | Loja de roupas feita em bootcamp, do login ao checkout | Next.js, TypeScript, Drizzle |

## Tecnologias

| | |
| --- | --- |
| **No trabalho** | Java, Spring, Java Batch, Hibernate, JBoss, WebLogic, Oracle, Adabas, GitLab CI/CD, Kibana, testes unitários |
| **Em projetos e estudos** | Spring Boot, Spring Batch, Spring Cloud, PostgreSQL, Apache Kafka, Docker, Kubernetes, Node.js, Prisma, PHP, Laravel |
| **Na tela** | React, Next.js, TypeScript, Tailwind CSS |

Uso IA generativa com cuidado: eu defino a arquitetura, e todo código passa por revisão humana e testes.

## No LinkedIn, escrevi sobre

- [Otimização com Spring Batch](https://www.linkedin.com/feed/update/urn:li:activity:7420208988769882114/)
- [E-commerce em Java](https://www.linkedin.com/feed/update/urn:li:activity:7433136665193463809/)
- [DSList, da API à tela](https://www.linkedin.com/feed/update/urn:li:activity:7266118302643408897/)
- [Agenda de lives](https://www.linkedin.com/feed/update/urn:li:activity:7267951969430876160/)

## Minhas contribuições

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GuilhermeSalles/GuilhermeSalles/output/cobrinha-escura.svg">
  <img src="https://raw.githubusercontent.com/GuilhermeSalles/GuilhermeSalles/output/cobrinha-clara.svg" width="100%" alt="Cobrinha percorrendo o gráfico das minhas contribuições no GitHub">
</picture>

---

Precisa de alguém para assumir o seu backend? [Me chame no WhatsApp](https://wa.me/5519983223688) ou [mande um e-mail](mailto:guibaltazarvs@hotmail.com).
