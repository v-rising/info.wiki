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
		File Offset 0x010E24F0
		Ram Offset 0x1810e30f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E25E0
		Ram Offset 0x1810e31e0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E2620
		Ram Offset 0x1810e3220
		Virtual Method Slot: 13

	Method: UpdateDestroyedEntities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E2660
		Ram Offset 0x1810e3260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: destroyedEntities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
