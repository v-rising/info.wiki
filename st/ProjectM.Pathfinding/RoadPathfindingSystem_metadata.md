Type: ProjectM.Pathfinding.RoadPathfindingSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Pathfinding.RoadPathfindingSystem/RoadPathfindingJob

	Field: _RoadPathGraphSystem
		Type: ProjectM.Pathfinding.WorldRoadGraphSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PathfindingQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BBA680
		Ram Offset 0x183bbb280
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BBA7B0
		Ram Offset 0x183bbb3b0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
