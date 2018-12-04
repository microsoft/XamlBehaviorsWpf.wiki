RemoveElementAction causes some FrameworkElement to be removed when it is triggered.

This behavior removes the element specified by `TargetObject` or `TargetName`.

## SampleCode
### Xaml
```xml
<Rectangle x:Name="Rectangle" />
<Button>
  <Behaviors:Interaction.Triggers>
    <Behaviors:EventTrigger EventName="Click">
      <Behaviors:RemoveElementAction TargetName="Rectangle" />
    </Behaviors:EventTrigger>
  </Behaviors:Interaction.Triggers>
</Button>
```