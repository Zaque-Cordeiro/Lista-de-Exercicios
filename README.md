#include <stdio.h>
#include <stdlib.h>
#include <locale.h>
#include <math.h>

void exercicio01()
{
    float celsius, fahrenheit;
    printf("-----Conversor de Temperatura-----Celcius->Fahrenheit-----Exercicio 1\n");
    //1. Entrada de Dados

    printf("Digite a temperatura em graus Celsius: ");
    scanf("%f",&celsius);
    //2. Processamento

    fahrenheit = (celsius*9/5)+32;
    //3. Saida de Dados

    printf("\n%.1f graus Celcius equivalem a %.1f graus Fahrenheit.",celsius, fahrenheit);


    return 0;
}
void exercicio02()
{
    float celsius, fahrenheit;
    printf("\n-----Conversor de Temperatura-----Fahrenheit->Celcius-----Exercicio 2\n");
    //1. Entrada de Dados

    printf("Digite a temperatura em graus Fahrenheit: ");
    scanf("%f",&fahrenheit);
    //2. Processamento

    celsius = (fahrenheit - 32) * 5/9;
    //3. Saida de Dados

    printf("\n%.1f graus Celcius equivalem a %.1f graus Fahrenheit.",fahrenheit, celsius);


    return 0;
}
void exercicio03()
{
        float raio, altura, V;

    printf("\n-----Cálculo do Volume de uma Lata de Óleo-----Exercicio 3\n");
    //1. Entrada de Dados

    printf("Digite o raio da base da lata em centímetros: ");
    scanf("%f",&raio);

    printf("Digite a altura da lata em centímetros: ");
    scanf("%f",&altura);

    //2. Processamento

    V = (M_PI * (raio*raio)) * altura;

    //3. Saida de Dados
    printf("\nO volume calculado da lata de óleo em centímetros cúbicos (cm³) é de %.2f",V);
}
void exercicio04()
{
    float quilometros, kml, litros;

    printf("\n-----Cálculo da Quantidade de Combustível Gasta em uma Viagem-----Exercicio 4\n");

    printf("Insira a quantidade de quilometros percorrida: ");
    scanf("%f",&quilometros);

    printf("\nInsira o consumo de litros por quilometros do carro: ");
    scanf("%f",&kml);

    litros = quilometros / kml;

    printf("O consumo total do carro foi de %.2f Litros", litros);

}
void exercicio05()
{
    float valor_original, taxa_juros, meses_atraso, valor;

    printf("\n-----Cálculo do Valor de uma Prestação em Atraso-----Exercicio 5\n");

    printf("Insira o valor original da prestação: ");
    scanf("%f",&valor_original);

    printf("Insira o número de meses em atraso: ");
    scanf("%f",&meses_atraso);

    printf("Insira a taxa de juros mensal: ");
    scanf("%f",&taxa_juros);

    valor = valor_original * ((1 + (taxa_juros / 100) * meses_atraso));

    printf("O valor da prestação em atraso é de %.2f R$",valor);
}
void exercicio06()
{
    int A,B,C;

    printf("\n-----Troca de Valores entre Variáveis-----Exercicio 6\n");

    printf("Insira o valor para a variável A: ");
    scanf("%d",&A);

    printf("Insira o valor para a variável B: ");
    scanf("%d",&B);

    C = B;
    B = A;
    A = C;

    printf("Valores antes: %d e %d.\nValores após: %d e %d.", B, A, A, B);

}
void exercicio07()
{
    int A,B,C,D,V1,V2,V3,V4,V5,V6,V7,V8,V9,V10,V11,V12;

    printf("\n-----Adição e Multiplicação de Quatro Números Inteiros-----Exercicio 7\n");

    printf("Insira quatro valores numéricos inteiros: ");
    scanf("%d",&A);
    scanf("%d",&B);
    scanf("%d",&C);
    scanf("%d",&D);

    //SAÍDA: Adições: 1+2=3, 1+3=4, 1+4=5, 2+3=5, 2+4=6, 3+4=7
    //Multiplicações: 1x2=2, 1x3=3, 1x4=4, 2x3=6, 2x4=8, 3x4=12

    V1 = A+B;
    V2 = A+C;
    V3 = A+D;
    V4 = B+C;
    V5 = B+D;
    V6 = C+D;
    V7 = A*B;
    V8 = A*C;
    V9 = A*D;
    V10 = B*C;
    V11 = B*D;
    V12 = C*D;

    printf("Adições: %d+%d=%d, %d+%d=%d, %d+%d=%d, %d+%d=%d, %d+%d=%d, %d+%d=%d\n", A, B, V1, A, C, V2, A, D, V3, B, C, V4, B, D, V5, C, D, V6);
    printf("Multiplicações: %dx%d=%d, %dx%d=%d, %dx%d=%d, %dx%d=%d, %dx%d=%d, %dx%d=%d\n", A, B, V7, A, C, V8, A, D, V9, B, C, V10, B, D, V11, C, D, V12);

}
void exercicio08()
{
    float comprimento, largura, altura, volume;

    printf("\n-----Cálculo do Volume de uma Caixa Retangular-----Exercicio 8\n");

    printf("Insira o valor do comprimento da caixa retangular: ");
    scanf("%f",&comprimento);

    printf("Insira a valor do largura da caixa retangular: ");
    scanf("%f",&largura);

    printf("Insira a valor do altura da caixa retangular: ");
    scanf("%f",&altura);

    volume = (comprimento * largura) * altura;

    printf("\nO valor do volume da caixa é %.2f cm³", volume);
}
void exercicio09()
{
    int numero, resultado;

    printf("\n-----Cálculo do Quadrado de um Número Inteiro-----Exercicio 9\n");

    printf("Insira um valor numérico inteiro: ");
    scanf("%d",&numero);

    resultado = numero*numero;

    printf("O quadrado desse valor é %d", resultado);
}
void exercicio10()
{
    int A, B, resultado;

    printf("\n-----Cálculo da Diferença entre Dois Números Inteiros-----Exercicio 10\n");

    printf("Insira dois numeros inteiros para o calculo: ");
    scanf("%d",&A);
    scanf("%d",&B);

    resultado = A - B;

    printf("A diferença é de %d. ( %d - %d )",resultado, A, B);

}
void exercicio11()
{
    float dolar, resultado;

    printf("\n-----Conversão de Dólar para Real-----Exercicio 11\n");

    printf("Insira um valor em dólar (US$): ");
    scanf("%f",&dolar);

    resultado = dolar * 5.60;

    printf("A conversão é igual a %.2fR$",resultado);
}
void exercicio12()
{
    float real, resultado;

    printf("\n-----Conversão de Real para Dólar-----Exercicio 12\n");

    printf("Insira um valor em real (R$): ");
    scanf("%f",&real);

    resultado = real / 5.60;

    printf("A conversão é igual a %.2fUS$",resultado);
}
void exercicio13()
{
    int A, rA, B, rB, C, rC, resultado;

    printf("\n-----Cálculo da Soma dos Quadrados de Três Números-----Exercicio 13\n");

    printf("Insira três valores numéricos: ");
    scanf("%d",&A);
    scanf("%d",&B);
    scanf("%d",&C);

    rA = A * A;
    rB = B * B;
    rC = C * C;
    resultado = rA + rB + rC;

    printf("A soma dos quadrados calculados é: \n%d (%d² + %d² + %d²) = (%d + %d + %d) = %d", resultado, A, B, C, rA, rB, rC, resultado);
}
void exercicio14()
{
    int A, B, C, soma, resultado;

    printf("\n-----Cálculo da Soma dos Quadrados de Três Números-----Exercicio 14\n");

    printf("Insira três valores numéricos: ");
    scanf("%d",&A);
    scanf("%d",&B);
    scanf("%d",&C);

    soma = A + B + C;
    resultado = soma * soma;

    printf("A soma dos quadrados calculados é: \n%d (%d + %d + %d)² = %d² = %d", resultado, A, B, C, soma, resultado);
}
void exercicio15()
{
    int A, B, C, D, multiplicacao, soma;

    printf("\n-----Cálculo do Produto e da Soma de Quatro Números-----Exercicio 15\n");

    printf("Insira quatro valores numéricos: ");
    scanf("%d",&A);
    scanf("%d",&B);
    scanf("%d",&C);
    scanf("%d",&D);

    multiplicacao = A * C;
    soma = B + D;

    printf("O produto do primeiro e terceiro numero é: %d (%d * %d) = %d\nA soma do segundo e quarto numero é: %d (%d + %d) = %d", multiplicacao, A, C, multiplicacao, soma, B, D, soma);
}
void exercicio16()
{
    float salario, aumento_porcentagem, aumento, novo_salario;

    printf("\n-----Cálculo do Novo Salário com Aumento-----Exercicio 16\n");

    printf("Insira o valor do salário mensal: ");
    scanf("%f",&salario);

    printf("\nInsira a porcentagem de aumento do salário: ");
    scanf("%f", &aumento_porcentagem);

    aumento = salario * (aumento_porcentagem / 100);

    novo_salario = salario + aumento;

    printf("Novo salário: %.2f, Aumento concedido: %.2f",novo_salario, aumento);
}
void exercicio17()
{
    float area, raio;

    printf("\n-----Cálculo da Área de uma Circunferência-----Exercicio 17\n");

    printf("Insira o valor do raio da circunferência: ");
    scanf("%f",&raio);

    area = M_PI * raio * raio;

    printf("A área da circunferência é de %.2f", area);
}
void exercicio18()
{
    float total, ca, cb, cc, nulo, branco, pa, pb, pc, pn, pw;

    printf("\n-----Apuração de Votos em uma Eleição Sindical-----Exercicio 18\n");

    printf("Insira a quantidade de votos válidos para o candidato 1: ");
    scanf("%f",&ca);
    printf("Insira a quantidade de votos válidos para o candidato 2: ");
    scanf("%f",&cb);
    printf("Insira a quantidade de votos válidos para o candidato 3: ");
    scanf("%f",&cc);
    printf("Insira a quantidade de votos nulos: ");
    scanf("%f", &nulo);
    printf("Insira a quantidade de votos em branco: ");
    scanf("%f", &branco);

    total = ca + cb + cc + nulo + branco;

    pa = (ca / total) * 100;
    pb = (cb / total) * 100;
    pc = (cc / total) * 100;
    pn = (nulo / total) * 100;
    pw = (branco / total) * 100;

    printf("Total de eleitores: %.0f", total);
    printf(" || Candidatos: 3");
    printf("\nCandidato 1: %.0f", ca);
    printf("\nCandidato 2: %.0f", cb);
    printf("\nCandidato 3: %.0f", cc);
    printf("\nVotos Nulos: %.0f", nulo);
    printf("\nVotos em branco: %.0f", branco);
    printf("\nPercentual de votos para o candidato 1: %.2f", pa);
    printf("\nPercentual de votos para o candidato 2: %.2f", pb);
    printf("\nPercentual de votos para o candidato 3: %.2f", pc);
    printf("\nPercentual de votos nulos: %.2f", pn);
    printf("\nPercentual de votos brancos: %.2f", pw);
}
void exercicio19()
{
    float a, b, r1, r2, r3, r4;

    printf("\n-----Cálculo das Quatro Operações Básicas-----Exercicio 19\n");

    printf("Insira dois valores numéricos: ");
    scanf("%f",&a);
    scanf("%f",&b);

    r1 = a + b;
    r2 = a - b;
    r3 = a * b;
    r4 = a / b;

    printf("Adição: %.2f + %.2f = %.2f", a, b, r1);
    printf("\nSubtração: %.2f - %.2f = %.2f", a, b, r2);
    printf("\nMultiplicação: %.2f * %.2f = %.2f", a, b, r3);
    printf("\nAdição: %.2f / %.2f = %.2f", a, b, r4);
}
void exercicio20()
{
    float distancia, tempo, velocidade;

    printf("\n-----Cálculo da Velocidade de um Projétil-----Exercicio 20\n");

    printf("Insira a distância percorrida em quilômetros: ");
    scanf("%f",&distancia);
    printf("Insira o tempo percorrido em horas: ");
    scanf("%f",&tempo);

    velocidade = (distancia / tempo) / 3.6;

    printf("Distância = %.2f km | Tempo = %.2f horas \nVelocidade = %.2f m/s", distancia, tempo, velocidade);
}
void exercicio21()
{
    double base, expoente, resultado;

    printf("\n-----Cálculo de Potência-----Exercicio 21\n");

    printf("Insira um valor numérico inteiro representando a base da potência: ");
    scanf("%lf",&base);
    printf("Insira um valor numérico inteiro representando o expoente da potência: ");
    scanf("%lf",&expoente);

    resultado = pow(base,(expoente));

    printf("Base = %.0lf | Expoente = %.0lf \nResultado = %.0lf", base, expoente, resultado);
}
void exercicio22()
{
    double raio, volume;

    printf("\n-----Cálculo do Volume de uma Esfera-----Exercicio 22\n");

    printf("Insira o raio da esfera: ");
    scanf("%lf",&raio);

    volume = (4.0/3.0) * M_PI * pow(raio,3);


    printf("Volume = %.2lf", volume);
}
void exercicio23()
{
    float metros, pes, r;

    printf("\n-----Conversão de Pés para Metros-----Exercicio 23\n");

    printf("Insira uma medida em pés: ");
    scanf("%f",&pes);

    r = metros = pes * 0.3048;

    printf("O valor da converção é de %.3f pés", r);
}
void exercicio24()
{
    float base, indice, raiz;

    printf("\n-----Cálculo de Raiz-----Exercicio 24\n");

    printf("Insira a base da raiz: ");
    scanf("%f",&base);
    printf("Insira o indice da raiz: ");
    scanf("%f", &indice);

    raiz = pow(base, (1/indice));

    printf("O valor da raiz é %.2f", raiz);
}
void exercicio25()
{
    int ante, a, post;

    printf("\n-----Sucessor e Antecessor de um Número Inteiro-----Exercicio 25\n");

    printf("Insira um valor numérico inteiro: ");
    scanf("%d", &a);

    ante = a - 1;
    post = a + 1;

    printf("Anterior: %d | Valor: %d | Posterior: %d", ante, a, post);

}
void exercicio26()
{
    float a, b, r, q;

    printf("\n-----Cálculo do Quadrado da Divisão de Dois Números Inteiros-----Exercicio 26\n");

    printf("Insira dois valores numéricos inteiros: ");
    scanf("%f", &a);
    scanf("%f", &b);

    r = a / b;
    q = r * r;

    printf("O resultado inteiro do quadrado da divisão é %.2f", q);
}
void exercicio27()
{
    int a, b, r;

    printf("\n-----Cálculo da Diferença entre Dois Números Inteiros-----Exercicio 27\n");

    printf("Insira dois valores numéricos inteiros: ");
    scanf("%d", &a);
    scanf("%d", &b);

    if(a>b){
        r = a - b;
    }else{
        r = b - a;
    }

    printf("O resultado da diferença entre o maior e o menor valor é de %d", r);
}
void exercicio28()
{
    int a, r;

    printf("\n-----Classificação de Número Positivo ou Negativo-----Exercicio 28\n");

    printf("Insira um valor numérico inteiro: ");
    scanf("%d", &a);

    if(a>0){
        printf("A classificação do número é positiva", r);
    }else if(a<0){
        printf("A classificação do número é negativa", r);
    }else{
        printf("A classificação do número é neutra", r);
    }
}
void exercicio29()
{
    float a, b, c, d, r;

    printf("\n-----Cálculo da Média e Verificação de Aprovação-----Exercicio 29\n");

    printf("Insira os valores das quatro notas bimestrais: ");
    scanf("%f", &a);
    scanf("%f", &b);
    scanf("%f", &c);
    scanf("%f", &d);

    r = (a + b + c + d) / 4;

    if(r>=5){
        printf("Média: %.2f, Aprovado", r);
    }else{
        printf("Média: %.2f, Reprovado", r);
    }
}
void exercicio30()
{
    float a, b, c, d, e, r;

    printf("\n-----Cálculo da Média e Verificação de Aprovação com Exame-----Exercicio 30\n");

    printf("Insira os valores das quatro notas bimestrais: ");
    scanf("%f", &a);
    scanf("%f", &b);
    scanf("%f", &c);
    scanf("%f", &d);

    r = (a + b + c + d) / 4;

    if(r>=7){
        printf("Média: %.2f, Aprovado", r);
    }else{
        printf("Média: %.2f, Reprovado.\nInsira a nota de Exame: ", r);
        scanf("%f", &e);

        r = (a + b + c + d + e) / 5;

        if(r>=5){
            printf("Média: %.2f, Aprovado por exame", r);
        }else{
            printf("Média: %.2f, Reprovado.", r);
        }
    }
}
void exercicio31()
{
    int a, b, c;
    float x1, x2, delta;

    printf("\n-----Resolução de Equação de Segundo Grau-----Exercicio 31\n");

    printf("Insira os valores dos coeficientes 'a', 'b' e 'c': ");
    scanf("%d", &a);
    scanf("%d", &b);
    scanf("%d", &c);

    delta = pow(b,2) - 4 * (a*c);

    if(delta>=0){
        x1 = (b + pow(delta,0.5))/2*a;
        x2 = (b - pow(delta,0.5))/2*a;
        printf("x1 = %.2f, x2 = %.2f", x1, x2);
    }
}
void exercicio32()
{
    int a, b, c, temp;

    printf("\n-----Ordenação de Três Números Inteiros-----Exercicio 32\n");

    scanf("%d", &a);
    scanf("%d", &b);
    scanf("%d", &c);

    if(a>b){
        temp = a;

        a = b;
        b = temp;
        if(a>c){
            temp = a;
            a = c;
            c = temp;
            if(b>c){
                temp = b;
                b = c;
                c = temp;
            }
        }else if(b>c){
            temp = b;
            b = c;
            c = temp;
        }
    }
else if(a>c){
    temp = a;
    a = c;
    c = temp;
    if (b>c){
        temp = b;
        b = c;
        c = temp;
        }
    }
    else if(b>c){
        temp = b;
        b = c;
        c = temp;
    }
printf("A sequência crescente desses números é: %d, %d, %d.", a, b, c);
}
void exercicio33()
{
    int v1, v2, v3, v4, a, b, c, d;

    printf("\n-----Valores Divisíveis por 2 e 3-----Exercicio 33\n");

    printf("Insira quatro valores numéricos inteiros: ");
    scanf("%d %d %d %d", &v1, &v2, &v3, &v4);

    a = v1;
    b = v2;
    c = v3;
    d = v4;

  if(v1 % 2 == 0 && v1 % 3 == 0) {
        printf("%d \n", v1);
    }

    if(v2 % 2 == 0 && v2 % 3 == 0) {
        printf("%d \n", v2);
    }

    if(v3 % 2 == 0 && v3 % 3 == 0) {
        printf("%d \n", v3);
    }

    if(v4 % 2 == 0 && v4 % 3 == 0) {
        printf("%d \n", v4);
    }
}
void exercicio34()
{
    int v1, v2, v3, v4, a, b, c, d;

    printf("\n-----Valores Divisíveis por 2 ou 3-----Exercicio 34\n");

    // Entrada de dados
    printf("Insira um valor numérico inteiro: ");
    scanf("%d %d %d %d", &v1, &v2, &v3, &v4);

if (v1 % 2 == 0 || v1 % 3 == 0) {
        printf("%d\n", v1);
    }

    if (v2 % 2 == 0 || v2 % 3 == 0) {
        printf("%d\n", v2);
    }

    if (v3 % 2 == 0 || v3 % 3 == 0) {
        printf("%d\n", v3);
    }

    if (v4 % 2 == 0 || v4 % 3 == 0) {
        printf("%d\n", v4);
    }
}
void exercicio35()
{
    int a, b, c, d, e, maior_valor, menor_valor;

    printf("\n-----Maior e Menor Valor-----Exercicio 35\n");

    printf("Insira cinco valores numéricos inteiros: ");
    scanf("%d %d %d %d %d", &a, &b, &c, &d, &e);

    // Começa maior e menor valor com o a
    maior_valor = a;
    menor_valor = a;

    // Compara com o b
    if (b > maior_valor) {
        maior_valor = b;
    }
    if (b < menor_valor) {
        menor_valor = b;
    }

    // Compara com o c
    if (c > maior_valor) {
        maior_valor = c;
    }
    if (c < menor_valor) {
        menor_valor = c;
    }

    // Compara com o d
    if (d > maior_valor) {
        maior_valor = d;
    }
    if (d < menor_valor) {
        menor_valor = d;
    }

    // Compara com o e
    if (e > maior_valor) {
        maior_valor = e;
    }
    if (e < menor_valor) {
        menor_valor = e;
    }

    // Saída de dados    printf("Maior valor: %d\n", maior_valor);
    printf("Menor valor: %d\n", menor_valor);

}
void exercicio36()
{
 int numero;

    printf("\n-----Par ou Ímpar-----Exercicio 36\n");

    // Entrada de dados
    printf("Insira um valor inteiro:\n");
    scanf("%d", &numero);

    if (numero % 2 == 0) {
        printf("Par\n");
    } else {
        printf("Ímpar\n");
    }

}
void exercicio37()
{
    int valor;

    printf("\n-----Par ou Ímpar-----Exercicio 37\n");

    // Entrada de dados
    printf("Insira um valor inteiro:\n");
    scanf("%d", &valor);

    if (valor >= 1 && valor <= 9) {
        printf("Valor está na faixa permitida\n");
    } else {
        printf("Valor não está na faixa permitida\n");
    }
}
void exercicio38()
{
    int valor;

    printf("\n-----Verificação de Valor Menor ou Igual a 3-----Exercicio 38\n");

    // Entrada de dados
    printf("Insira um valor inteiro:\n");
    scanf("%d", &valor);

    if (valor <= 3) {
        printf("%d, seu valor é menor ou igual à 3\n", valor);
    }else{
        printf("O é valor maior que 3");
    }

}
void exercicio39()
{
    int numero;

    printf("\n-----Múltiplo de 3 e 5-----Exercicio 39\n");

    // Entrada de dados
    printf("Insira um número inteiro:\n");
    scanf("%d", &numero);

    if (numero % 3 == 0 && numero % 5 == 0) {
        printf("%d\n", numero);
    }else{
        printf("Seu número não é multiplho de 3 e 5")
        }

}
void exercicio40()
{
    int a, b, c, soma;

    printf("\n-----Soma e Verificação-----Exercicio 40\n");

    // Entrada de dados
    printf("Insira três valores inteiros:\n");
    scanf("%d %d %d", &a, &b, &c);

    soma = a + b + c;

    if (soma > 100) {
        printf("%d\n", soma);
    }else{
        printf("A soma dos valores não é maior que 100")
        }
}
void exercicio41()
{
    int numero, resultado;

    printf("\n-----Multiplicação e Verificação-----Exercicio 41\n");

    // Entrada de dados
    printf("Insira um número inteiro:\n");
    scanf("%d", &numero);

    // Processamento
    resultado = numero * 2;

    // Verificação e saída
    if (resultado > 30) {
        printf("%d\n", resultado);
    }else{
        printf("Seu número não é maior que 30")
    }

    return 0;
}

