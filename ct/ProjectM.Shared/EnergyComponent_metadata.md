Type: ProjectM.EnergyComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MaxEnergy
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GainPerSecond
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B69AB0
		Ram Offset 0x183b6acb0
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
		File Offset 0x03B69BF0
		Ram Offset 0x183b6adf0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B69C50
		Ram Offset 0x183b6ae50
		Virtual Method Slot: 65535
