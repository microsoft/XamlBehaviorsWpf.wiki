CallMethodAction represents an action which, when triggered, calls a method on a specified object.

Using this Behavior allows the specified `MethodName` to be called on `TargetObject`.

## SampleCode:

### XAML
```xml
<Button x:Name="button">
  <Behaviors:Interaction.Triggers>
    <Behaviors:EventTrigger EventName="Click" SourceObject="{Binding ElementName=button}">
      <Behaviors:CallMethodAction TargetObject="{Binding}" MethodName="IncrementCount"/>
    </Behaviors:EventTrigger>
  </Behaviors:Interaction.Triggers>
</Button>
```

### C&#35;
```cs
public int Count { get; set; }

public event PropertyChangedEventHandler PropertyChanged;

public void IncrementCount()
{
  Count++;
  OnPropertyChanged(nameof(Count));
}

private void OnPropertyChanged(string propertyName)
{
  PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```