int main()
{ setlocale (LC_ALL, "");
    int opcao;
    do{
        //Exibição do menu
        printf("\n\n---MENU PRINCIPAL---\n");
        printf("Exercícios 01 - 26 [Lista 1]\n");
        printf("Exercícios 27 - 41 [Lista 2]\n");

        //leitura da opcao desejada
        printf("Digite a opção desejada: ");
        scanf("%d",&opcao);

        switch (opcao){
            case 1:
                exercicio01(); //chama a função exercicio27
                break;
            case 2:
                exercicio02();
                break;
            case 3:
                exercicio03();
            break;
            case 4:
                exercicio04();
                break;
            case 5:
                exercicio05();
                break;
            case 6:
                exercicio06();
                break;
            case 7:
                exercicio07();
                break;
            case 8:
                exercicio08();
                break;
            case 9:
                exercicio09();
                break;
            case 10:
                exercicio10();
                break;
            case 11:
                exercicio11();
                break;
            case 12:
                exercicio12();
                break;
            case 13:
                exercicio13();
                break;
            case 14:
                exercicio14();
                break;
            case 15:
                exercicio15();
                break;
            case 16:
                exercicio16();
                break;
            case 17:
                exercicio17();
                break;
            case 18:
                exercicio18();
                break;
            case 19:
                exercicio19();
                break;
            case 20:
                exercicio20();
                break;
            case 21:
                exercicio21();
                break;
            case 22:
                exercicio22();
                break;
            case 23:
                exercicio23();
                break;
            case 24:
                exercicio24();
                break;
            case 25:
                exercicio25();
                break;
            case 26:
                exercicio26();
                break;
            case 27:
                exercicio27();
                break;
            case 28:
                exercicio28();
                break;
            case 29:
                exercicio29();
                break;
            case 30:
                exercicio30();
                break;
            case 31:
                exercicio31();
                break;
            case 32:
                exercicio32();
                break;
            case 33:
                exercicio33();
                break;
            case 34:
                exercicio34();
                break;
            case 35:
                exercicio35();
                break;
            case 36:
                exercicio36();
                break;
            case 37:
                exercicio37();
                break;
            case 38:
                exercicio38();
                break;
            case 39:
                exercicio39();
                break;
            case 40:
                exercicio40();
                break;
            case 41:
                exercicio41();
                break;

        default:
            printf("Opção inválida! Tente novamente.\n");
        }
    } while (opcao != 0); //repetir até digitar o zero
    return 0;

}
