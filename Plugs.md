## Cosmos gen3 plug template

_Feel free to propose changes_

### @valentinbreiz from @ascpixi proposition
```csharp
using System.IO;

namespace Cosmos.Plugs;

[Plug(typeof(System.IO.FileStream))]
public class FileStream
{
    /* Add private static fields to plugged class */
    [Expose]
    private static ulong _privateStaticField;

    /* Add private fields to plugged class */
    [Expose]
    private ulong _privateInstanceField;

    /* Add private static methods to plugged class */
    [Expose]
    private static void PrivateStaticMethod()
    {
    }

    /* Add private objects methods to plugged class */
    [Expose]
    private static void PrivateInstanceMethod(FileStream aThis)
    {
        aThis.WriteByte('a');
    }

    /* Assembly plug for System.IO.FileStream.WriteByte */
    [NativePlug("native_writebyte")]
    public static void WriteByte(FileStream aThis, byte b);

    /* Plug field IL getter */
    [Plug]
    public static long get_classPrivateField()
    {
        return _privateInstanceField;
    }

    /* Plug field IL setter */
    [Plug]
    public static void set_classPrivateField()
    {
        _privateInstanceField = 0;
    }

    /* Plug non static method with aThis to access fields */
    [Plug]
    public static long Seek(FileStream aThis, long offset, SeekOrigin origin)
    {
        PrivateMethod();
        _privateInstanceField = 0;
        aThis.WriteByte('a');
        // ...
    }

    /* Plug static method */
    [Plug]
    public static long StaticMethod()
    {

    }

    /* Access private fields from plugged class */
    [Plug]
    public static long AccessFieldsMethod(FileStream aThis, [FieldAccess(Name = "classPrivateField")] long classPrivateField)
    {
        classPrivateField = 0;
    }
}
```