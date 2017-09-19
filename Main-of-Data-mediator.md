# Features
=======================================

auto generate code for data/entity on java or android platform  which uses annotation processing to 
generate code for you.

* auto generate interface and impl class which can implements Serializable and Parcelable(android).
* auto generate set , get methods and toString for data.
* Field: support generate field annoattion for 'Google-Gson'.
* Field: support multi type , primitive and with it's box. String, and any object type. The sample as Array and List.
* Field: support multi scope. like: Reset, Copy, Snap, Share, Parcelable.
* support depend or extends another data module. (extends only support one.)
* auto generate proxy(medaitor) class for listen the data change. 
* double bind for android. 
* support chain call. eg:
```java
 DataMediator<StudentModule> mediator = DataMediatorFactory.createDataMediator(StudentModule.class);    
        mediator.getDataProxy()
                .setName(null)
                .setAge(0)
                .setId(0);

        mediator.getData().setName(null)
                .setAge(0)
                .setId(0);
```

Will support
* data cache (doing).

# Quick start.
- 1, add apt to your root project.
```java
 classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
```
- 2, in app module. add apt plguin.
```java
apply plugin: 'com.neenbedankt.android-apt'
```
- 3, add dependencies.
```java
dependencies {
    //......
    compile 'com.heaven7.java.data.mediator:data-mediator:<see release>'
    compile 'com.heaven7.java.data.mediator.annotation:data-mediator-annotations:<see release>'
    apt 'com.heaven7.java.data.mediator.compiler:data-mediator-compiler:<see release>'
    apt 'com.squareup:javapoet:1.9.0'
    
    // if you need gson annotation。please add dependencies for gson。like
    compile "com.google.code.gson:gson:2.7"
}
```
- 4, start define your data module.
let we think if we want define a student which has properties of 'age', 'name','id' .
and need to implements 'Serializable' and 'Parcelable'.
here is the simple define demo:
```java
@Fields({
        @Field(propName = "age" , type = int.class, flags = FLAGS_ALL_SCOPES),
        @Field(propName = "name" , type = String.class, flags = FLAGS_ALL_SCOPES),
        @Field(propName = "id" , type = long.class, flags = FLAGS_ALL_SCOPES),
})
public interface Student extends Serializable, Parcelable{
}
```
- 5, click the toolbar icon of android studio.
 ![make project](https://github.com/LightSun/data-mediator/blob/master/res/as_make_project.png)
 then it will auto generate code.

- 6, sample of Student(StudentModule). comese from [TestDoubleBindActivity](https://github.com/LightSun/data-mediator/blob/master/Data-mediator-demo/app/src/main/java/com/heaven7/data/mediator/demo/activity/TestDoubleBindActivity.java)）
```java
/**
 * double bind demo
 */
public class TestDoubleBindActivity extends AppCompatActivity {

    @BindView(R.id.tv_desc)
    TextView mTv_desc;

    DataMediator<StudentModule> mMediator;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ButterKnife.bind(this);

        //create mediator for data module
        mMediator = DataMediatorFactory.createDataMediator(StudentModule.class);
        //double bind
        DoubleBindUtil.bindDouble(mMediator, mTv_desc, "name");

        mMediator.getDataProxy().setName("heaven7");
    }

//set text for 'TextView' and it will auto change property of module data.
    @OnClick(R.id.bt_set_text_on_TextView)
    public void onClickSetTextOnTextView(View v){
        mTv_desc.setText("set by set_text_on_TextView");
    }

//set the property of data . it will auto change the text of 'TextView'
    @OnClick(R.id.bt_set_text_on_mediator)
    public void onClickSetTextOnMediator(View v){
        mMediator.getDataProxy().setName("set_text_on_mediator");
    }

}
```


For documentation and additional information see [the wiki](https://github.com/LightSun/data-mediator/wiki).




