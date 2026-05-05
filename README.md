package testa;

import java.util.Scanner;

public class Main {

	public static void main(String[] args) {

		Scanner sc = new Scanner(System.in);

		System.out.print("Digite o mes (1 a 12): ");
		int mes = sc.nextInt();

		switch (mes) {
		case 1:
			System.out.println("Janeiro");
			System.out.println("Confraternização Universal Ano Novo");
			break;

		case 2:
			System.out.println("Fevereiro");
			System.out.println("16/02 - Carnaval");
			System.out.println("17/02 - Carnaval");
			System.out.println("18/02 - Quarta-feira de Cinzas");
			break;

		case 3:
			System.out.println("Março");
			break;

		case 4:
			System.out.println("Abril");
			System.out.println("03/04 - Sexta-feira Santa");
			System.out.println("05/04 - Páscoa");
			System.out.println("21/04 - Tiradentes");
			break;

		case 5:
			System.out.println("Maio");
			System.out.println("01/05 - Dia do Trabalhador");
			break;

		case 6:
			System.out.println("Junho");
			System.out.println("Corpus Christi");
			break;

		case 7:
			System.out.println("Julho");
			break;

		case 8:
			System.out.println("Agosto");
			break;

		case 9:
			System.out.println("Setembro");
			System.out.println("07/09 - Independência do Brasil");
			break;

		case 10:
			System.out.println("Outubro");
			System.out.println("12/10 - Nossa Senhora Aparecida");
			break;

		case 11:
			System.out.println("Novembro");
			System.out.println("02/11 - Finados");
			System.out.println("15/11 - Proclamação da República");
			System.out.println("20/11 - Consciência Negra");
			break;

		case 12:
			System.out.println("Dezembro");
			System.out.println("25/12 - Natal");
			break;

		default:
			System.out.println("Mes invalido");
		}

		sc.close();
	}
}
