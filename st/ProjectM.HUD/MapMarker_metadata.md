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
		File Offset 0x0106A590
		Ram Offset 0x18106b190
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106A780
		Ram Offset 0x18106b380
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106A8C0
		Ram Offset 0x18106b4c0
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106A5A0
		Ram Offset 0x18106b1a0
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: TransitionToHover:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0106BD90
		Ram Offset 0x18106c990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instant
			Type: System.Boolean
			Default Value: False
	Method: TransitionToStandard:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0106BEB0
		Ram Offset 0x18106cab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instant
			Type: System.Boolean
			Default Value: False
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106AC70
		Ram Offset 0x18106b870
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
		File Offset 0x0106AA00
		Ram Offset 0x18106b600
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
		File Offset 0x0106B9D0
		Ram Offset 0x18106c5d0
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
		File Offset 0x01069210
		Ram Offset 0x181069e10
		Virtual Method Slot: 65535

	Method: IsHovered:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01069720
		Ram Offset 0x18106a320
		Virtual Method Slot: 65535

	Method: GetIconStatesDataFrom:
		Accessibility: Private
		Return Type: ProjectM.MapIconStates
		File Offset 0x01069430
		Ram Offset 0x18106a030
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
		File Offset 0x01069910
		Ram Offset 0x18106a510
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
		File Offset 0x01069D20
		Ram Offset 0x18106a920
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
		File Offset 0x0106BFD0
		Ram Offset 0x18106cbd0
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
		File Offset 0x0106C3D0
		Ram Offset 0x18106cfd0
		Virtual Method Slot: 65535
