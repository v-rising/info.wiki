Type: ProjectM.UI.PreviewPlacementSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.PreviewPlacementSystem/<>c__DisplayClass0_0
		ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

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
		File Offset 0x02783C20
		Ram Offset 0x182784e20
		Virtual Method Slot: 13

	Method: GetEditedEntityOrNull:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02783A00
		Ram Offset 0x182784c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DrawDebugShapes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027837F0
		Ram Offset 0x1827849f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: previewBuffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: editingEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02783A90
		Ram Offset 0x182784c90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02783E30
		Ram Offset 0x182785030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 