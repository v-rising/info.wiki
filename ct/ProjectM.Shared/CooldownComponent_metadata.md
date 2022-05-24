Type: ProjectM.CooldownComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IgnoreCooldownModifier
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UseRandomCooldown
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: MinCooldown
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxCooldown
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D2A3D0
		Ram Offset 0x182d2b5d0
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
		File Offset 0x02D2A4C0
		Ram Offset 0x182d2b6c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
