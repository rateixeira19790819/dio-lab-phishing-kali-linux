# Phishing e Captura de Credenciais em Ambiente Local (Laboratório DIO)

**Aviso:** Este projeto foi desenvolvido exclusivamente para fins educacionais em ambiente virtualizado isolado (Oracle VirtualBox), utilizando formulário HTML próprio e dados fictícios de teste.

## Ferramentas
* Kali Linux
* setoolkit (Social-Engineer Toolkit)
* HTML5 (formulário local de teste)

## Criando o Formulário HTML Local
* Criação do diretório do laboratório: `mkdir -p ~/lab-html`
* Criação do arquivo `index.html` com formulário `POST` (`usuario` e `senha` fictícios): `/home/kali/lab-html/index.html`
* Verificação do conteúdo do arquivo: `cat ~/lab-html/index.html`

```html
<!DOCTYPE html>
<html lang="pt-PT">
<head>
  <meta charset="UTF-8">
  <title>Lab Local DIO</title>
</head>
<body>
  <h2>Formulario de Teste Local</h2>
  <form action="/login" method="POST">
    <label>Utilizador de teste:</label><br>
    <input type="text" name="usuario" required><br><br>
    <label>Palavra-passe de teste:</label><br>
    <input type="password" name="senha" required><br><br>
    <button type="submit">Enviar</button>
  </form>
</body>
</html>
```

## Configurando o Phishing no Kali Linux

* Acesso root e execução do SET: `sudo setoolkit`
* Tipo de ataque: `Social-Engineering Attacks`
* Vetor de ataque: `Web Site Attack Vectors`
* Método de ataque: `Credential Harvester Attack Method`
* Método de importação: `Custom Import`
* IP para o POST back: `192.158.3.23` (ou endereço IPv4 local da VM obtido com `ip -4 addr show`)
* Caminho do website importado: `/home/kali/lab-html`
* Opção de cópia: `Copy just the index.html`
* URL de referência informada: `http://192.158.3.23`
* Porta do servidor local iniciada pelo SET: `80`

[*] The Social-Engineer Toolkit Credential Harvester Attack
[*] Credential Harvester is running on port 80
[*] Information will be displayed to you as it arrives below:

Resultado:





<img width="533" height="394" alt="Formulário teste local" src="https://github.com/user-attachments/assets/0bd96a8f-138e-43d5-b0f9-277f555425e4" />

<img width="1104" height="448" alt="resultado do teste" src="https://github.com/user-attachments/assets/0f8c5f76-627b-4dd5-a224-535c9bced5ce" />

No meu caso, no laboratório de dio-lab-phishing-kali-linux, a clonagem direta não funcionou como esperado principalmente porque:

Sites modernos usam muito JavaScript: o clonador copia só o HTML inicial, mas a página ou o formulário muitas vezes só carrega depois via script.

Proteções do site (HTTPS, bloqueios e redirecionamentos): páginas reais têm segurança contra cópia/falsificação ou bloqueiam requisições automáticas.

Usar o próprio index.html via Custom Import é mais simples e previsível: você já tem o controle total dos campos (usuario e senha) e do POST na porta 80 local.


