Type: ProjectM.Script_BloodBuff_Rogue_MountDamageBonus:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MinMountDamageIncrease
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxMountDamageIncrease
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D3CE90
		Ram Offset 0x180d3da90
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
		File Offset 0x00D3CF10
		Ram Offset 0x180d3db10
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
