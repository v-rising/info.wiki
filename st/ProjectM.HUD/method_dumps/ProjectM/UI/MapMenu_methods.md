Type: MapMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenu
	System.Void Initialize()

		if (this._Initialized == False)
		    ProjectM.UI.MapZoneAreaMarker mapZoneAreaMarkerPrefab = this.MapZoneAreaMarkerPrefab
		    UnityEngine.RectTransform mapZoneMarkerNode = this.MapZoneMarkerNode
		    StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>()
		    ulong local4 = 0
		    System.Int32 -1 = 4294967295

		    uI_Cache..ctor(mapZoneAreaMarkerPrefab, mapZoneMarkerNode, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this.MapZoneAreaMarkerCache = uI_Cache
		    ProjectM.UI.MapZoneAreaMarker castleBorderPrefab = this.CastleBorderPrefab
		    UnityEngine.RectTransform castleBorderMarkerNode = this.CastleBorderMarkerNode
		    StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> uI_Cache2 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>()
		    System.Int32 -1 = 4294967295

		    uI_Cache2..ctor(castleBorderPrefab, castleBorderMarkerNode, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this.CastleBorderCache = uI_Cache2
		    ProjectM.UI.MapMarker mapMarkerPrefab = this.MapMarkerPrefab
		    UnityEngine.RectTransform mapMarkerNode1 = this.MapMarkerNode1
		    StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> uI_Cache3 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>()
		    System.Int32 -1 = 4294967295

		    uI_Cache3..ctor(mapMarkerPrefab, mapMarkerNode1, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this.MapMarkerCache1 = uI_Cache3
		    ProjectM.UI.MapMarker mapMarkerPrefab2 = this.MapMarkerPrefab
		    UnityEngine.RectTransform mapMarkerNode2 = this.MapMarkerNode2
		    StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> uI_Cache4 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>()
		    System.Int32 -1 = 4294967295

		    uI_Cache4..ctor(mapMarkerPrefab2, mapMarkerNode2, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this.MapMarkerCache2 = uI_Cache4
		    ProjectM.UI.MapRegionNameEntry mapRegionNamePrefab = this.MapRegionNamePrefab
		    UnityEngine.RectTransform mapRegionNamesNode = this.MapRegionNamesNode
		    StunShared.UI.UI_Cache`1<ProjectM.UI.MapRegionNameEntry> uI_Cache5 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapRegionNameEntry>()
		    System.Int32 -1 = 4294967295

		    uI_Cache5..ctor(mapRegionNamePrefab, mapRegionNamesNode, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this.MapRegionNameCache = uI_Cache5
		    ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		    InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		    UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		    StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		    System.Int32 -1 = 4294967295

		    entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    controllerInputContexts.EntryGroup = entryGroup
		    ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		    StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		    System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__65_0 = ProjectM.UI.MapMenu/<>c.<>9__65_0

		    if (<>9__65_0 == 0)
		        ProjectM.UI.MapMenu/<>c <>c = ProjectM.UI.MapMenu/<>c.<>9
		        System.Action`2<InputContextEntry,InputContextEntry/Data> action = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		        action..ctor(<>c, {'<Initialize>b__65_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.UI.MapMenu/<>c.<>9 = action
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenu
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenu
	UnityEngine.Sprite GetCastleSprite(System.Int32 id)

		if (id != 0)
		    UnityEngine.Sprite[] castleIconArray = this.CastleIconArray
		    UnityEngine.Sprite sprite = castleIconArray[id]
		    return sprite
		endif
        
		ulong local4 = 0
		return local4
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenu
	System.Void .ctor()
		this.MaxZoomScale = 8

		base..ctor()
		return


