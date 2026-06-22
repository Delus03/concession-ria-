import java.util.Scanner;

public class Carro {
    String marca;
    String modelo;
    String cor;
    String km;
    int ano;
    public static void main(String[] args){
        System.out.println("Bem vindo ao CADD MOTORS");
        System.out.println("CARROS DISPONIVEIS: marca:fiat,modelo:Uno,cor:azul,km:160km,ano:1999 /// marca:GOL ,modelo:G4,cor:VERMELHO,km:150km,ano:2008 ");
        
        Carro Carro1 = new Carro();
        
        Carro1.marca = "fiat";
        Carro1.modelo = "Uno";
        Carro1.cor = "azul";
        Carro1.km = "160km/h";
        Carro1.ano = 1999;
        
        Carro Carro2 = new Carro();
        
        Carro2.marca = "Volkswagen";
        Carro2.modelo = "gol g4";
        Carro2.cor = "preto";
        Carro2.km = "150km/h";
        Carro2.ano = 2008;
    
    Scanner Scanner = new Scanner(System.in);
    System.out.println("escolhe um modelo: ");
    String Admotors = Scanner.nextLine();
    
    if(Admotors.equals("gol g4")) {
        System.out.println("vc escolheu: o gol g4, ano 2008, cor vermelho, 150km/h");
    }
    else{
        System.out.println("vc n escolheu");
    }
    
    if(Admotors.equals("fiat")) {
        System.out.println("vc escolheu: o fiat, ano 1999, cor azul, 160km/h");
    }
    else{
        System.out.println("vc n escolheu");
    }
    }
    
}
