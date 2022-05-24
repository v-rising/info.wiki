Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DestroyedEntities
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: NumOfDestroyedEntitiesThisFrame
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02944390
		Ram Offset 0x182945590
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02944480
		Ram Offset 0x182945680
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029444C0
		Ram Offset 0x1829456c0
		Virtual Method Slot: 13

	Method: UpdateDestroyedEntities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02944500
		Ram Offset 0x182945700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: destroyedEntities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
