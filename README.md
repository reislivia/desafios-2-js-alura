# 5 Desafios: Mergulhe em Programação com JavaScript — por Alura — 2 

---

 1. Pergunte ao usuário qual é o dia da semana. Se a resposta for "Sábado" ou "Domingo", mostre "Bom fim de semana!". Caso contrário, mostre "Boa semana!". 
```javascript
let diaDaSemana = prompt('Qual dia da semana é hoje?');
if(diaDaSemana=='Sábado' || diaDaSemana =='Domingo') {alert("Bom fim de semana!")}
else {alert('Boa Semana!')}
``` 
---

 2. Verifique se um número digitado pelo usuário é positivo ou negativo. Mostre um alerta informando.
```javascript
let numeroUsuario = prompt ('Escolha um número positivo ou negativo');
let numeroUsuarioNumero = Number (numeroUsuario); 
if(numeroUsuarioNumero > 0) {alert('Parabéns R+!')} else {alert('Vish! R-!')}
```
---

 3. Crie um sistema de pontuação para um jogo. Se a pontuação for maior ou igual a 100, mostre "Parabéns, você venceu!". Caso contrário, mostre "Tente novamente para ganhar.".
```javascript
let pontuacao = prompt ('Quantos pontos você tem?'); 
let pontuacaoNumerica = Number (pontuacao);
if(pontuacaoNumerica >=100) {alert('Parabéns, você venceu!')} else {alert('Tente novamente para ganhar!')}
```
---

4. Crie uma mensagem que informa o usuário sobre o saldo da conta, usando uma template string para incluir o valor do saldo.
```javascript
let saldoDaConta = "1.567,00 reais"
alert(`Seu saldo disponível em conta é de ${saldoDaConta}`)
```
---

5. Peça ao usuário para inserir seu nome usando prompt. Em seguida, mostre um alerta de boas-vindas usando esse nome.
```javascript
let nomeDoUsuario = prompt ('Olá, qual é o seu nome?');
alert (`Seja muito bem-vindo(a) ${nomeDoUsuario}`);
```
---
