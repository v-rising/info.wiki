Type: ProjectM.DetachSystemBase:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DetachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.DetachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _AttachParentIdSystem
		Type: ProjectM.AttachParentIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ReturnIdQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0242DD80
		Ram Offset 0x18242ef80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0242DDE0
		Ram Offset 0x18242efe0
		Virtual Method Slot: 13

	Method: TryFindIndex:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0242E0F0
		Ram Offset 0x18242f2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: linkedEntities
			Type: Unity.Collections.NativeArray`1<ProjectM.AttachedBuffer>
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__3_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0242E180
		Ram Offset 0x18242f380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: attached
			Type: ProjectM.Attached
			Default Value: 
	Method: <OnUpdate>b__3_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0242E660
		Ram Offset 0x18242f860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attachParentId
			Type: ProjectM.AttachParentId
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0242D970
		Ram Offset 0x18242eb70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0242E690
		Ram Offset 0x18242f890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0242E850
		Ram Offset 0x18242fa50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 