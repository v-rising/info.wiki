Type: ProjectM.DetectModificationLeaksSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DetectModificationLeaksSystem/<>c__DisplayClass2_0
		ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy

	Field: ModificationReferences
		Type: Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>Destroy_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>Destroy_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FFAC80
		Ram Offset 0x181ffb880
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FFAD20
		Ram Offset 0x181ffb920
		Virtual Method Slot: 13

	Method: FindAndFixModificationLeaks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C52BB0
		Ram Offset 0x181c537b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryFindModificationField:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C56F90
		Ram Offset 0x181c57b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: targetModifiableId
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dataPtr
			Type: System.Byte*
			Default Value: 
		Parameter 3:
			Name: modificationFieldPtr
			Type: TModifiable*
			Default Value: 
		Parameter 4:
			Name: fieldName
			Type: System.String
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FFACE0
		Ram Offset 0x181ffb8e0
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01FFAA80
		Ram Offset 0x181ffb680
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01FFAE90
		Ram Offset 0x181ffba90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 