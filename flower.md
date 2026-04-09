public class NarcissisticNumber {
    public static void main(String[] args) {
        // 遍历所有3位数
        for (int num = 100; num < 1000; num++) {
            // 提取个位、十位、百位
            int hundreds = num / 100;
            int tens = (num / 10) % 10;
            int units = num % 10;
            
            // 判断是否为水仙花数
            if (Math.pow(hundreds, 3) + Math.pow(tens, 3) + Math.pow(units, 3) == num) {
                System.out.println(num);
            }
        }
    }
}
modified fiel
