# How to Group Nodes and Connectors in a Blazor Diagram

## Project Overview
This sample demonstrates how to group nodes and connectors in the Syncfusion [Blazor Diagram](https://www.syncfusion.com/blazor-components/blazor-diagram) component. It shows how to create a group dynamically, update the group position, add annotations to a group, and create a nested group.

## Features
- Uses the Syncfusion Blazor `SfDiagramComponent` to display nodes, connectors, and groups.
- Creates four nodes and three connectors (orthogonal and bezier) with arrow decorators.
- Defines `Group1` as a `NodeGroup` that contains `node1`, `node2`, `node3`, and the three connectors, with a group annotation.
- Defines `Group2` as a nested `NodeGroup` that contains `Group1` and `node4`.
- The **Create Group** button adds `Group1` to the diagram's `Nodes` collection.
- The **Update Position** button changes the `OffsetX` and `OffsetY` of `Group1` at runtime.

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 or Visual Studio Code
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/how-to-group-nodes-and-connectors-in-a-blazor-diagram.git
```
### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the project file:

   `BlazorApp_Diagram.csproj`

3. Restore the NuGet packages by rebuilding the project.
4. Set the startup project to:

   `BlazorApp_Diagram`

5. Build the project.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the nodes, connectors, and groups are displayed in the Blazor Diagram.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd how-to-group-nodes-and-connectors-in-a-blazor-diagram
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the nodes, connectors, and groups are displayed in the Blazor Diagram.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Diagram grouping documentation](https://blazor.syncfusion.com/documentation/diagram/group)
- Online demo: [Blazor Diagram example](https://blazor.syncfusion.com/demos/diagramcomponent/flowchart?theme=fluent)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
