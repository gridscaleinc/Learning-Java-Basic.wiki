```
/**
 *
 */
package lesson04;

/**
 * @author gridscale
 *
 */
public class SigmoidFunction {

	/**
	 * @param args
	 */
	public static void main(String[] args) {
		for (int i = -20; i < 20; i++) {
			String sigmoid = String.format("%1.10f", sigmoid(i));
			System.out.println("" + i + "," + sigmoid);
		}
	}

	/**
	 *
	 * @param x
	 * @return
	 */
	private static double sigmoid(double x) {
		return 1 / (1 + Math.pow(Math.E, -x));
	}
}

```