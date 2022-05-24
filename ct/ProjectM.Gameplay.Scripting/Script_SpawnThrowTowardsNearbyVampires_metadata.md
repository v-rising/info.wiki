Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires/Server

	Field: ThrowPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaximumCount
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OffsetMin
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: OffsetMax
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02514460
		Ram Offset 0x182515660
		Virtual Method Slot: 7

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
		File Offset 0x02514530
		Ram Offset 0x182515730
		Virtual Method Slot: 65535
