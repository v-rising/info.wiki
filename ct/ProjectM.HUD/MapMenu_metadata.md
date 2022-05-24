Type: ProjectM.UI.MapMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.UI.MapMenu/InitData
		ProjectM.UI.MapMenu/<>c

	Field: ServantMissionSubMenu
		Type: ProjectM.UI.ServantMissionSubMenu
		Offset in Defining Type: 0x70
		Has Default: False

	Field: MapNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x78
		Has Default: False

	Field: NoMapNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: MapTexture
		Type: UnityEngine.UI.RawImage
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CastleIconArray
		Type: UnityEngine.Sprite[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: PanAndZoom
		Type: ProjectM.UI.MapPanAndZoom
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ParentPanAndZoom
		Type: ProjectM.UI.MapPanAndZoom
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: PlayerMarker
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Parent_RelicSense
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: RelicMapping
		Type: ProjectM.UI.RelicMapping
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: HelpText
		Type: LocalizedText
		Offset in Defining Type: 0x108
		Has Default: False

	Field: MapZoneMarkerNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x110
		Has Default: False

	Field: MapZoneAreaMarkerPrefab
		Type: ProjectM.UI.MapZoneAreaMarker
		Offset in Defining Type: 0x118
		Has Default: False

	Field: CastleBorderMarkerNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x120
		Has Default: False

	Field: CastleBorderPrefab
		Type: ProjectM.UI.MapZoneAreaMarker
		Offset in Defining Type: 0x128
		Has Default: False

	Field: MapMarkerNode1
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x130
		Has Default: False

	Field: MapMarkerNode2
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x138
		Has Default: False

	Field: MapMarkerPrefab
		Type: ProjectM.UI.MapMarker
		Offset in Defining Type: 0x140
		Has Default: False

	Field: TooltipParentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x148
		Has Default: False

	Field: Settings
		Type: ProjectM.MapSettings
		Offset in Defining Type: 0x150
		Has Default: False

	Field: MaxZoomScale
		Type: System.Single
		Offset in Defining Type: 0x158
		Has Default: False

	Field: AllyColor
		Type: ProjectM.ColorAsset
		Offset in Defining Type: 0x160
		Has Default: False

	Field: NonAllyColor
		Type: ProjectM.ColorAsset
		Offset in Defining Type: 0x168
		Has Default: False

	Field: TravelToNetherButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x170
		Has Default: False

	Field: SpawnButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x178
		Has Default: False

	Field: LocalPlayerIconData
		Type: ProjectM.MapIconAuthoring
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LocalPlayerPathIconData
		Type: ProjectM.MapIconAuthoring
		Offset in Defining Type: 0x188
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x190
		Has Default: False

	Field: Tooltip
		Type: MapTooltip
		Offset in Defining Type: 0x198
		Has Default: False

	Field: HideHUDElements
		Type: ProjectM.UI.HUDElementType
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: InBindingNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: MapZoneAreaMarkerCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: CastleBorderCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: MapMarkerCache1
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: MapMarkerCache2
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: MapRegionNamePrefab
		Type: ProjectM.UI.MapRegionNameEntry
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: MapRegionNamesNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: MapRegionNameCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.MapRegionNameEntry>
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: AlphaStartThreshold
		Type: System.Single
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: AlphaEndThreshold
		Type: System.Single
		Offset in Defining Type: 0x1EC
		Has Default: False

	Field: MapInfoText
		Type: LocalizedText
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: WaypointModeHelpKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: NoWaypointsHelpKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x208
		Has Default: False

	Field: SelectStartCryptKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x218
		Has Default: False

	Field: SelectStartGraveyardKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x228
		Has Default: False

	Field: SelectRespawnLocationKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x238
		Has Default: False

	Field: NoSpawnPointsAvailableKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x248
		Has Default: False

	Field: PanMapKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x258
		Has Default: False

	Field: ZoomKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x268
		Has Default: False

	Field: AddRemoveMarkerKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x278
		Has Default: False

	Field: CloseKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x288
		Has Default: False

	Field: NoMapFoundKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x298
		Has Default: False

	Field: NoMapInCryptKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2A8
		Has Default: False

	Field: RecommendedLowPopulationKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2B8
		Has Default: False

	Field: MapIconTimerKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2C8
		Has Default: False

	Field: MapIconTextTimerKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2D8
		Has Default: False

	Field: MapSoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: PlaceMarkerSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x2F0
		Has Default: False

	Field: RemoveMarkerSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x2F4
		Has Default: False

	Field: SpawnCryptClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x2F8
		Has Default: False

	Field: SpawnWoodenCoffinClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x2FC
		Has Default: False

	Field: SpawnStoneCoffinClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x300
		Has Default: False

	Field: AbortMissionPopupPrefab
		Type: ProjectM.UI.MapMenu_AbortMissionPopup
		Offset in Defining Type: 0x308
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x310
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02858E90
		Ram Offset 0x18285a090
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetCastleSprite:
		Accessibility: Assembly
		Return Type: UnityEngine.Sprite
		File Offset 0x02858E40
		Ram Offset 0x18285a040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02859250
		Ram Offset 0x18285a450
		Virtual Method Slot: 65535
