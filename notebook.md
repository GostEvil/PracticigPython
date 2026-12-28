# Guia de Python: do básico ao avançado
 
## Índice
 
1. Começar
2. Variáveis e tipos
3. Operadores
4. Strings
5. Controlo de fluxo
6. Estruturas de dados
7. Funções
8. Módulos e ambientes virtuais
9. Ficheiros e erros
10. Programação orientada a objetos
11. Intermédio
12. Avançado
13. Concorrência
14. Bases de dados e web
15. Testes e boas práticas
16. Erros comuns
17. Roteiro e projetos
 
---
 
# Parte 1: Básico
 
## 1. Começar
 
```python
# Isto é um comentário
print("Olá, mundo!")
 
nome = input("Como te chamas? ")   # input devolve sempre uma string
print(f"Olá, {nome}!")
```
 
A indentação (4 espaços) define os blocos; não há chavetas.
 
## 2. Variáveis e tipos
 
 Mutável ou imutável é o valor (o objeto), não a variável, que é só um nome a apontar para ele mesmo.
 Mutável: Podes alterar o conteúdo do objeto sem criar um objeto novo  
 Imutável: Para mudar o objeto, tens de criar outro. Ou seja, para teres um valor diferente, crias outro objeto e fazes o nome apontar para ele.


| Tipo | Exemplo | Mutável |
|---|---|---|
| `int` | `42` | Não |
| `float` | `3.14` | Não |
| `bool` | `True`, `False` | Não |
| `str` | `"texto"` | Não |
| `NoneType` | `None` | Não |
| `list` | `[1, 2, 3]` | Sim |
| `tuple` | `(1, 2)` | Não |
| `set` | `{1, 2}` | Sim |
| `dict` | `{"a": 1}` | Sim |
 
```python
idade = 21
print(type(idade))      # <class 'int'>
 
# Conversões
int("10")
float("2.5")
str(99)
bool("")                # False: vazio, 0 e None são falsos
 
a, b = 1, 2             # atribuição múltipla
a, b = b, a             # trocar valores
```
 
## 3. Operadores
 
```python
7 / 2     # 3.5   divisão
7 // 2    # 3     divisão inteira
7 % 2     # 1     resto
2 ** 10   # 1024  potência
 
x = 5
0 < x < 10                  # comparações encadeadas
x > 0 and not x == 3        # lógicos: and, or, not
3 in [1, 2, 3]              # pertença
 
y = None
y is None                   # usar "is" para None; "==" compara valores
```
 
## 4. Strings
 
```python
s = "  Python é fixe  "
s.strip()               # remove espaços nas pontas
s.lower()
s.upper()
s.replace("fixe", "bom")
s.split()               # ['Python', 'é', 'fixe']
"-".join(["a", "b"])    # 'a-b'
 
t = "Python"
t[0]        # 'P'
t[-1]       # 'n'
t[1:4]      # 'yth'
t[::-1]     # 'nohtyP'
 
preco = 3.14159
f"{preco:.2f}"          # '3.14'
f"{42:05d}"             # '00042'
f"{preco=}"             # 'preco=3.14159' (útil para debug)
```
 
## 5. Controlo de fluxo
 
```python
nota = 15
 
if nota >= 18:
    print("Excelente")
elif nota >= 10:
    print("Aprovado")
else:
    print("Reprovado")
 
estado = "par" if nota % 2 == 0 else "ímpar"
 
for i in range(0, 10, 2):       # 0, 2, 4, 6, 8
    print(i)
 
for i, letra in enumerate("abc", start=1):
    print(i, letra)
 
for nome, idade in zip(["Ana", "Rui"], [20, 22]):
    print(nome, idade)
 
n = 3
while n > 0:
    n -= 1
 
# match (Python 3.10+)
comando = "sair"
match comando:
    case "ajuda":
        print("Comandos disponíveis")
    case "sair" | "exit":
        print("Adeus")
    case _:
        print("Desconhecido")
```
 
`break` sai do ciclo e `continue` passa à iteração seguinte.
 
## 6. Estruturas de dados
 
### Listas
 
