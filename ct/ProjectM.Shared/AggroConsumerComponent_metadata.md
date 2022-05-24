Type: ProjectM.AggroConsumerComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: AggroRangeAsset
		Type: ProjectM.AggroRangeAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AlertRangeAsset
		Type: ProjectM.AlertRangeAsset
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AggroSettingsAsset
		Type: ProjectM.AggroSettingsAsset
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxDistanceFromPreCombatPositionOverride
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027AA1D0
		Ram Offset 0x1827ab3d0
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
		File Offset 0x027AA8A0
		Ram Offset 0x1827abaa0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027AA900
		Ram Offset 0x1827abb00
		Virtual Method Slot: 65535
