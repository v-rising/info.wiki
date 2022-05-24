Type: ProjectM.ServantMissionSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: Missions
		Type: System.Collections.Generic.List`1<ProjectM.ServantMissionSetting>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ServantInjuries
		Type: System.Collections.Generic.List`1<ProjectM.ServantInjuredChanceComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StaticPartyBonus
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MissionLootVariance
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MissionBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LKey_MissionStarted
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LKey_MissionSuccess
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LKey_MissionFailed
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04802460
		Ram Offset 0x184803060
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
