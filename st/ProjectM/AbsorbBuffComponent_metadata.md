Type: ProjectM.AbsorbBuffComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IsSiegeWeaponBuff
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StackIncreaseCap
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: StackIncreaseCapModifier
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxHealthIncreaseCap
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxHealthCapModifier
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AbsorbCapMode
		Type: ProjectM.AbsorbCapMode
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AbsorbCap
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: StackIncreaseAbsorb
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: StackIncreaseAbsorbModifier
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: AbsorbModifier
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04947A40
		Ram Offset 0x184948640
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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04947BA0
		Ram Offset 0x1849487a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04947C20
		Ram Offset 0x184948820
		Virtual Method Slot: 65535
