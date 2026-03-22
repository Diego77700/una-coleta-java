# una-coleta-java
acho q to aprendendo
import java.util.Scanner; 

public class ColetaDados{
    public static void main(string[] args){

 Scanner leitor = new Scanner(System.in);
 
 System.out.printl("---Sistema De Seleçao Interestelar---");
 System.out.printl("---Por favor, insira os dados do candidato---");

System.out.print("Digite Seu Nome");
int nome = leitor.nextLine();

 System.out.print("Digite Sua Idade");
int idade = leitor.nextint();

System.out.print("Altura(em metros)");
double altura = leitor.nextdouble();

System.out.print("Possui Algum Tipo de experiencia com pilotagens de drones?(true/false): ");
boolean temExperiencia = leitor.nextBoolean();

System.out.println("\n --Processando Dados Da Ficha--");
System.out.printlf("Candidato: %s %n", nome);
System.out.printlf("Idade: %d anos Altura: %.2f m %n", idade, altura);
System.out.println("Qualificado Para pilotagem?" + (temExperiencia ? "sim" : "Nao"));

if (idade >= 18 && idade<=45){
    System.out.println("Status: Apto para os testes físicos.");
}else{
    System.out.printl("Status: Idade fira dos requisitos da missao");
}
leitor.close();
System.out.printl("--------------------------");
}

}
