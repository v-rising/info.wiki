Type: ProjectM.UI.MapMarker:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler
		UnityEngine.EventSystems.IPointerClickHandler

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PositionRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LayoutGroup
		Type: UnityEngine.UI.VerticalLayoutGroup
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Highlight
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Sieged
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x58
		Has Default: False

	Field: PlayerSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Sprite_CastleDecay
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x68
		Has Default: False

	Field: LKey_DecayedCastle
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Color_CastleDecay
		Type: UnityEngine.Color
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HighlightAnimator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x90
		Has Default: False

	Field: TextElement1
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x98
		Has Default: False

	Field: TextElement2
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Label1
		Type: LocalizedText
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Label2
		Type: LocalizedText
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: MotionBinding
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _Hover
		Type: System.Boolean
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _HoverStopTime
		Type: System.Single
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: _HoverStartTime
		Type: System.Single
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _DrawMode
		Type: ProjectM.MapIconDrawMode
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: _IconData
		Type: ProjectM.ManagedMapIconData
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _IconStates
		Type: ProjectM.MapIconStates
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _Reset
		Type: System.Boolean
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: _OnClick
		Type: ProjectM.UI.MapIconClickAction
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: _OnHover
		Type: System.Action`1<System.Boolean>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _PointerData
		Type: UnityEngine.EventSystems.PointerEventData
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: results
		Type: System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult>
		Offset in Defining Type: 0x200
		Has Default: False

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284C590
		Ram Offset 0x18284d790
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284C780
		Ram Offset 0x18284d980
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284C8C0
		Ram Offset 0x18284dac0
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284C5A0
		Ram Offset 0x18284d7a0
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: TransitionToHover:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284DD90
		Ram Offset 0x18284ef90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instant
			Type: System.Boolean
			Default Value: False
	Method: TransitionToStandard:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284DEB0
		Ram Offset 0x18284f0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instant
			Type: System.Boolean
			Default Value: False
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284CC70
		Ram Offset 0x18284de70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: anchoredPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: iconRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: managedMapIconData
			Type: ProjectM.ManagedMapIconData
			Default Value: 
		Parameter 3:
			Name: mapIconData
			Type: ProjectM.MapIconData
			Default Value: 
		Parameter 4:
			Name: labelOverrides
			Type: ProjectM.UI.LabelOverrides
			Default Value: 
		Parameter 5:
			Name: showLabelIfExists
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: mapIconDrawMode
			Type: ProjectM.MapIconDrawMode
			Default Value: 
		Parameter 7:
			Name: alphaOverride
			Type: System.Nullable`1<System.Single>
			Default Value: 
		Parameter 8:
			Name: onClick
			Type: ProjectM.UI.MapIconClickAction
			Default Value: 
		Parameter 9:
			Name: onHover
			Type: System.Action`1<System.Boolean>
			Default Value: 
		Parameter 10:
			Name: isMinimap
			Type: System.Boolean
			Default Value: True
		Parameter 11:
			Name: showSiege
			Type: System.Boolean
			Default Value: False
		Parameter 12:
			Name: overridedCastleIcon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284CA00
		Ram Offset 0x18284dc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: anchoredPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rotationInWorld
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 2:
			Name: managedMapIconData
			Type: ProjectM.ManagedMapIconData
			Default Value: 
		Parameter 3:
			Name: mapIconData
			Type: ProjectM.MapIconData
			Default Value: 
		Parameter 4:
			Name: labelOverrides
			Type: ProjectM.UI.LabelOverrides
			Default Value: 
		Parameter 5:
			Name: showLabelIfExists
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: mapIconDrawMode
			Type: ProjectM.MapIconDrawMode
			Default Value: 
		Parameter 7:
			Name: alphaOverride
			Type: System.Nullable`1<System.Single>
			Default Value: 
		Parameter 8:
			Name: onClickAction
			Type: ProjectM.UI.MapIconClickAction
			Default Value: 
		Parameter 9:
			Name: isMinimap
			Type: System.Boolean
			Default Value: True
		Parameter 10:
			Name: showSiege
			Type: System.Boolean
			Default Value: False
		Parameter 11:
			Name: overridedCastleIcon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: SetIconData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284D9D0
		Ram Offset 0x18284ebd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapIconData
			Type: ProjectM.ManagedMapIconData
			Default Value: 
		Parameter 1:
			Name: iconDrawMode
			Type: ProjectM.MapIconDrawMode
			Default Value: 
		Parameter 2:
			Name: overridedCastleIcon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: CheckReset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284B210
		Ram Offset 0x18284c410
		Virtual Method Slot: 65535

	Method: IsHovered:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0284B720
		Ram Offset 0x18284c920
		Virtual Method Slot: 65535

	Method: GetIconStatesDataFrom:
		Accessibility: Private
		Return Type: ProjectM.MapIconStates
		File Offset 0x0284B430
		Ram Offset 0x18284c630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iconDrawMode
			Type: ProjectM.MapIconDrawMode
			Default Value: 
		Parameter 1:
			Name: iconData
			Type: ProjectM.ManagedMapIconData
			Default Value: 
		Parameter 2:
			Name: overridedCastleIcon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: MakeMapIconOverrideState:
		Accessibility: Private
		Return Type: ProjectM.MapIconOverrideState
		File Offset 0x0284B910
		Ram Offset 0x18284cb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: ProjectM.MapIconState
			Default Value: 
		Parameter 1:
			Name: overridedCastleIcon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: MakeMapIconOverrideState:
		Accessibility: Private
		Return Type: ProjectM.MapIconOverrideState
		File Offset 0x0284BD20
		Ram Offset 0x18284cf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: ProjectM.MapIconState
			Default Value: 
		Parameter 1:
			Name: stateOverride
			Type: ProjectM.MapIconOverrideState
			Default Value: 
		Parameter 2:
			Name: overridedCastleIcon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: TryGetIconState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0284DFD0
		Ram Offset 0x18284f1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iconDrawMode
			Type: ProjectM.MapIconDrawMode
			Default Value: 
		Parameter 1:
			Name: iconData
			Type: ProjectM.ManagedMapIconData
			Default Value: 
		Parameter 2:
			Name: overridedCastleIcon
			Type: UnityEngine.Sprite
			Default Value: 
		Parameter 3:
			Name: mapIconStates
			Type: ProjectM.MapIconStates
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284E3D0
		Ram Offset 0x18284f5d0
		Virtual Method Slot: 65535
