Type: ProjectM.UI.MapMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.MapMenuMapper/ZoomData
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass39_0
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass42_0
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_1
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_3
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_4
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass75_0
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass76_0
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob4
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone
		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_FindPlayerZone2

	Static Field: ZOOM_ADJUST_MULTIPLICATOR
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.125

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DisableSendAimInputQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ResetMovementCameraDirectionQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _MapMenu
		Type: ProjectM.UI.MapMenu
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _WorldToAnchoredSpace
		Type: UnityEngine.Matrix4x4
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _TerritoryFloorSystem
		Type: ProjectM.CastleBuilding.TerritoryFloorSystem
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _LocalCharacterAccessor
		Type: SingletonAccessor`1<ProjectM.Network.LocalCharacter>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _CreateCharacterEventAccessor
		Type: SingletonAccessor`1<ProjectM.Network.CreateCharacterCacheData>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _ServantMissionSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton>
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _MenuMode
		Type: ProjectM.UI.MapMenuMode
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: _InteractBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x124
		Has Default: False

	Field: _AbortMissionPopup
		Type: ProjectM.UI.MapMenu_AbortMissionPopup
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _DefaultMap
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _ZoneOffsets
		Type: System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldZone,ProjectM.UI.OffsetAndScale>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _ZoomAdjustData
		Type: ProjectM.UI.MapMenuMapper/ZoomData
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _PanAdjust
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _Canvas
		Type: UnityEngine.Canvas
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _LastHasMapData
		Type: System.Boolean
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _LastMapProjection
		Type: Unity.Mathematics.float4x4
		Offset in Defining Type: 0x174
		Has Default: False

	Field: _LastZoneMapTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: _LastPlayerZone
		Type: ProjectM.Terrain.WorldZone
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: _MapMenuContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: _UnlockedWaypoints
		Type: System.Int32
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: _SpawnLocationCount
		Type: System.Int32
		Offset in Defining Type: 0x1D4
		Has Default: False

	Field: _CryptSpawnTally
		Type: System.Collections.Generic.Dictionary`2<ProjectM.Network.NetworkId,System.Int32>
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: _ServantMissionSubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: _HoveredMapZoneEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _MapIconHover
		Type: System.Boolean
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: <>GetMapMenu_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x200
		Has Default: False

	Field: <>GetMapMenu_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x210
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x218
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x228
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x230
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x240
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x248
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x258
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x260
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x270
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x278
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x288
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x290
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2A8
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2B8
		Has Default: False

	Field: <>FindPlayerZone_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2C0
		Has Default: False

	Field: <>FindPlayerZone_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2D0
		Has Default: False

	Field: <>FindPlayerZone2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2D8
		Has Default: False

	Field: <>FindPlayerZone2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_30
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2F0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0106EF20
		Ram Offset 0x18106fb20
		Virtual Method Slot: 5

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106CF60
		Ram Offset 0x18106db60
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106D440
		Ram Offset 0x18106e040
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: HandleCloseMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0106D380
		Ram Offset 0x18106df80
		Virtual Method Slot: 65535

	Method: IsDead:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0106D850
		Ram Offset 0x18106e450
		Virtual Method Slot: 65535

	Method: GetMapMenu:
		Accessibility: Private
		Return Type: ProjectM.UI.MapMenu
		File Offset 0x0106D020
		Ram Offset 0x18106dc20
		Virtual Method Slot: 65535

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0106F4F0
		Ram Offset 0x1810700f0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0106F890
		Ram Offset 0x181070490
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0106FA30
		Ram Offset 0x181070630
		Virtual Method Slot: 13

	Method: OnMapIconHoverChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0106F4E0
		Ram Offset 0x1810700e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hover
			Type: System.Boolean
			Default Value: 
	Method: RenderTooltip:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01074370
		Ram Offset 0x181074f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: mapMenu
			Type: ProjectM.UI.MapMenu
			Default Value: 
		Parameter 2:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 4:
			Name: serverTimeAccessor
			Type: SingletonAccessor`1<ProjectM.ServerTime>
			Default Value: 
		Parameter 5:
			Name: servantMissionSettingsAccessor
			Type: SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton>
			Default Value: 
		Parameter 6:
			Name: abortMissionPopup
			Type: ProjectM.UI.MapMenu_AbortMissionPopup
			Default Value: 
		Parameter 7:
			Name: teamChecker
			Type: ProjectM.TeamChecker
			Default Value: 
		Parameter 8:
			Name: managedDataRegistry
			Type: ProjectM.ManagedDataRegistry
			Default Value: 
		Parameter 9:
			Name: tooltipType
			Type: ProjectM.UI.MapTooltipType
			Default Value: 
		Parameter 10:
			Name: mapZoneTooltipData
			Type: ProjectM.UI.MapZoneTooltipData
			Default Value: 
		Parameter 11:
			Name: pylonTooltipData
			Type: ProjectM.UI.PylonTooltipData
			Default Value: 
	Method: CalcMapRegionNameAlpha:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0106C9C0
		Ram Offset 0x18106d5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoomScale
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: minScale
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxScale
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: alphaStartThreshold
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: alphaEndThreshold
			Type: System.Single
			Default Value: 
	Method: MapIconTargetIsInUserRespawnPointOwnerBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0106DBE0
		Ram Offset 0x18106e7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: mapIconTargetEntityComp
			Type: ProjectM.MapIconTargetEntity
			Default Value: 
		Parameter 3:
			Name: spawnPointBufferIndexOut
			Type: System.Int32
			Default Value: 
	Method: MapIconTargetIsInUserRespawnPointOwnerBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0106DD90
		Ram Offset 0x18106e990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnPointBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer>
			Default Value: 
		Parameter 1:
			Name: mapIconTargetEntityComp
			Type: ProjectM.MapIconTargetEntity
			Default Value: 
		Parameter 2:
			Name: spawnPointBufferIndexOut
			Type: System.Int32
			Default Value: 
	Method: SendSpawnEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010748D0
		Ram Offset 0x1810754d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: respawn
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: spawnLocationSelector
			Type: ProjectM.SpawnLocationSelector
			Default Value: 
		Parameter 2:
			Name: spawnLocationIcon
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 3:
			Name: spawnLocationIndex
			Type: System.Int32
			Default Value: 
	Method: SpawnButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01074E50
		Ram Offset 0x181075a50
		Virtual Method Slot: 65535

	Method: UpdateContextEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010767A0
		Ram Offset 0x1810773a0
		Virtual Method Slot: 65535

	Method: IsPositionInRevealedArea:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0106DAB0
		Ram Offset 0x18106e6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rectTransform
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: revealMaskTexture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 2:
			Name: worldToAnchoredSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 3:
			Name: worldPosition
			Type: UnityEngine.Vector2
			Default Value: 
	Method: IsPositionInRevealedArea:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0106D8C0
		Ram Offset 0x18106e4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rectTransform
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: revealMaskTexture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 2:
			Name: anchoredPosition
			Type: UnityEngine.Vector2
			Default Value: 
	Method: CheckShowPolygon:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0106CA40
		Ram Offset 0x18106d640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rectTransform
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: revealMaskTexture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 2:
			Name: worldToAnchoredSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 3:
			Name: mapMousePosition
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 4:
			Name: polygon
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
			Default Value: 
	Method: UpdateHelpText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010769B0
		Ram Offset 0x1810775b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayerExists
			Type: System.Boolean
			Default Value: 
	Method: HideHelpText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0106D700
		Ram Offset 0x18106e300
		Virtual Method Slot: 65535

	Method: ShowHelpText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01074D10
		Ram Offset 0x181075910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: color
			Type: System.Nullable`1<UnityEngine.Color>
			Default Value: 
	Method: DeleteCustomMapMarker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0106CBD0
		Ram Offset 0x18106d7d0
		Virtual Method Slot: 65535

	Method: CalcFitOnScreenScale:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0106C960
		Ram Offset 0x18106d560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapWidth
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: mapHeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: windowWidth
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: windowHeight
			Type: System.Single
			Default Value: 
	Method: AdjustZoomScale:
		Accessibility: Private
		Return Type: System.ValueTuple`2<System.Single, System.Single>
		File Offset 0x0106C7A0
		Ram Offset 0x18106d3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
		Parameter 1:
			Name: defaultScale
			Type: System.Single
			Default Value: 
	Method: AdjustPan:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0106C4E0
		Ram Offset 0x18106d0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentRect
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: mapRect
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 2:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
		Parameter 3:
			Name: defaultScale
			Type: System.Single
			Default Value: 
	Method: SetZoneOffsetAndScale:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01074C90
		Ram Offset 0x181075890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
		Parameter 1:
			Name: offsetAndScale
			Type: ProjectM.UI.OffsetAndScale
			Default Value: 
	Method: GetZoneOffsetAndScale:
		Accessibility: Private
		Return Type: ProjectM.UI.OffsetAndScale
		File Offset 0x0106D1A0
		Ram Offset 0x18106dda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
		Parameter 1:
			Name: defaultScale
			Type: System.Single
			Default Value: 
	Method: CalcTextureSize:
		Accessibility: Private
		Return Type: UnityEngine.Vector2
		File Offset 0x0106CA20
		Ram Offset 0x18106d620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapWidth
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: mapHeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: zoomScale
			Type: System.Single
			Default Value: 
	Method: SendTeleportToWaypoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01074B60
		Ram Offset 0x181075760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromWaypointId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: targetWaypointId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: TravelToNetherWorld_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01075130
		Ram Offset 0x181075d30
		Virtual Method Slot: 65535

	Method: SetMapActive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01074C30
		Ram Offset 0x181075830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: SetMapActiveNoText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01074BE0
		Ram Offset 0x1810757e0
		Virtual Method Slot: 65535

	Method: TryGetZoneMapData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x010753C0
		Ram Offset 0x181075fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainManager
			Type: ProjectM.Terrain.TerrainManager
			Default Value: 
		Parameter 1:
			Name: zoneMapTexture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 2:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 3:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: TryGetPlayerChunk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x010751D0
		Ram Offset 0x181075dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainManager
			Type: ProjectM.Terrain.TerrainManager
			Default Value: 
		Parameter 1:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: FindZoneEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0106CDC0
		Ram Offset 0x18106d9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: FindZoneEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0106CC40
		Ram Offset 0x18106d840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01076DC0
		Ram Offset 0x1810779c0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__43_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01075730
		Ram Offset 0x181076330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.MapMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__43_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01075790
		Ram Offset 0x181076390
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0106DEB0
		Ram Offset 0x18106eab0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetMapMenu_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01075A60
		Ram Offset 0x181076660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01075BC0
		Ram Offset 0x1810767c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01075D20
		Ram Offset 0x181076920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01075EB0
		Ram Offset 0x181076ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010760B0
		Ram Offset 0x181076cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01076280
		Ram Offset 0x181076e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01076410
		Ram Offset 0x181077010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob5_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010765A0
		Ram Offset 0x1810771a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindPlayerZone_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01075900
		Ram Offset 0x181076500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindPlayerZone2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010757A0
		Ram Offset 0x1810763a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000E54$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106D800
		Ram Offset 0x18106e400
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindPlayerZone_RunWithoutJobSystem_00000E8A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106D7B0
		Ram Offset 0x18106e3b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindPlayerZone2_RunWithoutJobSystem_00000E93$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0106D760
		Ram Offset 0x18106e360
		Virtual Method Slot: 65535
