
Here is the parcel data definition
```java
@Fields({
//primitive
        @Field(propName = "test_int", type = int.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_long",  type = long.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_byte",  type = byte.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_short",  type = short.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_float", type = float.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_double", type = double.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_boolean", type = boolean.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_char", type = char.class, flags = FLAG_PARCEABLE),
//box
        @Field(propName = "test_Integer", type = Integer.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_Long", type = Long.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_Short", type = Short.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_Byte", type = Byte.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_Float", type = Float.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_Double", type = Double.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_Boolean", type = Boolean.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_Character", type = Character.class, flags = FLAG_PARCEABLE),
//list
        @Field(propName = "test_int_list", type = int.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_LIST),
        @Field(propName = "test_long_list",  type = long.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_LIST),
        @Field(propName = "test_byte_list",  type = byte.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_LIST),
        @Field(propName = "test_short_list",  type = short.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_LIST),
        @Field(propName = "test_float_list", type = float.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_LIST),
        @Field(propName = "test_double_list", type = double.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),
        @Field(propName = "test_boolean_list", type = boolean.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),
        @Field(propName = "test_char_list", type = char.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),

        @Field(propName = "test_Integer_list", type = Integer.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),
        @Field(propName = "test_Long_list", type = Long.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),
        @Field(propName = "test_Short_list", type = Short.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),
        @Field(propName = "test_Byte_list", type = Byte.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_LIST),
        @Field(propName = "test_Float_list", type = Float.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_LIST),
        @Field(propName = "test_Double_list", type = Double.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_LIST),
        @Field(propName = "test_Boolean_list", type = Boolean.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_LIST),
        @Field(propName = "test_Character_list", type = Character.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_LIST),
//array
        @Field(propName = "test_int_array", type = int.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_long_array",  type = long.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_byte_array",  type = byte.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_short_array",  type = short.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_short_array2",  type = short.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_float_array", type = float.class, flags = FLAG_PARCEABLE , complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_double_array", type = double.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_boolean_array", type = boolean.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_char_array", type = char.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),

        @Field(propName = "test_Integer_array", type = Integer.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_Long_array", type = Long.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_Short_array", type = Short.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_Byte_array", type = Byte.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_Float_array", type = Float.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_Double_array", type = Double.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_Boolean_array", type = Boolean.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_Character_array", type = Character.class, flags = FLAG_PARCEABLE,complexType = COMPLEXT_ARRAY),

//String, list , array
        @Field(propName = "test_String", type = String.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_String_array", type = String.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),
        @Field(propName = "test_String_list", type = String.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),
//any object
        @Field(propName = "test_ResultData", type = ResultData.class, flags = FLAG_PARCEABLE),
        @Field(propName = "test_ResultData_list", type = ResultData.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_LIST),
        @Field(propName = "test_ResultData_array", type = ResultData.class, flags = FLAG_PARCEABLE, complexType = COMPLEXT_ARRAY),
})
public interface TestParcelableData extends Parcelable, Serializable{
}

```

