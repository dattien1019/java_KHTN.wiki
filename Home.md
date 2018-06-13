Welcome to the java_KHTN wiki!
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