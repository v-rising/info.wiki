Type: ProjectM.VampireDownedServerEventSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.VampireDownedServerEventSystem/<>c__DisplayClass1_0
		ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: MAX_ROOT_OWNER_STEPS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010CECE0
		Ram Offset 0x1810cf8e0
		Virtual Method Slot: 13

	Method: TryFindRootOwner:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x010CEEA0
		Ram Offset 0x1810cfaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: depth
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: result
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
		File Offset 0x010CEA70
		Ram Offset 0x1810cf670
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010CF090
		Ram Offset 0x1810cfc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 