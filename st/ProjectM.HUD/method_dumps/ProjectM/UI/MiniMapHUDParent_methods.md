Type: MiniMapHUDParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Boolean get_IsHovered()
		System.Boolean _IsHovered = this._IsHovered
		return _IsHovered



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Boolean get_AnyButtonHovered()
		System.Boolean _ButtonHovered = this._ButtonHovered
		return _ButtonHovered



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> get_MapZoneAreaMarkerCache()
		StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> _MapZoneAreaMarkerCache = this._MapZoneAreaMarkerCache
		return _MapZoneAreaMarkerCache



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> get_MapMarkerCache1()
		StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> _MapMarkerCache1 = this._MapMarkerCache1
		return _MapMarkerCache1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> get_MapMarkerCache2()
		StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> _MapMarkerCache2 = this._MapMarkerCache2
		return _MapMarkerCache2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Void Initialize()

		if (this._Initialized == False)
		    ProjectM.UI.MapZoneAreaMarker mapZoneAreaMarkerPrefab = this.MapZoneAreaMarkerPrefab
		    UnityEngine.RectTransform mapZoneMarkerNode = this.MapZoneMarkerNode
		    StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapZoneAreaMarker>()
		    ulong local4 = 0
		    System.Int32 -1 = 4294967295

		    uI_Cache..ctor(mapZoneAreaMarkerPrefab, mapZoneMarkerNode, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this._MapZoneAreaMarkerCache = uI_Cache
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
		    this._MapMarkerCache1 = uI_Cache3
		    ProjectM.UI.MapMarker mapMarkerPrefab2 = this.MapMarkerPrefab
		    UnityEngine.RectTransform mapMarkerNode2 = this.MapMarkerNode2
		    StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker> uI_Cache4 = new StunShared.UI.UI_Cache`1<ProjectM.UI.MapMarker>()
		    System.Int32 -1 = 4294967295

		    uI_Cache4..ctor(mapMarkerPrefab2, mapMarkerNode2, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this._MapMarkerCache2 = uI_Cache4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		this._IsHovered = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this._IsHovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Void ButtonPointerEnter()
		this._ButtonHovered = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Void ButtonPointerExit()
		this._ButtonHovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDParent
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

	Declaring Type: ProjectM.UI.MiniMapHUDParent
	System.Void .ctor()

		base..ctor()
		return


