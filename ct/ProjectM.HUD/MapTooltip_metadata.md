Type: MapTooltip:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		MapTooltip/TooltipId
		MapTooltip/ArrowDirection

	Field: MainAlpha
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x28
		Has Default: False

	Field: FadeInCurve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TitleText
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CharactersText
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DescriptionText
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MissionAbortText
		Type: LocalizedText
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LK_RestrictedAreaTitle
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LK_RestrictedAreaDescription
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: LK_CastleArea
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: GenericCharacterSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x88
		Has Default: False

	Field: TitleRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x90
		Has Default: False

	Field: CharactersRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x98
		Has Default: False

	Field: DescriptionRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: MostCommonRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: ItemsRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: OuterLayout
		Type: UnityEngine.UI.LayoutGroup
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: InnerLayout
		Type: UnityEngine.UI.LayoutGroup
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: MapTooltipItemEntryPrefab
		Type: MapTooltipItemEntry
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: ArrowUpNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: ArrowRightNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ArrowDownNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: ArrowLeftNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: LK_MissionInProgress
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _ParentRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _ItemsCache
		Type: StunShared.UI.UI_Cache`1<MapTooltipItemEntry>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _CurrentId
		Type: MapTooltip/TooltipId
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _StartTime
		Type: System.Single
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _TimeNow
		Type: System.Single
		Offset in Defining Type: 0x14C
		Has Default: False

	Field: _CachedMembersCount
		Type: System.Int32
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _CachedPylonTeam
		Type: ProjectM.Team
		Offset in Defining Type: 0x154
		Has Default: False

	Field: _CachedPylonOwnersString
		Type: System.String
		Offset in Defining Type: 0x170
		Has Default: False

	Field: LocalizedTime
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x178
		Has Default: False

	Field: TeamBuilder
		Type: System.Text.StringBuilder
		Offset in Defining Type: 0x248
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02859BD0
		Ram Offset 0x18285add0
		Virtual Method Slot: 65535

	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0285B3F0
		Ram Offset 0x18285c5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: mapZoneData
			Type: ProjectM.Terrain.MapZoneData
			Default Value: 
		Parameter 2:
			Name: discoverablesArray
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneDiscoverableElement>
			Default Value: 
		Parameter 3:
			Name: targetBounds
			Type: UnityEngine.Bounds
			Default Value: 
		Parameter 4:
			Name: managedDataRegistry
			Type: ProjectM.ManagedDataRegistry
			Default Value: 
		Parameter 5:
			Name: prefabGuidLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0285B0A0
		Ram Offset 0x18285c2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: pylonTooltipData
			Type: ProjectM.UI.PylonTooltipData
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.UI.MapTooltipType
			Default Value: 
	Method: ShowMission:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0285A4C0
		Ram Offset 0x18285b6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapZoneData
			Type: ProjectM.Terrain.MapZoneData
			Default Value: 
		Parameter 1:
			Name: targetBounds
			Type: UnityEngine.Bounds
			Default Value: 
		Parameter 2:
			Name: managedDataRegistry
			Type: ProjectM.ManagedDataRegistry
			Default Value: 
		Parameter 3:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: activeMissions
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission>
			Default Value: 
		Parameter 5:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 6:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 7:
			Name: missionSettings
			Type: ProjectM.ServantMissionSettingsSingleton
			Default Value: 
		Parameter 8:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: GetPylonTeamString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0285A0D0
		Ram Offset 0x18285b2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: owners
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02859DF0
		Ram Offset 0x18285aff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetBounds
			Type: UnityEngine.Bounds
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: pivot
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 3:
			Name: arrowDirection
			Type: MapTooltip/ArrowDirection
			Default Value: 
	Method: Hide:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0285A390
		Ram Offset 0x18285b590
		Virtual Method Slot: 65535

	Method: ShowArrow:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0285A450
		Ram Offset 0x18285b650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrowDirection
			Type: MapTooltip/ArrowDirection
			Default Value: 
	Method: CheckStartTime:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02859D10
		Ram Offset 0x18285af10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newId
			Type: MapTooltip/TooltipId
			Default Value: 
	Method: SetActiveAndFadeIn:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0285A3E0
		Ram Offset 0x18285b5e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0285BB20
		Ram Offset 0x18285cd20
		Virtual Method Slot: 65535
