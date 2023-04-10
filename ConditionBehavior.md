ConditionBehavior attaches to a trigger and controls the conditions on which to fire the actions.

This behavior blocks an action from occurring if the specified `Condition` returns false.

## SampleCode
### XAML
```xml
<Button x:Name="Button">
  <Behaviors:Interaction.Triggers>
    <Behaviors:EventTrigger EventName="Click" SourceObject="{Binding ElementName=Button}">
      <b:Interaction.Behaviors>
        <b:ConditionBehavior>
          <b:ConditionalExpression>
            <b:ComparisonCondition LeftOperand="{Binding Path=Items.Count, ElementName=TabControl}" RightOperand="0" />
          </b:ConditionalExpression>
        </b:ConditionBehavior>
      </b:Interaction.Behaviors>
      <Behaviors:ChangePropertyAction TargetObject="{Binding ElementName=DataTriggerRectangle}" PropertyName="Fill" Value="LightYellow"/>
    </Behaviors:EventTrigger>
  </Behaviors:Interaction.Triggers>
</Button>
```