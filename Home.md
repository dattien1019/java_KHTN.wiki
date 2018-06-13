Welcome to the java_KHTN wiki!
```java
package thucHanh;

import java.util.Calendar;

public class Vd1 {

	enum Phai{NAM,NU};  //enumeration (liet ke) cac hang so duoc dat ten
	enum TrinhDo{PHOTHONG,CAODANG,DAIHOC,CAOHOC,TIENSI};
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String phai1;
		phai1 = "nam";
		phai1 = "nu";
		int phai2;
		phai2=1;
		phai2=2;
		boolean phai3;
		phai3=true;
		phai3=false;
		
		Phai p = Phai.NAM;
		//int TrinhDo;
		//1: pt
		//2: cd
		//3: dh
		//4: ch
		//5: ts
		TrinhDo td = TrinhDo.DAIHOC;
		
		Calendar lich = Calendar.getInstance();
		int thang = lich.get(Calendar.MONTH);
		System.out.println("thang = "+thang);
		int nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		lich.set(2018, 5, 15);
		nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		
	}

}

```
```java
package thucHanh;

public class Vd2 {
	
	public static double cong(int a, int b) {
		return (double)a+b;
	}
	public static double tru(int a, int b) {
		return (double)a-b;
	}
	public static double nhan(int a, int b) {
		return (double)a*b;
	}
	public static double chia(int a, int b) {
		return (double)a/b;
	}
	
	public static double Tinh1(int a, int b, String phepToan) throws Exception {
		double kq = 0;
		switch(phepToan) {
		case "+":
			return cong(a,b);
		case "-":
			return tru(a,b);
		case "*":
			return nhan(a,b);
		case "/":
			return chia(a,b);
		default:
			throw new Exception("Khong biet phep toan nay");
		}
	}
	
	enum PhepToan{CONG,TRU,NHAN,CHIA};
	
	public static double Tinh2(int a, int b, PhepToan pt) throws Exception {
		double kq = 0;
		switch(pt) {
		case CONG:
			return cong(a,b);
		case TRU:
			return tru(a,b);
		case NHAN:
			return nhan(a,b);
		case CHIA:
			return chia(a,b);
		default:
			throw new Exception("Khong biet phep toan nay");
		}
	}
	
	enum PhepToan2{CONG,TRU,NHAN,CHIA;
		double Tinh(int a, int b) {
			switch (this) {
			case CONG:
				return (double)a+b;
			case TRU:
				return a-b;
			case NHAN:
				return (double)a*b;
			case CHIA:
				return (double)a/b;
			default:
				throw new AssertionError("Phep toan khong biet");
			}
		}
	};
	
	public static void main(String[] args) throws Exception {
		int a=5, b=4;
		double kq;
		kq = Tinh1(a,b,"+");
		System.out.println("ket qua = "+kq);

		kq = Tinh2(a,b,PhepToan.CONG);
		System.out.println("ket qua = "+kq);
		
		kq = PhepToan2.CONG.Tinh(a, b);
		System.out.println("ket qua = "+kq);
		
		kq = PhepToan2.CHIA.Tinh(a, b);
		System.out.println("ket qua = "+kq);

	}

}

```
```java
package thucHanh;

import java.util.Calendar;

public class Vd1 {

	enum Phai{NAM,NU};  //enumeration (liet ke) cac hang so duoc dat ten
	enum TrinhDo{PHOTHONG(1),CAODANG(2),DAIHOC(3),CAOHOC(4),TIENSI(5);
			private int giaTri;
			private TrinhDo(int gt) {
				giaTri=gt;
			}
			public int getGiaTri() {
				return giaTri;
			}
		};
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String phai1;
		phai1 = "nam";
		phai1 = "nu";
		int phai2;
		phai2=1;
		phai2=2;
		boolean phai3;
		phai3=true;
		phai3=false;
		
		Phai p = Phai.NAM;
		//int TrinhDo;
		//1: pt
		//2: cd
		//3: dh
		//4: ch
		//5: ts
		TrinhDo td = TrinhDo.DAIHOC;
		
		Calendar lich = Calendar.getInstance();
		int thang = lich.get(Calendar.MONTH);
		System.out.println("thang = "+thang);
		int nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		lich.set(2018, 5, 15);
		nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		
		for(TrinhDo t:TrinhDo.values())
			System.out.println(t);
	
		for(TrinhDo t:TrinhDo.values()) {
			System.out.println(t.name() + " - " + t.getGiaTri());
		}
	}

}
```
```java
package baiTap;

import java.util.Random;
import java.util.Scanner;

public class Bai02 {
	enum playermove{SCISSOR(1),PAPPER(2),STONE(3);
	private int Giatri;
	private playermove(int gt){
		Giatri=gt;
	}
	public int GetGiaTri(){
		return Giatri;
	}
	}
	
	enum computermove{SCISSOR(1),PAPPER(2),STONE(3);
	private int Giatri;
	private computermove(int gt){
		Giatri=gt;
	}
	public int GetGiaTri(){
		return Giatri;
	}
	}
	
	public static void main(String[] args) {
		Scanner scan = new Scanner(System.in);
		Random rd= new Random();
		String chon;
		int mayChon;
		boolean trangthai=true;
		int playertime=-1;
		int playermark=0;
		int computermark=0;
		do{			
			playertime++;
			System.out.print("Chon(s,p,t) hoac thoat(q): ");
			chon = scan.nextLine();
			if(chon.equals("s"))
			{
				System.out.println("nguoi chon: SCISSOR");
			}
			if(chon.equals("p"))
			{
				System.out.println("nguoi chon: PAPPER");
			}
			if(chon.equals("t"))
			{
				System.out.println("nguoi chon: STONE");
			}
			mayChon = rd.nextInt(3)+1;
			if(chon.equals("q"))
			{
				trangthai=false;
				break;
			}
			if(mayChon==1)
			{
				System.out.println("may chon: " + computermove.SCISSOR.name());
			}
			if(mayChon==2)
			{
				System.out.println("may chon: " + computermove.PAPPER.name());
			}
			if(mayChon==3)
			{
				System.out.println("may chon: " + computermove.STONE.name());
			}
			
			
			//System.out.println("may chon: "+mayChon);
			if((chon.equals("s")&&mayChon==1)||(chon.equals("p")&&mayChon==2)||(chon.equals("t")&&mayChon==3))
			{
				System.out.println("Hoa voi may\n");
			}
			if((chon.equals("s")&&mayChon==2)||(chon.equals("p")&&mayChon==3)||(chon.equals("t")&&mayChon==1))
			{
				System.out.println("Nguoi thang may\n");
				playermark++;
			}
			if((chon.equals("s")&&mayChon==3)||(chon.equals("p")&&mayChon==1)||(chon.equals("t")&&mayChon==2))
			{
				System.out.println("Nguoi thua may\n");
				computermark++;
			}
		}while(trangthai);
		System.out.println("So lan choi: "+playertime);
		System.out.println("So lan nguoi thang: "+playermark);
		System.out.println("So lan may thang: "+computermark);
	}

}
```