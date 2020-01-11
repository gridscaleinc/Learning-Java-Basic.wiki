## ネイピア数
[By Wikipedia](https://ja.wikipedia.org/wiki/%E3%83%8D%E3%82%A4%E3%83%94%E3%82%A2%E6%95%B0)

```
/**
 *
 */
package lesson01;

import java.math.BigDecimal;

/**
 * 自然対数の底。
 *
 * 自然対数の底はネイピア定数(napier's Constant)とも言います。
 * https://ja.wikipedia.org/wiki/%E3%83%8D%E3%82%A4%E3%83%94%E3%82%A2%E6%95%B0
 * e =
 * @author gridscale
 *
 */
public class LnProgram {
	private static int SCALE_OF_E = 100;
	/**
	 * @param args
	 */
	public static void main(String[] args) {
		BigDecimal e = new BigDecimal(1.0001);

		for (int x = 1000000; x <= 2000000; x = x + 100000) {
			e = napiersConstant(x);
			System.out.println("e = (1 + 1/x) ** x = " + e + ", while x=" + x);
		}

	}

	/**
	 * 自然対数
	 *
	 * スケールを100で計算してみる。
	 *
	 * e = (1 + 1/x)**x;
	 *
	 * @param x
	 * @return
	 */
	public static BigDecimal napiersConstant(int x) {

		// calculate 1 + 1 / x;
		BigDecimal inverseOfX = new BigDecimal(1.0).divide(new BigDecimal(x).setScale(SCALE_OF_E, BigDecimal.ROUND_HALF_UP), SCALE_OF_E, BigDecimal.ROUND_HALF_UP);
		inverseOfX = inverseOfX.add(new BigDecimal(1.0));

		BigDecimal e = inverseOfX;
		for (int i = 1; i <= x; i++) {
			e = e.multiply(inverseOfX).setScale(SCALE_OF_E, BigDecimal.ROUND_HALF_UP);
		}

		return e;
	}

}
```
