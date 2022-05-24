Type: ProjectM.UI.MenuButton:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		UnityEngine.EventSystems.ISelectHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IDeselectHandler
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IPointerExitHandler
		StunShared.UI.IInitializeableUI

	Field: LocalizationKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SelectedGameObjects
		Type: UnityEngine.GameObject[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: StunButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ButtonText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DividerImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x40
		Has Default: False

	Field: InAnimation
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SelectedAnimation
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _Interactable
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ForceHilight
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: _RectTransform
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Selected
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _FontStandard
		Type: TMPro.TMP_FontAsset
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _FontHover
		Type: TMPro.TMP_FontAsset
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _EntryType
		Type: ProjectM.UI.MenuEntryType
		Offset in Defining Type: 0x80
		Has Default: False

	Method: get_Interactable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83F20
		Ram Offset 0x180c85120
		Virtual Method Slot: 65535

	Method: get_ForceHilight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83F10
		Ram Offset 0x180c85110
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E002D0
		Ram Offset 0x181e014d0
		Virtual Method Slot: 8

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFFFF0
		Ram Offset 0x181e011f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: onClick
			Type: UnityEngine.UI.Button/ButtonClickedEvent
			Default Value: 
		Parameter 2:
			Name: interactable
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: forceHilight
			Type: System.Boolean
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFFFC0
		Ram Offset 0x181e011c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onClick
			Type: UnityEngine.Events.UnityAction
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00010
		Ram Offset 0x181e01210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuButton
			Type: ProjectM.UI.MenuButtonData
			Default Value: 
	Method: Select:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E002A0
		Ram Offset 0x181e014a0
		Virtual Method Slot: 65535

	Method: OnDeselect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00200
		Ram Offset 0x181e01400
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00210
		Ram Offset 0x181e01410
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00260
		Ram Offset 0x181e01460
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnSelect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00290
		Ram Offset 0x181e01490
		Virtual Method Slot: 4

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E00320
		Ram Offset 0x181e01520
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
