Type: ProjectM.CritterGroupAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: CritterPrefab
		Type: ProjectM.CritterAuthoring
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HasFleeSoundEvent
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FleeSoundEvent
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MinMaxNumberOfSpawnedCritters
		Type: UnityEngine.Vector2Int
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ResetZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ActivationZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: EscapeZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SpawnZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: IsTemporary
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD8450
		Ram Offset 0x182ad9650
		Virtual Method Slot: 4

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
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AD8670
		Ram Offset 0x182ad9870
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD8810
		Ram Offset 0x182ad9a10
		Virtual Method Slot: 65535
