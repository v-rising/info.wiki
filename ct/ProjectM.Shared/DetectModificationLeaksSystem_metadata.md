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
		File Offset 0x03B5EE30
		Ram Offset 0x183b60030
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B5EED0
		Ram Offset 0x183b600d0
		Virtual Method Slot: 13

	Method: FindAndFixModificationLeaks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05226C90
		Ram Offset 0x185227e90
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
		File Offset 0x029B9240
		Ram Offset 0x1829ba440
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
		File Offset 0x03B5EE90
		Ram Offset 0x183b60090
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x03B5EC30
		Ram Offset 0x183b5fe30
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03B5F040
		Ram Offset 0x183b60240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 