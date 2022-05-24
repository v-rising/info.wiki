Type: ProjectM.UI.CharacterHUDEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterHUDEntry/Data

	Field: EntryType
		Type: ProjectM.CharacterHUDEntryType
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CharacterHUDSettings
		Type: ProjectM.UI.CharacterHUDSettings
		Offset in Defining Type: 0x38
		Has Default: False

	Field: HealthHUDShowFlag
		Type: ProjectM.HUDShowFlag
		Offset in Defining Type: 0x40
		Has Default: False

	Field: NameHUDShowFlag
		Type: ProjectM.HUDShowFlag
		Offset in Defining Type: 0x44
		Has Default: False

	Field: CastTimeHUDShowFlag
		Type: ProjectM.HUDShowFlag
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: Text
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ServantInventoryIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x60
		Has Default: False

	Field: VoiceIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x68
		Has Default: False

	Field: VoiceMutedIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LevelText
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LevelBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: JumpDownText
		Type: LocalizedText
		Offset in Defining Type: 0x88
		Has Default: False

	Field: JumpDownFade
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x90
		Has Default: False

	Field: JumpAnimationTime
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LevelImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: SkullIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: PvPProtection
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: AbilityCharge
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: AbilityCharge2
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: ProgressBarParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: ProgressBar
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: ProgressBarGlow
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ProgressBarText
		Type: LocalizedText
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: WeaponCharges
		Type: ProjectM.UI.WeaponCharges
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: BloodIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x108
		Has Default: False

	Field: BloodQualityText
		Type: LocalizedText
		Offset in Defining Type: 0x110
		Has Default: False

	Field: Image
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x118
		Has Default: False

	Field: AbsorbImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x120
		Has Default: False

	Field: FrameImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x128
		Has Default: False

	Field: RecoveryImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x130
		Has Default: False

	Field: RecentDamageTakenImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x138
		Has Default: False

	Field: EnergyFill
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x140
		Has Default: False

	Field: EnergyFilledCaped
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x148
		Has Default: False

	Field: EnergyFrameImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x150
		Has Default: False

	Field: CastBar
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x158
		Has Default: False

	Field: CastBarFill
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x160
		Has Default: False

	Field: RootCanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _HealthChunks
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _EnergyChunks
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0x178
		Has Default: False

	Field: HealthMotion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x180
		Has Default: False

	Field: EnergyMotion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x188
		Has Default: False

	Field: NameMotion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x190
		Has Default: False

	Field: ProgressBarMotion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x198
		Has Default: False

	Field: CastTimeMotion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: LevelDiffMotion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: HoverMotion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: <OffsetY>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: LKey_VBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1BC
		Has Default: False

	Field: CachedAbilityChargeParentGO
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: CachedAbilityCharge2ParentGO
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: CachedServantInventoryIcon
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: CachedLevelBackgroundGO
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: CachedSkullIconGO
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x1F0
		Has Default: False

	Method: get_HealthChunks:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		File Offset 0x00EE48E0
		Ram Offset 0x180ee54e0
		Virtual Method Slot: 65535

	Method: get_EnergyChunks:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		File Offset 0x00EE48D0
		Ram Offset 0x180ee54d0
		Virtual Method Slot: 65535

	Method: get_OffsetY:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00EE48F0
		Ram Offset 0x180ee54f0
		Virtual Method Slot: 65535

	Method: set_OffsetY:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE4900
		Ram Offset 0x180ee5500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetupChunks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE44B0
		Ram Offset 0x180ee50b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkList
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: valuePerChunk
			Type: System.Single
			Default Value: 25
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE4820
		Ram Offset 0x180ee5420
		Virtual Method Slot: 65535
