Welcome to the hello-java wiki!
package nio;

import java.nio.ByteBuffer;

public class test_nio {
public static void main(String[] args) {
	String str="abcde";
	ByteBuffer buf= ByteBuffer.allocate(1000);
	System.out.println("allocate----");
	System.out.println(buf.position());
	System.out.println(buf.limit());
	System.out.println(buf.capacity() );
	buf.put(str.getBytes());
	System.out.println("put------");
	System.out.println(buf.position());
	System.out.println(buf.limit());
	System.out.println(buf.capacity());
	buf.flip();
	System.out.println("put----");
	System.out.println(buf.position());
	System.out.println(buf.limit());
	System.out.println(buf.capacity());
	byte[] dst=new byte[ buf.limit()];
	buf.get(dst);
	System.out.println("get----");
	System.out.println(buf.position());
	System.out.println(buf.limit());
	System.out.println(buf.capacity());
	buf.clear();
	System.out.println("清空----");
	System.out.println(buf.position());
	System.out.println(buf.limit());
	System.out.println(buf.capacity());
	System.out.println((char)buf.get());
	}
}
