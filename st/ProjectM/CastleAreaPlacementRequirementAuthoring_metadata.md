Type: ProjectM.CastleAreaPlacementRequirementAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: CastleAreaRequirement
		Type: ProjectM.CastleBuilding.Placement.CastleAreaRequirementType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BlockPlacementOnRoads
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: BlockPlacementNearVampires
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: AllowPlaceInObjectsInRepairState
		Type: System.Boolean
		Offset in Defining Type: 0x1E
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047C2530
		Ram Offset 0x1847c3130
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
		File Offset 0x047C2610
		Ram Offset 0x1847c3210
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047C2670
		Ram Offset 0x1847c3270
		Virtual Method Slot: 65535
