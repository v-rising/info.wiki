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
		File Offset 0x01203430
		Ram Offset 0x181204630
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F83D50
		Ram Offset 0x181f84f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isClient
			Type: System.Boolean
			Default Value: False
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F83910
		Ram Offset 0x181f84b10
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F83A70
		Ram Offset 0x181f84c70
		Virtual Method Slot: 13

	Method: AutoCloseDoorTimer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F83250
		Ram Offset 0x181f84450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: door
			Type: ProjectM.Door
			Default Value: 
	Method: Enable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F83520
		Ram Offset 0x181f84720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Disable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F83340
		Ram Offset 0x181f84540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01F83700
		Ram Offset 0x181f84900
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F83BF0
		Ram Offset 0x181f84df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 