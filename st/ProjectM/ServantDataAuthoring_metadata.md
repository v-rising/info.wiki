Type: ProjectM.ServantDataAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ServantType
		Type: ProjectM.ServantType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GenderType
		Type: ProjectM.GenderType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ConvertingDuration
		Type: ProjectM.BasicTimerSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConvertCost
		Type: ProjectM.SharedItemRequirementAsset
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RevivingDuration
		Type: ProjectM.BasicTimerSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ReviveCostModifier
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047FEB00
		Ram Offset 0x1847ff700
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
		File Offset 0x047FEE00
		Ram Offset 0x1847ffa00
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047FEE90
		Ram Offset 0x1847ffa90
		Virtual Method Slot: 65535
