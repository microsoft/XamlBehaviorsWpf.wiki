# Introduction

## work in progress

XAML Behaviors is an easy-to-use means of adding common and reusable interactivity to your WPF applications with minimal code. Use of XAML Behaviors is governed by the MIT License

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

 - [Report a bug or ask a question](https://github.com/Microsoft/XamlBehaviors/issues)
 - [Contribute](https://github.com/Microsoft/XamlBehaviors/wiki/Contribute-to-XAML-Behaviors)
 - [License](http://opensource.org/licenses/MIT)

Code Example
------------
For an example of using Behaviors in an application, here is a snippet of XAML:
```xml
<Button>
    <Interactivity:Interaction.Behaviors>
        <Core:EventTriggerBehavior EventName="Click">
            <Core:ChangePropertyAction PropertyName="Background">
                <Core:ChangePropertyAction.Value>
                    <SolidColorBrush Color="Red"/>
                </Core:ChangePropertyAction.Value>
            </Core:ChangePropertyAction>
        </Core:EventTriggerBehavior>
    </Interactivity:Interaction.Behaviors>
</Button>
```
Using Behaviors SDK
-------------------
The [documentation](https://github.com/Microsoft/XamlBehaviors/wiki) explains how to install Visual Studio, add the XAML Behaviors NuGet package to your project, and get started using the API.

Building Behaviors from Source
------------------------------
**What You Need**

 - [Visual Studio 2019 preview 1](https://www.visualstudio.com/features/windows-apps-games-vs) w/ Update 1

**Clone the Repository**

-Go to 'View' -> 'Team Explorer' -> 'Local Git Repositories' -> 'Clone'
-Add the XAML Behaviors repository URL (https://github.com/Microsoft/XamlBehaviors) and hit 'Clone'
 

**Build and Create Managed XAML Behaviors NuGet**
 
 - Open the "BehaviorsSDKManaged.sln" solution in Visual Studio
 - Change Build Configuration to Release
 - Build [Ctrl + B]
 - Install the latest NuGet command-line tool by running **scripts/download-nuget.cmd**
 - Run **scripts/CreateManagedNuGet.cmd** 