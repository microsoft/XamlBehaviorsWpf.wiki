# Introduction

XAML Behaviors for WPF is an easy-to-use means of adding common and reusable interactivity to your WPF applications with minimal code. Use of XAML Behaviors for WPF is governed by the MIT License

Getting Started
-------------------
 **Where to get it**

 - NuGet package [Microsoft.Xaml.Behaviors.Wpf](https://www.nuget.org/packages/Microsoft.Xaml.Behaviors.Wpf/)
 - [Source Code](https://github.com/Microsoft/XamlBehaviorsWpf)

**Resources**

 - [Documentation](https://github.com/Microsoft/XamlBehaviorsWpf/wiki)
 - [Samples](https://github.com/Microsoft/XamlBehaviorsWpf/tree/master/samples/XAMLBehaviorsSample)
 - [Changelog](https://github.com/Microsoft/XamlBehaviorsWpf/wiki/Changelog)
 - [![Join the chat at https://gitter.im/Microsoft/XamlBehaviors](https://badges.gitter.im/Microsoft/XamlBehaviors.svg)](https://gitter.im/Microsoft/XamlBehaviors?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

**More Info**

 - [Report a bug or ask a question](https://github.com/Microsoft/XamlBehaviorsWpf/issues)
 - [Contribute](https://github.com/Microsoft/XamlBehaviorsWpf/wiki/Contribute-to-XAML-Behaviors)
 - [License](http://opensource.org/licenses/MIT)

Code Example
------------
For an example of using Behaviors in an application, here is a snippet of XAML:
```xml
<Rectangle Fill="Blue"
           Width="100"
           Height="100"
           xmlns:behaviors="http://schemas.microsoft.com/xaml/behaviors">
    <behaviors:Interaction.Triggers>
        <behaviors:EventTrigger EventName="MouseLeftButtonDown">
            <behaviors:ChangePropertyAction PropertyName="Fill">
                <behaviors:ChangePropertyAction.Value>
                    <SolidColorBrush Color="Red"/>
                </behaviors:ChangePropertyAction.Value>
            </behaviors:ChangePropertyAction>
        </behaviors:EventTrigger>
    </behaviors:Interaction.Triggers>
</Rectangle>
```
Using Behaviors SDK
-------------------
The [documentation](https://github.com/Microsoft/XamlBehaviorsWpf/wiki) explains how to install Visual Studio, add the XAML Behaviors NuGet package to your project, and get started using the API.

Building Behaviors from Source
------------------------------
**What You Need**

 - [Visual Studio 2019 preview 1](https://www.visualstudio.com/features/windows-apps-games-vs) w/ Update 1

**Clone the Repository**

 - Go to 'View' -> 'Team Explorer' -> 'Local Git Repositories' -> 'Clone'
 - Add the XAML Behaviors repository URL (https://github.com/Microsoft/XamlBehaviorsWpf) and hit 'Clone'

**Build and Create Managed XAML Behaviors NuGet**
 
 - Open a Visual Studio developer command prompt
 - Navigate to the Xaml Behaviors for Wpf repository
 - Run msbuild src\Microsoft.Xaml.Behaviors\Microsoft.Xaml.Behaviors.csproj /t:Pack

## Contributing
This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.