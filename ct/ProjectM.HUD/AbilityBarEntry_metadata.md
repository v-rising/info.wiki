Type: ProjectM.UI.AbilityBarEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Nested Types:
		ProjectM.UI.AbilityBarEntry/Data
		ProjectM.UI.AbilityBarEntry/UIState

	Field: Alpha
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CooldownText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CooldownFillImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ManaFillImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x48
		Has Default: False

	Field: KeybindText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x50
		Has Default: False

	Field: KeybindImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ChargesText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x60
		Has Default: False

	Field: AbilityIconImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x68
		Has Default: False

	Field: EmptyAblityIconImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ChargesCooldownImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: GreyScaleMaterial
		Type: UnityEngine.Material
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ManaCooldownColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ChargeUpFillImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: TooltipEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: TooltipAnchor
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _CurrentUIState
		Type: ProjectM.UI.AbilityBarEntry/UIState
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <IsHovered>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x100
		Has Default: False

	Field: AbilityId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x104
		Has Default: False

	Method: get_IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F664C0
		Ram Offset 0x180f676c0
		Virtual Method Slot: 65535

	Method: set_IsHovered:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0254BF20
		Ram Offset 0x18254d120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0254B4A0
		Ram Offset 0x18254c6a0
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0254B4B0
		Ram Offset 0x18254c6b0
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0254B250
		Ram Offset 0x18254c450
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0254B4C0
		Ram Offset 0x18254c6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.AbilityBarEntry/Data
			Default Value: 
		Parameter 1:
			Name: currentMana
			Type: System.Nullable`1<System.Single>
			Default Value: 
		Parameter 2:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
	Method: UpdateState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0254B950
		Ram Offset 0x18254cb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: ProjectM.UI.AbilityBarEntry/UIState
			Default Value: 
		Parameter 1:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
