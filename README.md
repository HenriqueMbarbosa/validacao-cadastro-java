package aprendendo.programar.introducao;

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // TODO: Divida a entrada em nome e idade, e valide se o nome não está vazio e a idade é maior ou igual a 18.
        // Dica: Use split para separar os dados e operadores lógicos para validar as condições.

        System.out.println("Digite seu nome e sua idade : ");
        String entrada = scanner.nextLine();

        String[] partes = entrada.split(" ");

        if (partes.length < 2) {
            System.out.println("Cadastro reprovado");
        } else {
            String nome = partes[0];
            int idade = Integer.parseInt(partes[1]);

            if (!nome.isEmpty() && idade >= 18) {
                System.out.println("Cadastro aprovado");
            } else {
                System.out.println("Cadastro reprovado");
            }
        }

        scanner.close();
    }
}
