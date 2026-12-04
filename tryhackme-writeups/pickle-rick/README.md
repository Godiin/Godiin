# 🥒 Pickle Rick - TryHackMe Write-up

Este repositório contém a documentação completa (write-up) da máquina **Pickle Rick** da plataforma TryHackMe. O objetivo do desafio é explorar um servidor web vulnerável para encontrar **3 ingredientes secretos** necessários para transformar o Rick de volta em humano.

## 📋 Informações da Máquina

* **Plataforma:** TryHackMe

* **Nome:** Pickle Rick

* **Dificuldade:** Fácil (Easy)

* **Sistema Operacional:** Linux (Ubuntu)

* **IP Alvo:** `10.65.163.102`

## 🌐 1. Reconhecimento e Enumeração Web

Iniciamos a análise acessando a aplicação web principal em `http://10.65.163.102/`.

> 💡 **Nota de Ferramenta (`theHarvester`):** Em cenários externos com domínios públicos, ferramentas de OSINT como o `theHarvester -d exemplo.com -b all` são muito úteis para coletar e-mails, subdomínios e hosts. Como aqui lidamos com um IP interno isolado de laboratório (`10.65.163.102`), focamos diretamente na enumeração web.

### 1.1. Inspeção do Código-Fonte e Diretórios

Durante a navegação e enumeração de diretórios e arquivos expostos na aplicação web, mapeamos os seguintes endpoints:

* `http://10.65.163.102/` *(Página inicial — contém um comentário HTML revelando o nome de usuário)*

* `http://10.65.163.102/robots.txt` *(Revela uma string isolada que serve como senha)*

* `http://10.65.163.102/login.php` *(Painel de autenticação)*

* `http://10.65.163.102/assets/` *(Diretório de recursos estáticos)*

* `http://10.65.163.102/Sup3rS3cretPickl3Ingred.txt` *(Arquivo contendo o primeiro ingrediente)*

* `http://10.65.163.102/clue.txt` *(Dica para encontrar os próximos ingredientes)*

### 1.2. Credenciais Coletadas

Combinando as descobertas do código-fonte da página inicial e do arquivo `robots.txt`:

* **Usuário:** `R1ckRul3s`

* **Senha:** `Wubbalubbadubdub`

## 🔓 2. Acesso Inicial e Exploração

Acessando `http://10.65.163.102/login.php` e utilizando as credenciais acima, ganhamos acesso ao painel administrativo (`portal.php`), que disponibiliza uma interface de execução de comandos do sistema (**Command Injection**).

### 🥇 1º Ingrediente

Como o arquivo `Sup3rS3cretPickl3Ingred.txt` estava diretamente no diretório raiz da aplicação web (`/var/www/html/`), pudemos acessá-lo tanto via navegador em `http://10.65.163.102/Sup3rS3cretPickl3Ingred.txt` quanto pelo painel de comandos.

* **1º Ingrediente (`answer1`):** `mr. meeseek hair`

Ao ler o arquivo `http://10.65.163.102/clue.txt`, recebemos a instrução para procurar os demais ingredientes pelo sistema de arquivos.

## 🧪 3. Enumeração Interna do Sistema

Comandos tradicionais como `cat` são bloqueados por uma *blacklist* no painel. Para contornar essa restrição e mapear o sistema em busca dos arquivos restantes, utilizamos comandos nativos de busca e leitura do Linux:

### 3.1. Buscando arquivos no sistema

Utilizamos o comando `find` filtrando pelo termo `*ingred*` (ignorando diferenciação entre maiúsculas e minúsculas) e redirecionando os erros de permissão (`2>/dev/null`) para manter a saída limpa:

```
find / -iname *ingred* 2>/dev/null

```

Também verificamos possíveis arquivos com permissões totalmente abertas (`777`) que pudessem ser explorados:

```
find -perm 777 2>/dev/null

```

### 🥈 2º Ingrediente

A busca revelou o arquivo `/home/rick/second ingredients`. Como o nome contém um espaço, precisamos escapar o caractere com `\` ou colocar o caminho entre aspas, utilizando alternativas ao `cat` (como `less` ou `strings`) para ler o conteúdo:

```
# Opção 1: Utilizando less com escape no espaço
less /home/rick/second\ ingredients

# Opção 2: Utilizando strings com o caminho entre aspas
strings "/home/rick/second ingredients"

```

* **2º Ingrediente (`answer2`):** `1 jerry tear`

## 👑 4. Escalação de Privilégios (Root)

Para localizar o último ingrediente, verificamos os privilégios `sudo` atribuídos ao usuário atual (`www-data`):

```
sudo -l

```

O sistema retornou que o usuário `www-data` pode executar qualquer comando como `root` sem necessidade de senha (`NOPASSWD: ALL`).

### 🥉 3º Ingrediente

Com privilégios administrativos, listamos o conteúdo do diretório `/root`:

```
sudo ls /root

```

Identificamos o arquivo `3rd.txt` e utilizamos o `sudo` combinado com o comando `strings` para extrair seu conteúdo:

```
sudo strings /root/3rd.txt

```

* **3º Ingrediente (`answer3`):** `fleeb juice`

## 📝 5. Resumo das Flags e Lições Aprendidas

### Resumo das Respostas

| Ingrediente | Localização | Valor | 
| ----- | ----- | ----- | 
| **1º Ingrediente** | `/var/www/html/Sup3rS3cretPickl3Ingred.txt` | `mr. meeseek hair` | 
| **2º Ingrediente** | `/home/rick/second ingredients` | `1 jerry tear` | 
| **3º Ingrediente** | `/root/3rd.txt` | `fleeb juice` | 

### Observações Técnicas

1. **Exposição de Informações Sensíveis:** Deixar credenciais em comentários HTML e arquivos como `robots.txt` compromete a segurança inicial da aplicação.

2. **Bypass de Blacklist:** Bloquear apenas o comando `cat` não impede a leitura de arquivos quando binários como `less` e `strings` continuam disponíveis no sistema.

3. **Uso Eficiente do `find`:** O redirecionamento `2>/dev/null` é essencial durante a enumeração pós-exploração no Linux para ocultar mensagens de *"Permission denied"* e focar apenas nos resultados válidos.

4. **Permissões Excessivas (`sudo`):** A permissão `NOPASSWD: ALL` para o usuário `www-data` permitiu escalar privilégios imediatamente para `root` sem a necessidade de explorar falhas complexas de kernel ou SUID.

*Documentação criada para fins educacionais e de portfólio.*
