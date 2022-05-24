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
		File Offset 0x04B23BE0
		Ram Offset 0x184b247e0
		Virtual Method Slot: 13

	Method: AddConversionEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E994A0
		Ram Offset 0x180e9a0a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B23E00
		Ram Offset 0x184b24a00
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
