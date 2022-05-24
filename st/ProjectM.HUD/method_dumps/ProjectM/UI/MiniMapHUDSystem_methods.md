Type: MiniMapHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Boolean get_LockRotation()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface = clientSettings.Interface
		System.Boolean lockMinimapRotation = interface.LockMinimapRotation
		return lockMinimapRotation
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void set_LockRotation(System.Boolean value)
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface = clientSettings.Interface
		interface.LockMinimapRotation = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.UI.RevealMapPresentationSystem existingSystem4 = world4.GetExistingSystem<ProjectM.UI.RevealMapPresentationSystem>()
		this._RevealMapPresentationSystem = existingSystem4
		ulong local13 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant24

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.WorldZoneCollectionQueries worldZoneCollectionQueries = ProjectM.WorldZoneCollectionQueries.Create()
		this._WorldZoneCollectionQueries = constant28
		Unity.Entities.EntityQuery zoneQuery = worldZoneCollectionQueries.ZoneQuery
		ulong local23 = 0
		this._WorldZoneCollectionQueries.ZoneQuery = zoneQuery

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local23
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 505) //(IInputContext inputContext, World contextOwner, Int32 order)
		this._MapScale = 0.75
		this._LastMapRotation = 3.4028235E+38
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Boolean TryInitializeMiniMap()
		ProjectM.UI.MiniMapHUDParent _MiniMapParent = this._MiniMapParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_MiniMapParent, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 == False)
		        ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		        ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		          = uIComponents2.
		          = uIComponents2.

		        ProjectM.UI.MiniMapHUDParent miniMapHUDParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.MiniMapHUDParent>()
		        this._MiniMapParent = miniMapHUDParent
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent2 = this._MiniMapParent

		        if (_MiniMapParent2._Initialized == False)
		            ProjectM.UI.MapZoneAreaMarker mapZoneAreaMarkerPrefab = _MiniMapParent2.MapZoneAreaMarkerPrefab
		            UnityEngine.RectTransform mapZoneMarkerNode = _MiniMapParent2.MapZoneMarkerNode
		            StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>()
		            ulong local17 = 0
		            System.Int32 -1 = 4294967295

		            uI_Cache..ctor(mapZoneAreaMarkerPrefab, mapZoneMarkerNode, -1, local17) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		            _MiniMapParent2._MapZoneAreaMarkerCache = uI_Cache
		            ProjectM.UI.MapZoneAreaMarker castleBorderPrefab = _MiniMapParent2.CastleBorderPrefab
		            UnityEngine.RectTransform castleBorderMarkerNode = _MiniMapParent2.CastleBorderMarkerNode
		            StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> uI_Cache2 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>()
		            System.Int32 -1 = 4294967295

		            uI_Cache2..ctor(castleBorderPrefab, castleBorderMarkerNode, -1, local17) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		            _MiniMapParent2.CastleBorderCache = uI_Cache2
		            ProjectM.UI.MapMarker mapMarkerPrefab = _MiniMapParent2.MapMarkerPrefab
		            UnityEngine.RectTransform mapMarkerNode1 = _MiniMapParent2.MapMarkerNode1
		            StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> uI_Cache3 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>()
		            System.Int32 -1 = 4294967295

		            uI_Cache3..ctor(mapMarkerPrefab, mapMarkerNode1, -1, local17) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		            _MiniMapParent2._MapMarkerCache1 = uI_Cache3
		            ProjectM.UI.MapMarker mapMarkerPrefab2 = _MiniMapParent2.MapMarkerPrefab
		            UnityEngine.RectTransform mapMarkerNode2 = _MiniMapParent2.MapMarkerNode2
		            StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> uI_Cache4 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>()
		            System.Int32 -1 = 4294967295

		            uI_Cache4..ctor(mapMarkerPrefab2, mapMarkerNode2, -1, local17) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		            _MiniMapParent2._MapMarkerCache2 = uI_Cache4
		            _MiniMapParent2._Initialized = True
		        endif
                
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent3 = this._MiniMapParent
		        UnityEngine.UI.Button zoomInButton = _MiniMapParent3.ZoomInButton
		        UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = zoomInButton.m_OnClick
		        UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		        unityAction..ctor(this, {'<TryInitializeMiniMap>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        m_OnClick.AddListener(unityAction) //(UnityAction call)
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent4 = this._MiniMapParent
		        UnityEngine.UI.Button zoomOutButton = _MiniMapParent4.ZoomOutButton
		        UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = zoomOutButton.m_OnClick
		        UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		        unityAction2..ctor(this, {'<TryInitializeMiniMap>b__17_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent5 = this._MiniMapParent
		        UnityEngine.UI.Button toggleMapRotationButton = _MiniMapParent5.ToggleMapRotationButton
		        UnityEngine.UI.Button/ButtonClickedEvent m_OnClick3 = toggleMapRotationButton.m_OnClick
		        UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		        unityAction3..ctor(this, {'<TryInitializeMiniMap>b__17_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		        return True
		    endif
            
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0
		System.Int32 112 = 112
		ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0 enumeratorInstance = new ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		System.Boolean boolean = this.TryInitializeMiniMap()

		if (boolean != False)
		    ProjectM.UI.MiniMapHUDParent _MiniMapParent = this._MiniMapParent

		    UnityEngine.GameObject gameObject = _MiniMapParent.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent2 = this._MiniMapParent
		        UnityEngine.UI.Image toggleMapRotationImage = _MiniMapParent2.ToggleMapRotationImage

		        UnityEngine.GameObject gameObject2 = toggleMapRotationImage.gameObject
		        ulong local24 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		        ProjectM.InterfaceSettings interface = clientSettings.Interface
		        System.Boolean local27 = interface.LockMinimapRotation == local1

		        StunShared.UI.UIHelper.SetActive(gameObject2, local27) //(GameObject gameObject, Boolean isActive)
		        ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		        System.Boolean hasLocalUser = .HasLocalUser

		        if (hasLocalUser == False)
                    goto INSN_180828E66
                endif
		        ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem

		        System.Boolean hasLocalControlled = .HasLocalControlled

		        if (hasLocalControlled == False)
                    goto INSN_180828E66
                endif
		        ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		        ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem3.LocalUser
		        enumeratorInstance.localUserEntity = localUser
		        ProjectM.UI.UIDataSystem _UIDataSystem4 = this._UIDataSystem
		        Unity.Entities.Entity controlledEntity = _UIDataSystem4.LocalUser.ControlledEntity
		        enumeratorInstance.localPlayerEntity = controlledEntity
		        ProjectM.UI.UIDataSystem _UIDataSystem5 = this._UIDataSystem
		        System.Single single = _UIDataSystem5.LocalUser.CharacterPosition.z
		        enumeratorInstance.playerTranslation.z = single
		        System.Single single2 = _UIDataSystem5.LocalUser.CharacterPosition.z

		        ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		        ProjectM.UI.RevealMapPresentationSystem _RevealMapPresentationSystem = this._RevealMapPresentationSystem

		        UnityEngine.Texture2D revealTexture = _RevealMapPresentationSystem.GetRevealTexture()
		        enumeratorInstance.serverTime = local1

		        System.Boolean boolean2 = .HasSingleton()

		        if (boolean2 != False)

		            T singleton = .GetSingleton()
		        endif
                
		        System.Single _MapScale = this._MapScale
		        this._CurrentZoneData.MapScale = _MapScale
		        this._CurrentZoneData.CurrentChunk = terrainChunk

		        System.Boolean boolean3 = this.TryGetZoneMapData()
		        this._CurrentZoneData = boolean3

		        if (boolean3 == False)
                    goto INSN_180827141
                endif

		        System.String string = local1.ToString()
		        System.Single _MapScale2 = this._MapScale

		        System.Boolean boolean4 = local1.System.IConvertible.ToBoolean()
		        System.Single local57 =  * this._MapScale

		        UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()
		        System.Single single3 = matrix4x4.m01
		        System.Single single4 = matrix4x4.m02
		        System.Single single5 = matrix4x4.m03

		        ProjectM.MapUtils.UpdateMatrixGlobalMap()
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent3 = this._MiniMapParent
		        UnityEngine.UI.RawImage mapTexture = _MiniMapParent3.MapTexture

		        mapTexture.texture = local1

		        UnityEngine.RectTransform rectTransform = mapTexture.rectTransform

		        rectTransform.set_sizeDelta()

		        UnityEngine.RectTransform rectTransform2 = mapTexture.rectTransform
		        ulong local74 = 0

		        UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		        rectTransform2.anchoredPosition = zero
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent4 = this._MiniMapParent
		        UnityEngine.UI.RawImage mapTexture2 = _MiniMapParent4.MapTexture

		        UnityEngine.Material materialForRendering = mapTexture2.materialForRendering

		        materialForRendering.SetTexture("_RevealAlphaTexture", revealTexture) //(String name, Texture value)
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent5 = this._MiniMapParent
		        UnityEngine.UI.RawImage mapTexture3 = _MiniMapParent5.MapTexture

		        UnityEngine.Material materialForRendering2 = mapTexture3.materialForRendering

		        materialForRendering2.SetTexture("_MapTexture", local1) //(String name, Texture value)
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent6 = this._MiniMapParent
		        UnityEngine.UI.RawImage mapTexture4 = _MiniMapParent6.MapTexture

		        UnityEngine.Material materialForRendering3 = mapTexture4.materialForRendering

		        materialForRendering3.SetVector("_VisionData", local2) //(String name, Vector4 value)

		        INSN_180827141:

		        this.SetMapActive()

		        if (this._CurrentZoneData == local1)
                    goto INSN_180828E17
                endif
		        UnityEngine.Matrix4x4 worldToAnchoredSpace = this._CurrentZoneData.WorldToAnchoredSpace
		        enumeratorInstance.worldToAnchoredSpace = worldToAnchoredSpace
		        System.Single single6 = this._CurrentZoneData.WorldToAnchoredSpace.m01
		        enumeratorInstance.worldToAnchoredSpace.m01 = single6
		        System.Single single7 = this._CurrentZoneData.WorldToAnchoredSpace.m02
		        enumeratorInstance.worldToAnchoredSpace.m02 = single7
		        System.Single single8 = this._CurrentZoneData.WorldToAnchoredSpace.m03
		        enumeratorInstance.worldToAnchoredSpace.m03 = single8

		        UnityEngine.Matrix4x4 matrix4x42 = Unity.Mathematics.float4x4.op_Implicit()
		        System.Single single9 = matrix4x42.m01
		        System.Single single10 = matrix4x42.m02
		        System.Single single11 = matrix4x42.m03
		        System.Single single12 = enumeratorInstance.playerTranslation.z

		        [instruction error - managed method being called is null]
		          = single12.

		        UnityEngine.Vector3 vector3 = .MultiplyPoint()
		        System.Single single13 = vector3.z

		        [instruction error - managed method being called is null]
		          = single13.
		        System.Single local107 = single10 * 0.5
		        System.Single local108 = single10 * 0.5
		        UnityEngine.Matrix4x4 worldToAnchoredSpace2 = enumeratorInstance.worldToAnchoredSpace
		        System.Single single14 = enumeratorInstance.worldToAnchoredSpace.m01
		        System.Single single15 = enumeratorInstance.worldToAnchoredSpace.m02
		        System.Single single16 = enumeratorInstance.worldToAnchoredSpace.m03

		        UnityEngine.Vector3 anchoredPosition = ProjectM.MapUtils.GetAnchoredPosition()
		        System.Single single17 = anchoredPosition.z
		        enumeratorInstance.playerAnchoredPosition.z = single17
		        ulong local118 = 0

		        ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		        ProjectM.InterfaceSettings interface2 = clientSettings2.Interface

		        if (interface2.LockMinimapRotation != local1)
                    goto INSN_18082750E
                endif
		        ProjectM.UI.UIDataSystem _UIDataSystem6 = this._UIDataSystem

		        if ( == local1)
                    goto INSN_18082750E
                endif

		        T value = .Value
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        UnityEngine.Vector3 eulerAngles = .eulerAngles
		        System.Single single18 = eulerAngles.z

		        INSN_18082750E:
		        ulong local128 = 0
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent7 = this._MiniMapParent
		        UnityEngine.UI.RawImage mapTexture5 = _MiniMapParent7.MapTexture

		        UnityEngine.RectTransform rectTransform3 = mapTexture5.rectTransform

		        UnityEngine.Vector2 pivot = rectTransform3.pivot

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        rectTransform3.pivot = pivot
		        System.Single _LastMapRotation = this._LastMapRotation
		        this._LastMapRotation = local128
		        ulong local139 = 0
		        ulong local140 = 0

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(_LastMapRotation, local140, local139) //(Single x, Single y, Single z)

		        rectTransform3.set_rotation()
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent8 = this._MiniMapParent
		        ProjectM.UI.MinimapCompass compass = _MiniMapParent8.Compass
		        UnityEngine.RectTransform rectTransform4 = compass.RectTransform

		        UnityEngine.Quaternion localRotation = .localRotation

		        System.Boolean boolean5 = UnityEngine.Quaternion.op_Inequality()

		        if (boolean5 == False)
                    goto INSN_1808276B8
                endif
		        UnityEngine.RectTransform rectTransform5 = compass.RectTransform

		        rectTransform5.set_localRotation()

		        INSN_1808276B8:
		        UnityEngine.RectTransform[] markers = compass.Markers

		        while (local1 < markers.Length)
		            UnityEngine.RectTransform rectTransform6 = markers[local1]

		            UnityEngine.Quaternion rotation = .rotation

		            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		            System.Boolean boolean6 = UnityEngine.Quaternion.op_Inequality()

		            if (boolean6 != False)
		                UnityEngine.RectTransform[] markers2 = compass.Markers
		                UnityEngine.RectTransform rectTransform7 = markers2[local1]

		                UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		                rectTransform7.set_rotation()
		            endif
                    
		            local1 += 1
		            UnityEngine.RectTransform[] markers3 = compass.Markers
		        endwhile
                
		        enumeratorInstance.visionRange = local1
		        ulong local173 = 0
		        Unity.Entities.Entity localUserEntity = enumeratorInstance.localUserEntity

		        System.Boolean boolean7 = Unity.Entities.Entity.op_Inequality(localUserEntity, local1) //(Entity lhs, Entity rhs)

		        if (boolean7 == False)
                    goto INSN_180827A15
                endif

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.Vision componentData = .GetComponentData<ProjectM.Vision>()

		        [instruction error - managed method being called is null]
		        enumeratorInstance.visionRange = constant194
		        System.Single single19 = enumeratorInstance.playerTranslation.z

		        Unity.Mathematics.float4 float4 = Unity.Mathematics.math.mul()

		        Unity.Mathematics.float4 float42 = Unity.Mathematics.math.mul()
		        System.Single local193 =  * 0.75
		        System.Single local194 =  * 1.25
		        enumeratorInstance.visionRange = local194

		        [instruction error - managed method being called is null]
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent9 = this._MiniMapParent
		        UnityEngine.UI.RawImage mapTexture6 = _MiniMapParent9.MapTexture

		        UnityEngine.Material materialForRendering4 = mapTexture6.materialForRendering

		        materialForRendering4.SetVector("_VisionData", local173) //(String name, Vector4 value)

		        INSN_180827A15:
		        ulong local200 = 0
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator allocator)
		        enumeratorInstance.mapIconRenderData = local200
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent10 = this._MiniMapParent
		        StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> _MapZoneAreaMarkerCache = _MiniMapParent10._MapZoneAreaMarkerCache

		        _MapZoneAreaMarkerCache.StartUpdate()
		        ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_1 enumeratorInstance2 = new ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_1()

		        enumeratorInstance2..ctor()

		        Unity.Entities.World world = base.World

		        ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()

		        ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(existingSystem) //(ComponentSystemBase system)
		        enumeratorInstance2.spatialLookupMap = constant225
		        Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = lookupParamsAndComplete.BoundsType
		        enumeratorInstance2.spatialLookupMap.BoundsType = boundsType
		        Unity.Entities.LookupCache m_Cache = lookupParamsAndComplete.BoundsType.m_Cache
		        enumeratorInstance2.spatialLookupMap.BoundsType.m_Cache = m_Cache
		        Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParamsAndComplete.DestroyType
		        enumeratorInstance2.spatialLookupMap.DestroyType = destroyType
		        Unity.Entities.LookupCache m_Cache2 = lookupParamsAndComplete.DestroyType.m_Cache
		        enumeratorInstance2.spatialLookupMap.DestroyType.m_Cache = m_Cache2
		        System.Single single20 = enumeratorInstance.playerTranslation.z

		        Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		        ulong local217 = 0

		        ..ctor()
		        enumeratorInstance2.playerBounds = local217
		        ulong local218 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void DeleteCustomMapMarker()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local3 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DeleteMapMarkerEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Single GetCameraRotation()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		if ( != 0)

		    T value = .Value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    UnityEngine.Vector3 eulerAngles = .eulerAngles
		    return constant14
		endif
        
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void SetMapActive(System.Boolean active)
		ProjectM.UI.MiniMapHUDParent _MiniMapParent = this._MiniMapParent
		UnityEngine.UI.RawImage mapTexture = _MiniMapParent.MapTexture

		UnityEngine.GameObject gameObject = mapTexture.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, active) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Boolean TryGetZoneMapData(ProjectM.Terrain.TerrainManager terrainManager, ProjectM.Terrain.TerrainChunk currentPlayerChunk, UnityEngine.Texture2D& zoneMapTexture, Unity.Mathematics.float4x4& projectionMatrix, ProjectM.Terrain.WorldZone& zoneType)

		if (constant1 == 0)
		endif
        
		ulong local6 = 0
		zoneMapTexture. = local6
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = terrainManager._TerrainChunkMetadatas

		System.Boolean boolean = .TryGetValue(currentPlayerChunk, local6) //(TKey key, TValue& item)

		if (boolean != False)
            goto INSN_1808293BD
        endif
		return local8

		INSN_1808293BD:

		ProjectM.Terrain.TerrainChunkMetadata component = .GetComponent<ProjectM.Terrain.TerrainChunkMetadata>()
		  = component.
		  = component.

		if (constant21 == 3)
            goto INSN_18082946F
        endif

		if (constant21 == 2)
            goto INSN_18082946F
        endif

		INSN_18082946F:

		Unity.Entities.Entity entity = this.FindZoneEntity(currentPlayerChunk, 1) //(TerrainChunk currentChunk, WorldZone zoneType)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.ManagedWorldZoneData>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18082939D
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Terrain.ManagedWorldZoneData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Terrain.ManagedWorldZoneData>(entityManager2, entity) //(EntityManager manager, Entity entity)
		UnityEngine.Texture2D mapTexture = componentData.MapTexture
		zoneMapTexture. = mapTexture
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Boolean TryGetPlayerChunk(ProjectM.Terrain.TerrainManager terrainManager, ProjectM.Terrain.TerrainChunk terrainChunk, ProjectM.Terrain.WorldZone& zoneType)
		ulong local4 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = terrainManager._TerrainChunkMetadatas

		System.Boolean boolean = .TryGetValue(terrainChunk, local4) //(TKey key, TValue& item)

		if (boolean == False)
		    return boolean
		endif
        

		ProjectM.Terrain.TerrainChunkMetadata component = .GetComponent<ProjectM.Terrain.TerrainChunkMetadata>()
		  = component.
		  = component.
		zoneType.value__ = 0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	Unity.Entities.Entity FindZoneEntity(ProjectM.Terrain.TerrainChunk currentChunk, ProjectM.Terrain.WorldZone zoneType)
		System.Int32 local4 = zoneType.value__
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindPlayerZone_entityQuery = this.<>FindPlayerZone_entityQuery
		ulong local14 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindPlayerZone_profilerMarker = this.<>FindPlayerZone_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_FindPlayerZone>(local10, <>FindPlayerZone_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant14 != 0)
            goto INSN_180825CCE
        endif

		[instruction error - managed method being called is null]
		return local5

		INSN_180825CCE:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		ProjectM.UI.MiniMapHUDParent _MiniMapParent = this._MiniMapParent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_MiniMapParent, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.MiniMapHUDParent _MiniMapParent2 = this._MiniMapParent

		    if (_MiniMapParent2._ButtonHovered != False)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void <TryInitializeMiniMap>b__17_0()
		System.Single _MapScale = this._MapScale

		System.Boolean isNaN = System.Single.IsNaN(_MapScale) //(Single f)

		if (isNaN == False)

		    if (_MapScale <= 3)
		        this._MapScale = _MapScale
		        return
		    endif
            
		    this._MapScale = 3
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void <TryInitializeMiniMap>b__17_1()
		System.Single _MapScale = this._MapScale

		System.Boolean isNaN = System.Single.IsNaN(_MapScale) //(Single f)

		if (isNaN == False)
		    this._MapScale = _MapScale
		    return
		endif
        
		this._MapScale = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void <TryInitializeMiniMap>b__17_2()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface = clientSettings.Interface
		System.Boolean lockMinimapRotation = interface.LockMinimapRotation
		ulong local5 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface2 = clientSettings2.Interface
		System.Boolean local8 = lockMinimapRotation == False
		interface2.LockMinimapRotation = local8
		ulong local9 = 0

		ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		ulong local11 = 0
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings3.SaveToPath(localPath, True, local11) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant26 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TileModelSpatialLookupMap", {'constant26' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TileModelSpatialLookupMap_profilerMarker = intPtr
		System.Int64 local12 = 1
		Unity.Entities.EntityQueryDesc[] local13 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local13[0] = entityQueryDesc
		System.Int64 local16 = 2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorder>()
		local17[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorderEntry>()
		local17[1] = componentType2
		entityQueryDesc.All = local17

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant45
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local24 = 0
		ulong local25 = 0
		System.Int32 constant51 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant51' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.MiniMapHUDSystem.<>GetEntityQuery_ForUpdateMapIconPositions_From()
		this.<>UpdateMapIconPositions_entityQuery = constant53
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant63 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateMapIconPositions", {'constant63' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateMapIconPositions_profilerMarker = intPtr3

		if (constant64 == local9)
		endif
        
		System.Int64 local38 = 1
		Unity.Entities.EntityQueryDesc[] local39 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local39[0] = entityQueryDesc2
		System.Int64 local42 = 1
		Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local43[0] = componentType3
		entityQueryDesc2.All = local43

		[instruction error - managed method being called is null]
		this.<>FindPlayerZone_entityQuery = constant79
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local48 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local48, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_FindPlayerZone.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local52 = 0
		ulong local53 = 0
		System.Int32 constant89 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindPlayerZone", {'constant89' (constant value of type System.UInt16)}, local52, local53) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindPlayerZone_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorder>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PathRecorderEntry>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateMapIconPositions_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindPlayerZone_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	static System.Void Initialize$<>c__DisplayClass_TileModelSpatialLookupMap_RunWithoutJobSystem_00000F1A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateMapIconPositions_RunWithoutJobSystem_00000F2A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem
	static System.Void Initialize$<>c__DisplayClass_FindPlayerZone_RunWithoutJobSystem_00000F33$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


