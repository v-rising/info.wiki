Type: ProjectM.Gameplay.Systems.DoorSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.DoorSystem/<>c__DisplayClass7_0
		ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: IsClient
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DisablingComponents
		Type: Unity.Entities.ComponentTypes
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_20
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Method: get_IsServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008D83B0
		Ram Offset 0x1808d8fb0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008D8380
		Ram Offset 0x1808d8f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isClient
			Type: System.Boolean
			Default Value: False
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008D7F40
		Ram Offset 0x1808d8b40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008D80A0
		Ram Offset 0x1808d8ca0
		Virtual Method Slot: 13

	Method: AutoCloseDoorTimer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x008D7880
		Ram Offset 0x1808d8480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: door
			Type: ProjectM.Door
			Default Value: 
	Method: Enable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x008D7B50
		Ram Offset 0x1808d8750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Disable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x008D7970
		Ram Offset 0x1808d8570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x008D7D30
		Ram Offset 0x1808d8930
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008D8220
		Ram Offset 0x1808d8e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 