# Android OpenGL ES 开发中的Buffer使用



> 为了提高性能，Android OpenGL ES 通常会把顶点，颜色等值放在java.nio包里的buffer类中。

```java
public TuyaMonitorRenderer() {

        if (mVertices == null) {
            mVertices = ByteBuffer.allocateDirect(mVerticesData.length * 4).order(ByteOrder.nativeOrder()).asFloatBuffer();
            mVertices.put(mVerticesData).position(0);
        }
        if (mIndices == null) {
            mIndices = ByteBuffer.allocateDirect(mIndicesData.length * 2).order(ByteOrder.nativeOrder()).asShortBuffer();
            mIndices.put(mIndicesData).position(0);
        }

    }
```



### 简介

java开发中文件读写会经常使用到java.io包，包内包含各种流stream类，将文件或者stream看成一个byte数组，这种方法一般无法指定字节顺序（不同到操作系统Byte Order可能是不同的）。此外，Stream方法是按一个字节一个字节处理的，读写性能不是很好。



java.nio 解决了上述java.io的这些局限，java.nio包含了Buffer，Channel，Charset等，但OpenGl ES 只用到了Buffer，Buffer具有以下特点：

- 允许以内存缓冲区(buffer)的方式来管理一个Buffer 数组，可以整块整块的读写内存区域，并可以指定Byte order.（大头或是小头）。
- 提供了在指定位置读写各种基本数据类型的简便方法如 putInt ,putLong等。
- 可以充分利用JVM提供的各种优化方法以达到和使用Native Code类型的读写性能。
- 可以直接从OS的内存分配空间，这部分空间可以不受Java 的Garbage collector控制。称为Direct buffer.

以上特点说明java.nio中的Buffer提供了更高的访问性能，这也是OpenGL ES使用Buffer类的主要原因。

### 主要方法

Buffer类定义了三个状态变量：position，limit，capacity

- Position: 类似于文件指针，表示下一个可以读写的字节的缺省位置，可以使用函数来重新设置当前的Position。
- Limit： 可以控制当前可以读写的区域，你只可以读写从[0,limit-1]范围内的数组空间，读写超过这个范围将导致抛出异常。
- Capacity: Buffer的容量，表示可以存放的最大字节数，内存分配之后其值保持不变。

通常情况下这些状态变量都是有buffer自动管理的，但也可以使用方法来重新设置这些变量。

```JAVA
public final Bufferlimit(int newLimit)   // 重新设置limit
public final Bufferposition(int newPosition) // 重新设置position
```

此外reset，rewind，mark，clear等在清空Buffer或是恢复Mark位置同时也可修改limit，position等值。

方法：

```java
//get()方法
byte get();
ByteBuffer get( byte dst[] );
ByteBuffer get( byte dst[], int offset, int length );
byte get( int index );

getByte()
getChar()
getShort()
getInt()
getLong()
getFloat()
getDouble()
putByte()
putChar()
putShort()
putInt()
putLong()
putFloat()
putDouble()

// put() 方法
ByteBuffer put(byte b);
ByteBuffer put(byte src[]);
ByteBuffer put(byte src[], int offset, int length);
ByteBuffer put(ByteBuffer src);
ByteBuffer put(int index, byte b);
```



### Buffer

java.nio 包中定义了基类Buffer ，还定义了和各种基本数据类型特定的Buffer类型ByteBuffer, CharBuffer, DoubleBuffer, FloatBuffer, IntBuffer, LongBuffer和ShortBuffer.其中ByteBuffer是其它类型的基础，因为分配内存是通过ByteBuffer的allocate来进行的

```JAVA
public static ByteBuffer allocate(int capacity)
public static ByteBuffer allocateDirect(int capacity)
public static ByteBuffer wrap(byte[] array)
```



通过asXXXBuffer 转为其它类型的Buffer:

```java
public abstract CharBuffer asCharBuffer()
public abstract DoubleBuffer asDoubleBuffer()
public abstract FloatBuffer asFloatBuffer()
public abstract IntBuffer asIntBuffer()
public abstract LongBuffer asLongBuffer()
public abstract ShortBuffer asShortBuffer()
```



> 总结： 以上介绍了Android OpenGL ES相关的Buffer的使用方法。