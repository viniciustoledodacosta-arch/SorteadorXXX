Estopim: no clique, ele junta o segundo exato (0 a 59), os milissegundos, o relógio de alta precisão do navegador, o horário completo e 256 bits aleatórios do sistema.
Hash (xmur3): o conjunto vira 4 sementes de 32 bits, por multiplicações e rotações de bits. Mudar 1 milissegundo muda todas as sementes.
Gerador (sfc32): as 4 sementes alimentam um gerador que faz somas, XOR e rotações. Os 20 primeiros números são descartados.
Mistura final: cada número do gerador sofre XOR com um número aleatório novo do sistema. Assim, saber o segundo do clique não ajuda a prever o resultado.
Sem viés: para escolher entre N nomes, o limite é piso(2³² ÷ N) × N. Números acima do limite são descartados, e os demais usam x mod N. Sem isso, os primeiros nomes teriam uma chance minúscula a mais.
Fisher-Yates: para i de N-1 até 1, sorteia-se j entre 0 e i e as posições trocam. Com 20 nomes, são cerca de 2,4 × 10¹⁸ ordens possíveis, todas igualmente prováveis. Depois, uma última escolha define o vencedor.

Como nada é guardado entre sorteios, cada nome tem exatamente 1 chance em N, sempre.
