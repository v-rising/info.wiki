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
		File Offset 0x022B4950
		Ram Offset 0x1822b5b50
		Virtual Method Slot: 65535

	Method: set_NormalTooltipText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B4970
		Ram Offset 0x1822b5b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: get_DisabledTooltipText:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x022B4930
		Ram Offset 0x1822b5b30
		Virtual Method Slot: 65535

	Method: set_DisabledTooltipText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B4960
		Ram Offset 0x1822b5b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: get_DisableTooltip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B4920
		Ram Offset 0x1822b5b20
		Virtual Method Slot: 65535

	Method: get_DoDisabledTooltip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B4940
		Ram Offset 0x1822b5b40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022B4820
		Ram Offset 0x1822b5a20
		Virtual Method Slot: 65535

	Method: get_onClick:
		Accessibility: Public
		Return Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
		File Offset 0x00E22F90
		Ram Offset 0x180e24190
		Virtual Method Slot: 65535

	Method: set_onClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E23110
		Ram Offset 0x180e24310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
			Default Value: 
	Method: get_onDoubleClick:
		Accessibility: Public
		Return Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
		File Offset 0x011DC610
		Ram Offset 0x1811dd810
		Virtual Method Slot: 65535

	Method: set_onDoubleClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011DBC40
		Ram Offset 0x1811dce40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.SimpleStunButton/ButtonClickedEvent
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B4700
		Ram Offset 0x1822b5900
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022B4290
		Ram Offset 0x1822b5490
		Virtual Method Slot: 7

	Method: GetTooltipPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x022B4200
		Ram Offset 0x1822b5400
		Virtual Method Slot: 65535

	Method: Press:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B4660
		Ram Offset 0x1822b5860
		Virtual Method Slot: 65535

	Method: PlayClickSound:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B4560
		Ram Offset 0x1822b5760
		Virtual Method Slot: 65535

	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B4320
		Ram Offset 0x1822b5520
		Virtual Method Slot: 41

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnSubmit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B4490
		Ram Offset 0x1822b5690
		Virtual Method Slot: 42

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B43B0
		Ram Offset 0x1822b55b0
		Virtual Method Slot: 34

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B4480
		Ram Offset 0x1822b5680
		Virtual Method Slot: 35

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnFinishSubmit:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x022B42B0
		Ram Offset 0x1822b54b0
		Virtual Method Slot: 65535
