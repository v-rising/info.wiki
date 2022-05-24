Type: ProjectM.UI.AbilityTooltip:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.AbilityTooltip/TooltipPivot

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Type
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Desc
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _UsedValueEntries
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: TooltipAbilityDataEntryList
		Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipAbilityDataEntry>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TextColor_Dark
		Type: UnityEngine.Color
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TextColor_Normal
		Type: UnityEngine.Color
		Offset in Defining Type: 0x70
		Has Default: False

	Field: TextColor_Highlighted
		Type: UnityEngine.Color
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LKey_Dash
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: LKey_Travel
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LKey_Projectile
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LKey_TargetAoE
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LKey_Channeling
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LKey_Damage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LKey_SpecialDamage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _AbilityStatsData
		Type: ProjectM.UI.AbilityStatsData
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _CanvasRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LKey_CooldownValue
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LKey_ChargesValue
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LKey_CastTimeValue
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Method: InitializeTooltip:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0254D1B0
		Ram Offset 0x18254e3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
	Method: FindMainParent:
		Accessibility: Private
		Return Type: UnityEngine.RectTransform
		File Offset 0x0254CEF0
		Ram Offset 0x18254e0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetTooltip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0254D6F0
		Ram Offset 0x18254e8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: abilityGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: tooltipPivot
			Type: ProjectM.UI.AbilityTooltip/TooltipPivot
			Default Value: 0
		Parameter 3:
			Name: offset
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
		Parameter 4:
			Name: isAi
			Type: System.Boolean
			Default Value: False
	Method: SetAbilityData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0254D350
		Ram Offset 0x18254e550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: decimals
			Type: System.Int32
			Default Value: 2
	Method: SetTooltipPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0254D520
		Ram Offset 0x18254e720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: GetDataText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0254CFC0
		Ram Offset 0x18254e1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyValuePair
			Type: System.Collections.Generic.KeyValuePair`2<ProjectM.UI.AbilityStatsType, System.Single>
			Default Value: 
	Method: GetLoclizationKey:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x0254D160
		Ram Offset 0x18254e360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: ProjectM.UI.AbilityStatsType
			Default Value: 
	Method: DisableTooltip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB4E70
		Ram Offset 0x181cb6070
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
