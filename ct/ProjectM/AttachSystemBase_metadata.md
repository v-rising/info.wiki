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
		File Offset 0x022D2A40
		Ram Offset 0x1822d3c40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022D2AA0
		Ram Offset 0x1822d3ca0
		Virtual Method Slot: 13

	Method: GetNameAndPrefabGuid:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x022D28E0
		Ram Offset 0x1822d3ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UpdateDepthRecursively:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022D2E20
		Ram Offset 0x1822d4020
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x022D29D0
		Ram Offset 0x1822d3bd0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022D2C20
		Ram Offset 0x1822d3e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 