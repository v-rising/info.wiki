Type: ProjectM.ServantMissionSettingsSingleton:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: StaticPartyBonus
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MissionLootVariance
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: MissionBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LKey_MissionStarted
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC
		Has Default: False

	Field: LKey_MissionSuccess
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LKey_MissionFailed
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2C
		Has Default: False
