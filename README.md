# CalculadoraPorcentagem.

programa {
  funcao inicio() {
   
    real valor 
    real porcentagem 
    real desconto 
    real juros 
    real valor_final

escreva("informe o valor: ")
leia(valor) 

escreva("informe a porcentagem: ")
leia(porcentagem)

desconto = valor - (valor * (porcentagem / 100))
juros = valor + (valor * (porcentagem / 100))

escreva("\n")
escreva(valor, "com", porcentagem, "% de desconto é ", desconto, "\n")
escreva(valor, "com", porcentagem, "% de juros é ", juros, "\n")

  }
}
