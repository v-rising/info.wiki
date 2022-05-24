Type: ProjectM.Network.TimeoutSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.TimeoutSystem/<>c__DisplayClass3_0
		ProjectM.Network.TimeoutSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _EntitiesToDisable
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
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
		File Offset 0x04BC9520
		Ram Offset 0x184bca120
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BC9580
		Ram Offset 0x184bca180
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BC95C0
		Ram Offset 0x184bca1c0
		Virtual Method Slot: 13

	Method: DisableRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BC9060
		Ram Offset 0x184bc9c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DisableEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BC8F50
		Ram Offset 0x184bc9b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04BC92F0
		Ram Offset 0x184bc9ef0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BC9830
		Ram Offset 0x184bca430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002B86$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BC92A0
		Ram Offset 0x184bc9ea0
		Virtual Method Slot: 65535
