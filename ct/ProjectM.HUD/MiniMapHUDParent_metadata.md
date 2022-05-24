Type: ProjectM.UI.MiniMapHUDParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Field: MapTexture
		Type: UnityEngine.UI.RawImage
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Compass
		Type: ProjectM.UI.MinimapCompass
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CastleIconArray
		Type: UnityEngine.Sprite[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ZoomInButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ZoomOutButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ToggleMapRotationButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ToggleMapRotationImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x58
		Has Default: False

	Field: MapZoneMarkerNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x60
		Has Default: False

	Field: MapZoneAreaMarkerPrefab
		Type: ProjectM.UI.MapZoneAreaMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: CastleBorderMarkerNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x70
		Has Default: False

	Field: CastleBorderPrefab
		Type: ProjectM.UI.MapZoneAreaMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: MapMarkerNode1
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: MapMarkerNode2
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: MapMarkerPrefab
		Type: ProjectM.UI.MapMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ClampDist
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: NonClampMaxDist
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: Settings
		Type: ProjectM.MapSettings
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: AllyColor
		Type: ProjectM.ColorAsset
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: NonAllyColor
		Type: ProjectM.ColorAsset
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LocalPlayerIconData
		Type: ProjectM.MapIconAuthoring
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LocalPlayerPathIconData
		Type: ProjectM.MapIconAuthoring
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _IsHovered
		Type: System.Boolean
		Offset in Defining Type: 0xC9
		Has Default: False

	Field: _ButtonHovered
		Type: System.Boolean
		Offset in Defining Type: 0xCA
		Has Default: False

	Field: _MapZoneAreaMarkerCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: CastleBorderCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _MapMarkerCache1
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _MapMarkerCache2
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: get_IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D46070
		Ram Offset 0x180d47270
		Virtual Method Slot: 65535

	Method: get_AnyButtonHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01E01360
		Ram Offset 0x181e02560
		Virtual Method Slot: 65535

	Method: get_MapZoneAreaMarkerCache:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>
		File Offset 0x00C87940
		Ram Offset 0x180c88b40
		Virtual Method Slot: 65535

	Method: get_MapMarkerCache1:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>
		File Offset 0x00C86220
		Ram Offset 0x180c87420
		Virtual Method Slot: 65535

	Method: get_MapMarkerCache2:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>
		File Offset 0x00C87930
		Ram Offset 0x180c88b30
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E01170
		Ram Offset 0x181e02370
		Virtual Method Slot: 65535

	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E01340
		Ram Offset 0x181e02540
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E01350
		Ram Offset 0x181e02550
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: ButtonPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E01100
		Ram Offset 0x181e02300
		Virtual Method Slot: 65535

	Method: ButtonPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E01110
		Ram Offset 0x181e02310
		Virtual Method Slot: 65535

	Method: GetCastleSprite:
		Accessibility: Assembly
		Return Type: UnityEngine.Sprite
		File Offset 0x01E01120
		Ram Offset 0x181e02320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
