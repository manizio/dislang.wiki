Introduction
============

Linguagem destinada ao desenvolvimento de aplicações distribuídas e seguras, com possibilidade de expressão clara e sucinta dos seguintes conceitos:

  + Gerenciamento de Memória
  + Programação Distribuída
  + PF, IPFW, NFTables (syntax)

Típos primitivos
----------------

  1. seção (TCP)
  1. conexão (IP)
  1. canal (Enlace)

Operadores nativos
------------------

  1. encriptar

Exemplo
-------

```
load db

section c(80)
c.encrypt(db.rfc1851)
c.protocol(db.rfc2616)
c.start()
```


Inspirações
-----------

  1. Ada
  1. Julia
  1. Go
  1. Plan9
  1. OpenCL