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

section c(127.0.0.1, 80)
c.encrypt(db.rfc1851, db.key.shared)
c.protocol(db.rfc2616)

data d("/home/user/file.tar.gz")
c.provide(d)

behaviour prompt:
    command cmd, args <- receive()
    if cmd = 'get':
        for f in args:
            d <- data(f)
            c.output(d)

c.provide(prompt)
```

```
load db

section c()
c.encrypt(db.rfc1851, db.key.shared)
c.protocol(db.rfc2616)
d = c.consume(127.0.0.1, 80)

cmd <- 'get /home/user/file.tar.gz /home/user/hide.tar.gz'
c.consume(127.0.0.1, 80, cmd)
```


Inspirações
-----------

  1. Ada
  1. Julia
  1. Go
  1. Plan9
  1. OpenCL