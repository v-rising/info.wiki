Type: ProjectM.MapCollisionComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CollidesAgainstMapFlags
		Type: ProjectM.Tiles.MapCollisionFlags
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025926B0
		Ram Offset 0x1825938b0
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
		File Offset 0x02592790
		Ram Offset 0x182593990
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592810
		Ram Offset 0x182593a10
		Virtual Method Slot: 65535
