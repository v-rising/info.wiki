Type: ProjectM.FactionBlobAsset:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Membership
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Friendly
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Neutral
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Hostile
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: AggroMultipliers
		Type: Unity.Entities.BlobArray`1<ProjectM.AggroFactionMultiplierBufferElement>
		Offset in Defining Type: 0x20
		Has Default: False
