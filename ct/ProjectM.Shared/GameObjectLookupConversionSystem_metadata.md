Type: ProjectM.GameObjectLookupConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Nested Types:
		ProjectM.GameObjectLookupConversionSystem/<>c__5`1

	Field: GameObjectToConversionEntity
		Type: System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,Unity.Entities.Entity>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DstEntityToGameObject
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Terrain
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029E1080
		Ram Offset 0x1829e2280
		Virtual Method Slot: 13

	Method: AddConversionEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028A7AA0
		Ram Offset 0x1828a8ca0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029E12A0
		Ram Offset 0x1829e24a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
