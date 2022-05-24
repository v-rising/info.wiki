Type: ProjectM.Pathfinding.PathRequestDestroySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Pathfinding.PathRequestDestroySystem/<>c__DisplayClass4_0
		ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: MAX_FRAMES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BB5E10
		Ram Offset 0x183bb6a10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BB5E60
		Ram Offset 0x183bb6a60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BB5EA0
		Ram Offset 0x183bb6aa0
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
		File Offset 0x03BB5BE0
		Ram Offset 0x183bb67e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03BB6090
		Ram Offset 0x183bb6c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000043$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03BB5B90
		Ram Offset 0x183bb6790
		Virtual Method Slot: 65535