```python
nums = [3, 1, 2]
nums.append(4)          # adiciona no fim
nums.insert(0, 9)       # adiciona numa posição
nums.remove(9)          # remove pelo valor
ultimo = nums.pop()     # remove e devolve o último
nums.sort()             # ordena a própria lista
novos = sorted(nums, reverse=True)   # cria uma nova
```
 
### Tuplos
 
```python
ponto = (10, 20)
x, y = ponto
primeiro, *resto = [1, 2, 3, 4]
```
 
### Conjuntos
 
```python
a = {1, 2, 3}
b = {3, 4}
a | b    # união
a & b    # interseção
a - b    # diferença
```
 
### Dicionários
 
```python
pessoa = {"nome": "Ana", "pais": "Portugal"}
pessoa["idade"] = 21            # adicionar ou alterar
pessoa.get("cidade", "n/d")     # sem KeyError
pessoa.pop("pais")
 
for chave, valor in pessoa.items():
    print(chave, valor)
 
junto = {"a": 1} | {"b": 2}     # Python 3.9+
```
 
### Compreensões
 
```python
quadrados = [n**2 for n in range(10)]
pares = [n for n in range(20) if n % 2 == 0]
tamanhos = {p: len(p) for p in ["ola", "python"]}
unicos = {letra for letra in "banana"}
```
 
## 7. Funções
 
```python
def saudar(nome, saudacao="Olá"):
    """Devolve uma saudação."""
    return f"{saudacao}, {nome}!"
 
saudar("Ana")
saudar(nome="Rui", saudacao="Bom dia")
 
def total(*args, **kwargs):
    print(args)       # tuplo com argumentos posicionais
    print(kwargs)     # dicionário com argumentos nomeados
 
total(1, 2, moeda="EUR")
 
dobro = lambda x: x * 2
sorted(["bbb", "a", "cc"], key=len)
```
 
Âmbito das variáveis (regra LEGB): Local, Enclosing, Global, Built-in.
 
## 8. Módulos e ambientes virtuais
 
```python
import math
from datetime import datetime
from pathlib import Path
 
math.sqrt(16)
datetime.now()
 
if __name__ == "__main__":
    print("Só corre quando o ficheiro é executado diretamente")
```
 
```bash
python -m venv .venv
source .venv/bin/activate        # Linux e macOS
.venv\Scripts\activate           # Windows
pip install requests
pip freeze > requirements.txt
pip install -r requirements.txt
```
 
Módulos úteis da biblioteca padrão: `pathlib`, `json`, `csv`, `datetime`, `collections`, `itertools`, `functools`, `re`, `logging`, `argparse`, `subprocess`, `sqlite3`.
 
---
 
# Parte 2: Intermédio
 
## 9. Ficheiros e erros
 
```python
import json
from pathlib import Path
 
with open("notas.txt", "w", encoding="utf-8") as f:
    f.write("linha 1\n")
 
with open("notas.txt", encoding="utf-8") as f:
    for linha in f:
        print(linha.strip())
 
Path("dados.json").write_text(json.dumps({"a": 1}), encoding="utf-8")
dados = json.loads(Path("dados.json").read_text(encoding="utf-8"))
```
 
```python
try:
    valor = int(input("Número: "))
except ValueError as erro:
    print(f"Entrada inválida: {erro}")
else:
    print("Correu bem")
finally:
    print("Corre sempre")
 
class SaldoInsuficiente(Exception):
    pass
 
def levantar(saldo, quantia):
    if quantia > saldo:
        raise SaldoInsuficiente("Não há saldo suficiente")
    return saldo - quantia
```
 
## 10. Programação orientada a objetos
 
```python
class Animal:
    especie = "desconhecida"            # atributo de classe
 
    def __init__(self, nome):
        self.nome = nome                # atributo de instância
 
    def falar(self):
        raise NotImplementedError
 
    def __repr__(self):
        return f"{type(self).__name__}({self.nome!r})"
 
class Cao(Animal):
    def falar(self):
        return "Au!"
 
class Conta:
    def __init__(self, saldo=0):
        self._saldo = saldo             # "_" indica uso interno
 
    @property
    def saldo(self):
        return self._saldo
 
    @classmethod
    def vazia(cls):
        return cls(0)
 
    @staticmethod
    def valida(quantia):
        return quantia > 0
```
 
