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
		File Offset 0x049CDF00
		Ram Offset 0x1849ceb00
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049CDF60
		Ram Offset 0x1849ceb60
		Virtual Method Slot: 13

	Method: TryFindIndex:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x049CE270
		Ram Offset 0x1849cee70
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__3_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CE300
		Ram Offset 0x1849cef00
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
		File Offset 0x049CE7E0
		Ram Offset 0x1849cf3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attachParentId
			Type: ProjectM.AttachParentId
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049CDAF0
		Ram Offset 0x1849ce6f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049CE810
		Ram Offset 0x1849cf410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049CE9D0
		Ram Offset 0x1849cf5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 