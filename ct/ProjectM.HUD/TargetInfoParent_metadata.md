Type: ProjectM.UI.TargetInfoParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.TargetInfoParent/ProfrssionNameMapper
		ProjectM.UI.TargetInfoParent/Data

	Field: Info
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Motion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Text_BloodType
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Text_Profession
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SkullIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ProfrssionNameList
		Type: System.Collections.Generic.List`1<ProjectM.UI.TargetInfoParent/ProfrssionNameMapper>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BloodType_Normal
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: BloodType_VBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: BloodColor_Normal
		Type: UnityEngine.Color
		Offset in Defining Type: 0x78
		Has Default: False

	Field: BloodColor_VBlood
		Type: UnityEngine.Color
		Offset in Defining Type: 0x88
		Has Default: False

	Method: UpdateTarget:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x027C2410
		Ram Offset 0x1827c3610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: ProjectM.UI.TargetInfoParent/Data
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: levelTierLess
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: levelTierEven
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: LevelTierAbove1
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: LevelTierAbove2
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: LevelTierMax
			Type: System.Int32
			Default Value: 
	Method: GetProfessionName:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x027C2270
		Ram Offset 0x1827c3470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantType
			Type: ProjectM.ServantType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