### Dataclasses
 
```python
from dataclasses import dataclass, field
 
@dataclass
class Aluno:
    nome: str
    numero: int
    notas: list[float] = field(default_factory=list)
 
    @property
    def media(self) -> float:
        return sum(self.notas) / len(self.notas) if self.notas else 0.0
```
 
### Métodos especiais
 
| Método | Usado em |
|---|---|
| `__init__` | criação do objeto |
| `__str__`, `__repr__` | `print`, debug |
| `__len__` | `len(obj)` |
| `__eq__`, `__lt__` | `==`, `<` |
| `__getitem__` | `obj[chave]` |
| `__iter__` | `for x in obj` |
| `__enter__`, `__exit__` | `with obj` |
 
## 11. Intermédio
 
```python
from collections import Counter, defaultdict, deque
from itertools import chain, combinations, groupby
 
Counter("banana").most_common(2)     # [('a', 3), ('n', 2)]
 
grupos = defaultdict(list)
grupos["pares"].append(2)
 
fila = deque([1, 2, 3])
fila.popleft()                       # O(1)
 
list(chain([1, 2], [3]))             # [1, 2, 3]
list(combinations("abc", 2))
 
# groupby exige dados já ordenados pela chave
palavras = sorted(["ana", "bia", "alex"], key=lambda p: p[0])
for letra, grupo in groupby(palavras, key=lambda p: p[0]):
    print(letra, list(grupo))
```
 
```python
import re
 
m = re.search(r"a(\d{5})", "aluno a12345")
if m:
    print(m.group(1))                # 12345
 
re.findall(r"\d+", "3 gatos, 12 cães")   # ['3', '12']
```
 
---
 
# Parte 3: Avançado
 
## 12. Avançado
 
### Iteradores e geradores
 
```python
def contar(ate):
    n = 1
    while n <= ate:
        yield n          # pausa e devolve um valor de cada vez
        n += 1
 
for x in contar(3):
    print(x)
 
soma = sum(n**2 for n in range(1_000_000))   # gasta pouca memória
```
 
### Decoradores
 
```python
import time
from functools import wraps, lru_cache
 
def cronometrar(func):
    @wraps(func)
    def envolvida(*args, **kwargs):
        inicio = time.perf_counter()
        resultado = func(*args, **kwargs)
        print(f"{func.__name__}: {time.perf_counter() - inicio:.4f}s")
        return resultado
    return envolvida
 
@cronometrar
def trabalho():
    return sum(range(1_000_000))
 
@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```
 
### Gestores de contexto
 
```python
from contextlib import contextmanager
 
@contextmanager
def secao(nome):
    print(f"início {nome}")
    try:
        yield
    finally:
        print(f"fim {nome}")
 
with secao("teste"):
    print("dentro")
```
 
### Type hints
 
```python
from typing import Protocol, TypedDict
 
def procurar(ids: list[int], alvo: int) -> int | None:
    return ids.index(alvo) if alvo in ids else None
 
class Pessoa(TypedDict):
    nome: str
    pais: str
 
class Falante(Protocol):
    def falar(self) -> str: ...
 
def ouvir(x: Falante) -> None:
    print(x.falar())
```
 
Os type hints não são verificados em execução; usa `mypy` ou `pyright`.
 
### Como o Python funciona por dentro
 
- Tudo é um objeto, e as variáveis são nomes que apontam para objetos.
- O CPython gere a memória com contagem de referências e um garbage collector para ciclos.
- O GIL faz com que, na versão normal, só uma thread execute código Python de cada vez. A partir do 3.13 existe uma versão opcional sem GIL.
- `copy.copy` faz uma cópia superficial; `copy.deepcopy` copia também os objetos interiores.
 
### Desempenho
 
| Operação | list | dict / set |
|---|---|---|
| Procurar um elemento | O(n) | O(1) em média |
| Acrescentar | O(1) amortizado | O(1) em média |
| Inserir ou remover no início | O(n) | não se aplica |
 
