Type: ProjectM.MoveAllItemsBetweenInventoriesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MoveAllItemsBetweenInventoriesSystem/<>c__DisplayClass4_0
		ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>MoveAllItemsJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>MoveAllItemsJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF6EC0
		Ram Offset 0x184cf7ac0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF6F60
		Ram Offset 0x184cf7b60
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
		File Offset 0x04CF6CF0
		Ram Offset 0x184cf78f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForMoveAllItemsJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04CF7170
		Ram Offset 0x184cf7d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 