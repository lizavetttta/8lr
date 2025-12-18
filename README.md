public class SimpleBubbleSort {
    
    public static void main(String[] args) {
        int[] numbers = {5, 3, 8, 4, 2};
        
        System.out.println("Исходный массив:");
        printArray(numbers);
        
        bubbleSort(numbers);
        
        System.out.println("\nОтсортированный массив:");
        printArray(numbers);
    }
    
    public static void bubbleSort(int[] arr) {
        int n = arr.length;
        
        
        for (int i = 0; i < n - 1; i++) {
            System.out.println("\nПроход " + (i + 1) + ":");
            
           
            for (int j = 0; j < n - 1 - i; j++) {
                
                
                if (arr[j] > arr[j + 1]) {
                   
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                    
                    System.out.print("  Меняем " + arr[j+1] + " и " + arr[j] + ": ");
                    printArray(arr);
                }
            }
        }
    }
    
    public static void printArray(int[] arr) {
        for (int num : arr) {
            System.out.print(num + " ");
        }
        System.out.println();
    }
}