```bash
python -m cProfile -s cumtime ficheiro.py
python -m timeit "sum(range(1000))"
```
 
## 13. Concorrência
 
| Situação | Ferramenta |
|---|---|
| Muitas esperas de rede, com bibliotecas async | `asyncio` |
| Esperas de rede ou disco, com bibliotecas normais | `ThreadPoolExecutor` |
| Cálculo pesado | `ProcessPoolExecutor` |
 
```python
import asyncio
 
async def tarefa(nome, segundos):
    await asyncio.sleep(segundos)
    return nome
 
async def main():
    resultados = await asyncio.gather(tarefa("a", 1), tarefa("b", 1))
    print(resultados)        # demora cerca de 1s, não 2s
 
asyncio.run(main())
```
 
```python
from concurrent.futures import ProcessPoolExecutor
 
def quadrado(n):
    return n * n
 
if __name__ == "__main__":
    with ProcessPoolExecutor() as ex:
        print(list(ex.map(quadrado, range(10))))
```
 
## 14. Bases de dados e web
 
```python
import sqlite3
 
con = sqlite3.connect("escola.db")
with con:                    # faz commit, ou rollback se houver erro
    con.execute("CREATE TABLE IF NOT EXISTS aluno (id INTEGER PRIMARY KEY, nome TEXT)")
    con.execute("INSERT INTO aluno (nome) VALUES (?)", ("Ana",))
 
for linha in con.execute("SELECT * FROM aluno"):
    print(linha)
con.close()
```
 
Usa sempre parâmetros (`?`) e nunca f-strings em SQL, para evitar SQL injection.
 
```python
# pip install requests
import requests
 
r = requests.get("https://api.github.com", timeout=10)
r.raise_for_status()
print(r.json())
```
 
```python
# pip install "fastapi[standard]"
# correr com: fastapi dev main.py
from fastapi import FastAPI
 
app = FastAPI()
 
@app.get("/alunos/{aluno_id}")
def ler_aluno(aluno_id: int):
    return {"id": aluno_id}
```
 
## 15. Testes e boas práticas
 
```python
# test_soma.py  (correr com: pytest)
import pytest
 
def soma(a, b):
    return a + b
 
@pytest.mark.parametrize("a, b, esperado", [(1, 2, 3), (-1, 1, 0)])
def test_soma(a, b, esperado):
    assert soma(a, b) == esperado
```
 
```python
import logging
 
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger(__name__)
log.info("Aplicação iniciada")
```
 
- Segue o PEP 8: `snake_case` para funções e variáveis, `PascalCase` para classes.
- Usa `ruff` para lint e formatação.
- Mantém as funções curtas e com nomes claros.
- Guarda segredos em variáveis de ambiente, nunca no código.
- Usa um ambiente virtual por projeto.
 
## 16. Erros comuns
 
```python
# Errado: a lista por omissão é partilhada entre chamadas
def juntar(x, lista=[]):
    lista.append(x)
    return lista
 
# Certo
def juntar(x, lista=None):
    if lista is None:
        lista = []
    lista.append(x)
    return lista
```
 
```python
# Errado: [[0] * 3] * 3 repete a mesma lista 3 vezes
grelha = [[0] * 3 for _ in range(3)]     # certo
 
0.1 + 0.2 == 0.3                          # False
import math
math.isclose(0.1 + 0.2, 0.3)              # True
```
 
- Não uses `except:` sem indicar a exceção.
- Não alteres uma lista enquanto a percorres.
- Não dês a ficheiros o nome de módulos (`random.py`, `json.py`).
 
## 17. Roteiro e projetos
 
| Nível | Temas | Projeto para praticar |
|---|---|---|
| Básico | secções 1 a 8 | lista de tarefas na consola |
| Intermédio | secções 9 a 11 | gestor de despesas com JSON ou SQLite |
| Avançado | secções 12 a 16 | API com FastAPI, base de dados e testes |
 
Documentação oficial: https://docs.python.org/3/
 