Type: ProjectM.DynamicCollisionComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Immobile
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AgainstUnits
		Type: ProjectM.DynamicCollisionSettingsAuthoring
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AgainstPlayers
		Type: ProjectM.DynamicCollisionSettingsAuthoring
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F5450
		Ram Offset 0x1824f6650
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
		File Offset 0x024F5610
		Ram Offset 0x1824f6810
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
