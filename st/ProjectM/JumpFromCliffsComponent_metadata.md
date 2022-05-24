Type: ProjectM.JumpFromCliffsComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: JumpDownTravelSpell
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: JumpUpBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CheckAgainstMapFlags
		Type: ProjectM.Tiles.MapCollisionFlags
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DB550
		Ram Offset 0x1849dc150
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DB6F0
		Ram Offset 0x1849dc2f0
		Virtual Method Slot: 65535
