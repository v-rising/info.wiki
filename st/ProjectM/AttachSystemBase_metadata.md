Type: ProjectM.AttachSystemBase:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AttachSystemBase/<>c__DisplayClass3_0
		ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _AttachParentIdSystem
		Type: ProjectM.AttachParentIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _IsPersistenceLoading
		Type: System.Boolean
		Offset in Defining Type: 0x20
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
		File Offset 0x04939530
		Ram Offset 0x18493a130
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04939590
		Ram Offset 0x18493a190
		Virtual Method Slot: 13

	Method: GetNameAndPrefabGuid:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x049393D0
		Ram Offset 0x184939fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UpdateDepthRecursively:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04939910
		Ram Offset 0x18493a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: depth
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049394C0
		Ram Offset 0x18493a0c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04939710
		Ram Offset 0x18493a310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 