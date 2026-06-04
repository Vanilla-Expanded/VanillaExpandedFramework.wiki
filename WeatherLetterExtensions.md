[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weather-Def-Extensions)

WeatherLetterExtensions allows a weather to send a letter when starting. 

```c#
      public LetterDef letterDef;
      public string letterTitle;
      public string letterText;
```

# How do I use this code?

Add it to the `<modExtensions>` tag of your WeatherDef. Here is an example of use:

```xml
<li Class="VEF.Weathers.WeatherLetterExtensions">
  <letterDef>NeutralEvent</letterDef>
  <letterTitle>Hail</letterTitle>
  <letterText>Pellets of frozen rain fall from cumulonimbus clouds. Any person or creature not under the
 roof risks getting injured by them.</letterText>
</li>
```