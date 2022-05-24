Type: ProjectM.CharacterHUD:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CacheFlag
		Type: ProjectM.HUDShowFlag
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Name
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x4
		Has Default: False

	Field: PrefabType
		Type: ProjectM.CharacterHUDEntryType
		Offset in Defining Type: 0x44
		Has Default: False

	Field: BloodPrefabType
		Type: ProjectM.CharacterHUDEntryType
		Offset in Defining Type: 0x45
		Has Default: False

	Field: Height
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LocalizedName
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: LocalizedDesc
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: TeamType
		Type: ProjectM.UI.CharacterHUDSettings/TeamType
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: EnemyColorTeamIndex
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: HoveredTime
		Type: System.Double
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HideHUD
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x80
		Has Default: False
