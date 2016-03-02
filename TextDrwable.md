
###TextDrawable 
This light-weight library provides images with letter/text like the Gmail app. It extends the `Drawable` class thus can be used with existing/custom/network `ImageView` classes.

<p align="center"><img src ="https://github.com/amulyakhare/TextDrawable/blob/master/screens/screen1-material.png" width="350"/>
<img src ="https://github.com/amulyakhare/TextDrawable/blob/master/screens/screen2-material.png" width="350"/>
</p>

###How to use

#### install from Nuget

`Install-Package Android.Ui.TextDrawable`


####1. Create simple tile:

<p align="center"><img src ="https://github.com/amulyakhare/TextDrawable/blob/master/screens/screen3.png"/>
</p>

```xml
<ImageView android:layout_width="60dp"
	       android:layout_height="60dp"
	       android:id="@+id/image_view"/>
```
**Note:** Specify width/height for the `ImageView` and the `drawable` will auto-scale to fit the size.
```c#
var  drawable = TextDrawable.TextDrwableBuilder.BuildRect(text, RandomColor)  

ImageView image = FindViewById<ImageView >(Resource.Id.image_view);
image.SetImageDrawable(drawable);
```

####2. Create rounded corner or circular tiles:

<p align="center"><img src ="https://github.com/amulyakhare/TextDrawable/blob/master/screens/screen6.png"/>
</p>

```c#
var drawable1 = TextDrawable.TextDrwableBuilder.BuildRoundRect(text, RandomColor, ToPx(10)); //radius in pixel

var drawable2 = TextDrawable.TextDrwableBuilder.BuildRound(text, RandomColor);
```

####3. Add border:

<p align="center"><img src ="https://github.com/amulyakhare/TextDrawable/blob/master/screens/screen5.png"/>
</p>

```c#
TextDrawable drawable = TextDrawable.TextDrwableBuilder.BeginConfig()
                    .WithBorder(4) /* thickness in px */
                    .WithBorderColor(Color.Transparent)/*defult color transparent
                .EndConfig()
                .BuildRoundRect("A", Color.RED, 10);
```

####4. Modify font style:

```c#
TextDrawable drawable = TextDrawable.TextDrwableBuilder.BeginConfig()
                .UseFont(Typeface.Default)
                .FontSize(ToPx(15))
                .TextColor(RandomColor)
                .Bold()
                .EndConfig()
                .BuildRect(text, Color.DarkGray);
```

####5. Mutiple drwables with same configuraion

```c#
 var leftText = "I";
 var rightText = "J";

var builder =TextDrawable.TextDrwableBuilder.BeginConfig().Width(ToPx(29)).WithBorder(ToPx(2)).EndConfig().Rect();
var left = builder.Build(leftText, RandomColor);
var right = builder.Build(rightText, RandomColor);
            Drawable[] layerList =`
            {
                new InsetDrawable(left, 0, 0, ToPx(31), 0),
                new InsetDrawable(right, ToPx(31), 0, 0, 0)
            };
           return new LayerDrawable(layerList);
```
####6. Specify the width / height:

```xml
<ImageView android:layout_width="wrap_content"
	       android:layout_height="wrap_content"
	       android:id="@+id/image_view"/>
```
**Note:**  The `ImageView` could use `wrap_content` width/height. You could set the width/height of the `drawable` using code.

```c#
var drawable = TextDrawable.TextDrwableBuilder.BeginConfig()		
					.Width(60)  // width in px
					.Height(60) // height in px
				.EndConfig()
                .BuildRect("A", Color.RED);

ImageView image = FindViewById<ImageView >(Resource.Id.image_view);
image.SetImageDrawable(drawable);

```

**7. Draw icons** 

```c#
var  drawable = TextDrawable.TextDrwableBuilder.BuildRect(drwableicon, RandomColor)  

ImageView image = FindViewById<ImageView >(Resource.Id.image_view);`
image.SetImageDrawable(drawable);
```

####8. Other features:

1. Mix-match with other drawables. Use it in conjunction with `LayerDrawable`, `InsetDrawable`, `AnimationDrawable`, `TransitionDrawable` etc.

2. Compatible with other views (not just `ImageView`). Use it as background drawable, compound drawable for `TextView`, `Button` etc.

3. Use multiple letters or `unicode` characters to create interesting tiles. 

<p align="center"><img src ="https://github.com/amulyakhare/TextDrawable/blob/master/screens/screen7.png" width="350"/></p>