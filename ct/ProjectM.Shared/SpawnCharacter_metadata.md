Type: ProjectM.SpawnCharacter:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: User
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CharacterPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: UseCustomSpawnLocation
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CustomSpawnLocation
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x14
		Has Default: False

	Field: SpawnLocationIndex
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FirstTimeSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: FirstTimeSpawnBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PvPProtectionBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PreviousCharacter
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x34
		Has Default: False

	Field: FadeOutEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: HasSpawned
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Field: FrameSpawned
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TimeSpawned
		Type: System.Double
		Offset in Defining Type: 0x50
		Has Default: False

	Field: PostSpawn_Character
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x58
		Has Default: False

	Field: PostSpawn_Coffin
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x60
		Has Default: False

	Field: WaitingForContentHideBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x68
		Has Default: False

	Field: HasDoneFirstSpawnAction
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Customization
		Type: ProjectM.CustomizationFeatures
		Offset in Defining Type: 0x71
		Has Default: False

	Field: CoffinEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x7C
		Has Default: False