And here is the impl class.
```java
public class TestParcelableDataModule_Impl implements TestParcelableDataModule, Parcelable, Serializable {
  public static final Parcelable.Creator<TestParcelableDataModule_Impl> CREATOR = new Parcelable.Creator<TestParcelableDataModule_Impl>() {
    @Override
    public TestParcelableDataModule_Impl createFromParcel(Parcel in) {
      return new TestParcelableDataModule_Impl(in);
    }

    @Override
    public TestParcelableDataModule_Impl[] newArray(int size) {
      return new TestParcelableDataModule_Impl[size];
    }
  };

  private static final long serialVersionUID =  1L;

  private int test_int;

  private long test_long;

  private byte test_byte;

  private short test_short;

  private float test_float;

  private double test_double;

  private boolean test_boolean;

  private char test_char;

  private Integer test_Integer;

  private Long test_Long;

  private Short test_Short;

  private Byte test_Byte;

  private Float test_Float;

  private Double test_Double;

  private Boolean test_Boolean;

  private Character test_Character;

  private List<Integer> test_int_list;

  private List<Long> test_long_list;

  private List<Byte> test_byte_list;

  private List<Short> test_short_list;

  private List<Float> test_float_list;

  private List<Double> test_double_list;

  private List<Boolean> test_boolean_list;

  private List<Character> test_char_list;

  private List<Integer> test_Integer_list;

  private List<Long> test_Long_list;

  private List<Short> test_Short_list;

  private List<Byte> test_Byte_list;

  private List<Float> test_Float_list;

  private List<Double> test_Double_list;

  private List<Boolean> test_Boolean_list;

  private List<Character> test_Character_list;

  private int[] test_int_array;

  private long[] test_long_array;

  private byte[] test_byte_array;

  private short[] test_short_array;

  private short[] test_short_array2;

  private float[] test_float_array;

  private double[] test_double_array;

  private boolean[] test_boolean_array;

  private char[] test_char_array;

  private Integer[] test_Integer_array;

  private Long[] test_Long_array;

  private Short[] test_Short_array;

  private Byte[] test_Byte_array;

  private Float[] test_Float_array;

  private Double[] test_Double_array;

  private Boolean[] test_Boolean_array;

  private Character[] test_Character_array;

  private String test_String;

  private String[] test_String_array;

  private List<String> test_String_list;

  private ResultData test_ResultData;

  private List<ResultData> test_ResultData_list;

  private ResultData[] test_ResultData_array;

  protected TestParcelableDataModule_Impl(Parcel in) {
    this.test_int = in.readInt();
    this.test_long = in.readLong();
    this.test_byte = in.readByte();
    this.test_short = (short)in.readInt();
    this.test_float = in.readFloat();
    this.test_double = in.readDouble();
    this.test_boolean = in.readByte() != 0;
    this.test_char = (char) in.readInt();
    this.test_Integer = (Integer) in.readValue(Integer.class.getClassLoader());
    this.test_Long = (Long) in.readValue(Long.class.getClassLoader());
    this.test_Short = (Short) in.readValue(Short.class.getClassLoader());
    this.test_Byte = (Byte) in.readValue(Byte.class.getClassLoader());
    this.test_Float = (Float) in.readValue(Float.class.getClassLoader());
    this.test_Double = (Double) in.readValue(Double.class.getClassLoader());
    this.test_Boolean = (Boolean) in.readValue(Boolean.class.getClassLoader());
    this.test_Character = (Character) in.readSerializable();
    this.test_int_list = new ArrayList<Integer>();
    in.readList(this.test_int_list, Integer.class.getClassLoader());
    this.test_long_list = new ArrayList<Long>();
    in.readList(this.test_long_list, Long.class.getClassLoader());
    this.test_byte_list = new ArrayList<Byte>();
    in.readList(this.test_byte_list, Byte.class.getClassLoader());
    this.test_short_list = new ArrayList<Short>();
    in.readList(this.test_short_list, Short.class.getClassLoader());
    this.test_float_list = new ArrayList<Float>();
    in.readList(this.test_float_list, Float.class.getClassLoader());
    this.test_double_list = new ArrayList<Double>();
    in.readList(this.test_double_list, Double.class.getClassLoader());
    this.test_boolean_list = new ArrayList<Boolean>();
    in.readList(this.test_boolean_list, Boolean.class.getClassLoader());
    this.test_char_list = new ArrayList<Character>();
    in.readList(this.test_char_list, Character.class.getClassLoader());
    this.test_Integer_list = new ArrayList<Integer>();
    in.readList(this.test_Integer_list, Integer.class.getClassLoader());
    this.test_Long_list = new ArrayList<Long>();
    in.readList(this.test_Long_list, Long.class.getClassLoader());
    this.test_Short_list = new ArrayList<Short>();
    in.readList(this.test_Short_list, Short.class.getClassLoader());
    this.test_Byte_list = new ArrayList<Byte>();
    in.readList(this.test_Byte_list, Byte.class.getClassLoader());
    this.test_Float_list = new ArrayList<Float>();
    in.readList(this.test_Float_list, Float.class.getClassLoader());
    this.test_Double_list = new ArrayList<Double>();
    in.readList(this.test_Double_list, Double.class.getClassLoader());
    this.test_Boolean_list = new ArrayList<Boolean>();
    in.readList(this.test_Boolean_list, Boolean.class.getClassLoader());
    this.test_Character_list = new ArrayList<Character>();
    in.readList(this.test_Character_list, Character.class.getClassLoader());
    this.test_int_array = in.createIntArray();
    this.test_long_array = in.createLongArray();
    this.test_byte_array = in.createByteArray();
    int[] arr = in.createIntArray();
    if (arr == null) {
      this.test_short_array = null;
    } else {
      final int size = arr.length;
      this.test_short_array = new short[size];
      for(int i= 0 ; i < size ; i++) {
        this.test_short_array[i] = (short)arr[i];
      }
    }
    arr = in.createIntArray();
    if (arr == null) {
      this.test_short_array2 = null;
    } else {
      final int size = arr.length;
      this.test_short_array2 = new short[size];
      for(int i= 0 ; i < size ; i++) {
        this.test_short_array2[i] = (short)arr[i];
      }
    }
    this.test_float_array = in.createFloatArray();
    this.test_double_array = in.createDoubleArray();
    this.test_boolean_array = in.createBooleanArray();
    this.test_char_array = in.createCharArray();
    this.test_Integer_array = (Integer[])in.readArray(Integer[].class.getClassLoader());
    this.test_Long_array = (Long[])in.readArray(Long[].class.getClassLoader());
    this.test_Short_array = (Short[])in.readArray(Short[].class.getClassLoader());
    this.test_Byte_array = (Byte[])in.readArray(Byte[].class.getClassLoader());
    this.test_Float_array = (Float[])in.readArray(Float[].class.getClassLoader());
    this.test_Double_array = (Double[])in.readArray(Double[].class.getClassLoader());
    this.test_Boolean_array = (Boolean[])in.readArray(Boolean[].class.getClassLoader());
    this.test_Character_array = (Character[])in.readArray(Character[].class.getClassLoader());
    this.test_String = in.readString();
    this.test_String_array = in.createStringArray();
    this.test_String_list = in.createStringArrayList();
    this.test_ResultData = in.readParcelable(ResultData.class.getClassLoader());
    this.test_ResultData_list = in.createTypedArrayList(ResultData.CREATOR);
    this.test_ResultData_array = in.createTypedArray(ResultData.CREATOR);
  }

  public TestParcelableDataModule_Impl() {
  }

  @Override
  public int describeContents() {
    return 0;
  }

  @Override
  public void writeToParcel(Parcel dest, int flags) {
    dest.writeInt(this.test_int);
    dest.writeLong(this.test_long);
    dest.writeByte(this.test_byte);
    dest.writeInt(this.test_short);
    dest.writeFloat(this.test_float);
    dest.writeDouble(this.test_double);
    dest.writeByte(this.test_boolean ? (byte) 1 : (byte) 0);
    dest.writeInt(this.test_char);
    dest.writeValue(this.test_Integer);
    dest.writeValue(this.test_Long);
    dest.writeValue(this.test_Short);
    dest.writeValue(this.test_Byte);
    dest.writeValue(this.test_Float);
    dest.writeValue(this.test_Double);
    dest.writeValue(this.test_Boolean);
    dest.writeSerializable(this.test_Character);
    dest.writeList(this.test_int_list);
    dest.writeList(this.test_long_list);
    dest.writeList(this.test_byte_list);
    dest.writeList(this.test_short_list);
    dest.writeList(this.test_float_list);
    dest.writeList(this.test_double_list);
    dest.writeList(this.test_boolean_list);
    dest.writeList(this.test_char_list);
    dest.writeList(this.test_Integer_list);
    dest.writeList(this.test_Long_list);
    dest.writeList(this.test_Short_list);
    dest.writeList(this.test_Byte_list);
    dest.writeList(this.test_Float_list);
    dest.writeList(this.test_Double_list);
    dest.writeList(this.test_Boolean_list);
    dest.writeList(this.test_Character_list);
    dest.writeIntArray(this.test_int_array);
    dest.writeLongArray(this.test_long_array);
    dest.writeByteArray(this.test_byte_array);
    if (test_short_array == null) {
      dest.writeIntArray(null);
    } else {
      final int size = test_short_array.length;
      int[] arr = new int[size];
      for(int i= 0 ; i < size ; i++) {
        arr[i] = this.test_short_array[i];
      }
      dest.writeIntArray(arr);
    }
    if (test_short_array2 == null) {
      dest.writeIntArray(null);
    } else {
      final int size = test_short_array2.length;
      int[] arr = new int[size];
      for(int i= 0 ; i < size ; i++) {
        arr[i] = this.test_short_array2[i];
      }
      dest.writeIntArray(arr);
    }
    dest.writeFloatArray(this.test_float_array);
    dest.writeDoubleArray(this.test_double_array);
    dest.writeBooleanArray(this.test_boolean_array);
    dest.writeCharArray(this.test_char_array);
    dest.writeArray(this.test_Integer_array);
    dest.writeArray(this.test_Long_array);
    dest.writeArray(this.test_Short_array);
    dest.writeArray(this.test_Byte_array);
    dest.writeArray(this.test_Float_array);
    dest.writeArray(this.test_Double_array);
    dest.writeArray(this.test_Boolean_array);
    dest.writeArray(this.test_Character_array);
    dest.writeString(this.test_String);
    dest.writeStringArray(this.test_String_array);
    dest.writeStringList(this.test_String_list);
    dest.writeParcelable(this.test_ResultData, flags);
    dest.writeTypedList(this.test_ResultData_list);
    dest.writeTypedArray(this.test_ResultData_array, flags);
  }

/**
  code is so much.  Here just bypass all get and set methods. 
*/
//...... 


 


```