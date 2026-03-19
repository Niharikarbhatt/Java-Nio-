# Java-Nio-
import java.nio.file.*; class ReadFile {     public static void main(String[] args) throws Exception {         String c = Files.readString(Paths.get("t.txt"));         System.out.println(c);     } }
