Type: ProjectM.UI.SimpleStunButton:
	Base Class: 
		ProjectM.UI.SimpleStunSelectable

	Interfaces:
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.ISubmitHandler

	Nested Types:
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent
		ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43

	Field: DisableHoverOnDisable
		Type: System.Boolean
		Offset in Defining Type: 0x108
		Has Default: False

	Field: m_OnClick
		Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
		Offset in Defining Type: 0x110
		Has Default: False

	Field: m_OnDoubleClick
		Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
		Offset in Defining Type: 0x118
		Has Default: False

	Field: m_SoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x120
		Has Default: False

	Field: m_ClickSoundType
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x128
		Has Default: False

	Field: m_HoverSoundType
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x12C
		Has Default: False

	Field: m_ClickSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x130
		Has Default: False

	Field: m_HoverSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x140
		Has Default: False

	Field: m_NormalTooltipText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x150
		Has Default: False

	Field: m_DisabledTooltipText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x160
		Has Default: False

	Field: m_TooltipAnchor
		Type: ProjectM.UI.PivotPresets
		Offset in Defining Type: 0x170
		Has Default: False

	Field: m_TooltipPivot
		Type: ProjectM.UI.PivotPresets
		Offset in Defining Type: 0x174
		Has Default: False

	Field: m_TooltipOffset
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x178
		Has Default: False

	Field: m_DisableTooltip
		Type: System.Boolean
		Offset in Defining Type: 0x180
		Has Default: False

	Field: m_NoDisabledTooltip
		Type: System.Boolean
		Offset in Defining Type: 0x181
		Has Default: False

	Field: IsHovered
		Type: System.Boolean
		Offset in Defining Type: 0x182
		Has Default: False

	Method: get_NormalTooltipText:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x00BD11A0
		Ram Offset 0x180bd1da0
		Virtual Method Slot: 65535

	Method: set_NormalTooltipText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD11E0
		Ram Offset 0x180bd1de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: get_DisabledTooltipText:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x00BD1180
		Ram Offset 0x180bd1d80
		Virtual Method Slot: 65535

	Method: set_DisabledTooltipText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD11D0
		Ram Offset 0x180bd1dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: get_DisableTooltip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BD1170
		Ram Offset 0x180bd1d70
		Virtual Method Slot: 65535

	Method: get_DoDisabledTooltip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BD1190
		Ram Offset 0x180bd1d90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BD1070
		Ram Offset 0x180bd1c70
		Virtual Method Slot: 65535

	Method: get_onClick:
		Accessibility: Public
		Return Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
		File Offset 0x00BD11B0
		Ram Offset 0x180bd1db0
		Virtual Method Slot: 65535

	Method: set_onClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD11F0
		Ram Offset 0x180bd1df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
			Default Value: 
	Method: get_onDoubleClick:
		Accessibility: Public
		Return Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
		File Offset 0x00BD11C0
		Ram Offset 0x180bd1dc0
		Virtual Method Slot: 65535

	Method: set_onDoubleClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD1200
		Ram Offset 0x180bd1e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD0F50
		Ram Offset 0x180bd1b50
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BD0AE0
		Ram Offset 0x180bd16e0
		Virtual Method Slot: 7

	Method: GetTooltipPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x00BD0A50
		Ram Offset 0x180bd1650
		Virtual Method Slot: 65535

	Method: Press:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD0EB0
		Ram Offset 0x180bd1ab0
		Virtual Method Slot: 65535

	Method: PlayClickSound:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD0DB0
		Ram Offset 0x180bd19b0
		Virtual Method Slot: 65535

	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD0B70
		Ram Offset 0x180bd1770
		Virtual Method Slot: 41

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnSubmit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD0CE0
		Ram Offset 0x180bd18e0
		Virtual Method Slot: 42

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD0C00
		Ram Offset 0x180bd1800
		Virtual Method Slot: 34

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD0CD0
		Ram Offset 0x180bd18d0
		Virtual Method Slot: 35

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnFinishSubmit:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x00BD0B00
		Ram Offset 0x180bd1700
		Virtual Method Slot: 65535
