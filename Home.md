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