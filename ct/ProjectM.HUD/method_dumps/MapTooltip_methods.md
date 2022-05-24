Type: MapTooltip


	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void Awake()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Transform parent = transform.parent

		UnityEngine.RectTransform component = parent.GetComponent<UnityEngine.RectTransform>()
		this._ParentRect = component
		StunShared.UI.UI_Cache`1<MapTooltipItemEntry> uI_Cache = new StunShared.UI.UI_Cache`1<MapTooltipItemEntry>()

		uI_Cache..ctor()
		this._ItemsCache = uI_Cache
		ulong local11 = 0
		this._CurrentId = local11
		this. = local11
		this._CurrentId.PylonTeam = local11
		this. = local11
		this. = local11
		this. = local11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void Show(Unity.Entities.EntityManager entityManager, ProjectM.Terrain.MapZoneData& mapZoneData, Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneDiscoverableElement>& discoverablesArray, UnityEngine.Bounds targetBounds, ProjectM.ManagedDataRegistry managedDataRegistry, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabGuidLookupMap)
		  = mapZoneData.
		ulong local7 = 0
		  = mapZoneData.
		  = mapZoneData.
		System.Single single = mapZoneData.Color.b

		ProjectM.Terrain.MapZoneId zoneId = .ZoneId

		this.CheckStartTime()

		UnityEngine.GameObject gameObject = base.gameObject
		System.Int64 local20 = 1

		StunShared.UI.UIHelper.SetActive(gameObject, local20) //(GameObject gameObject, Boolean isActive)
		UnityEngine.AnimationCurve fadeInCurve = this.FadeInCurve
		UnityEngine.CanvasGroup mainAlpha = this.MainAlpha
		System.Single _TimeNow = this._TimeNow

		System.Single single2 = fadeInCurve.Evaluate(_TimeNow) //(Single time)
		_TimeNow = single2

		mainAlpha.alpha = _TimeNow
		LocalizedText titleText = this.TitleText

		if (constant19 <= 1)
		else
		    StunLocalization.LocalizationKey lK_RestrictedAreaTitle = this.LK_RestrictedAreaTitle
		endif
        

		titleText.Set(lK_RestrictedAreaTitle) //(LocalizationKey localizationKey)
		LocalizedText titleText2 = this.TitleText

		UnityEngine.GameObject gameObject2 = titleText2.gameObject
		System.Int64 local35 = 1

		StunShared.UI.UIHelper.SetActive(gameObject2, local35) //(GameObject gameObject, Boolean isActive)
		LocalizedText charactersText = this.CharactersText

		UnityEngine.GameObject gameObject3 = charactersText.gameObject
		ulong local40 = 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local40) //(GameObject gameObject, Boolean isActive)

		if (constant25 > 1)
            goto INSN_18285C865
        endif

		INSN_18285C865:
		StunLocalization.LocalizationKey lK_RestrictedAreaDescription = this.LK_RestrictedAreaDescription
		LocalizedText descriptionText = this.DescriptionText

		descriptionText.Set(lK_RestrictedAreaDescription) //(LocalizationKey localizationKey)
		LocalizedText descriptionText2 = this.DescriptionText

		UnityEngine.GameObject gameObject4 = descriptionText2.gameObject

		System.Boolean isEmpty = descriptionText2.IsEmpty
		System.Boolean local50 = isEmpty == False

		StunShared.UI.UIHelper.SetActive(gameObject4, local50) //(GameObject gameObject, Boolean isActive)
		LocalizedText missionAbortText = this.MissionAbortText

		UnityEngine.GameObject gameObject5 = missionAbortText.gameObject
		ulong local56 = 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local56) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform mostCommonRect = this.MostCommonRect
		System.Boolean local58 = gameObject5 > 0

		UnityEngine.GameObject gameObject6 = mostCommonRect.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject6, local58) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform itemsRect = this.ItemsRect

		UnityEngine.GameObject gameObject7 = itemsRect.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject7, local58) //(GameObject gameObject, Boolean isActive)

		if (local58 == False)
            goto INSN_18285CC1E
        endif
		StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache = this._ItemsCache

		_ItemsCache.StartUpdate()

		if (gameObject7 <= 0)
            goto INSN_18285CC02
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean = _ItemsCache.TryGet<ProjectM.ManagedItemData>()

		if (boolean != False)
            goto INSN_18285CB6A
        endif

		System.Boolean boolean2 = _ItemsCache.TryGet<ProjectM.ManagedCharacterHUD>()

		if (boolean2 != False)
            goto INSN_18285CAC0
        endif

		System.Boolean boolean3 = _ItemsCache.TryGetValue(local58, local7) //(TKey key, TValue& item)

		if (boolean3 == False)
            goto INSN_18285CBE7
        endif

		System.Boolean boolean4 = _ItemsCache.HasComponent<ProjectM.CharacterHUD>()

		if (boolean4 == False)
            goto INSN_18285CBE7
        endif

		ProjectM.CharacterHUD componentData = _ItemsCache.GetComponentData<ProjectM.CharacterHUD>()
		StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache2 = this._ItemsCache
		System.Byte byte0058 = componentData.Name.bytes.byte0058
		ulong local75 = 0

		System.Boolean element = _ItemsCache2.GetElement(local7, local75) //(T& element, Int32 index)
		  = local7.
		UnityEngine.Sprite genericCharacterSprite = this.GenericCharacterSprite

		_ItemsCache2.sprite = genericCharacterSprite
		  = local7.

		INSN_18285CAC0:
		StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache3 = this._ItemsCache
		ulong local80 = 0

		System.Boolean element2 = _ItemsCache3.GetElement(local7, local80) //(T& element, Int32 index)
		  = local7.
		ulong local83 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(local7, local83) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_18285CB39
        endif
		  = local7.

		INSN_18285CB39:
		  = local7.
		  = local7.

		INSN_18285CB6A:
		StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache4 = this._ItemsCache
		ulong local87 = 0

		System.Boolean element3 = _ItemsCache4.GetElement(local7, local87) //(T& element, Int32 index)
		  = local7.
		  = local7.
		  = local7.

		_ItemsCache4.sprite = local7
		  = local7.

		_ItemsCache4.Set()

		INSN_18285CBE7:
		local7 += 1
		local7 += 4

		INSN_18285CC02:
		StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache5 = this._ItemsCache

		_ItemsCache5.EndUpdate()

		INSN_18285CC1E:

		this.GetPosition()

		this.ShowArrow()

		UnityEngine.RectTransform rect = base.Rect

		rect.pivot = local7

		UnityEngine.RectTransform rect2 = base.Rect

		rect2.anchoredPosition = local7

		UnityEngine.RectTransform rect3 = base.Rect

		UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect3) //(RectTransform layoutRoot)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void Show(Unity.Entities.EntityManager entityManager, ProjectM.UI.PylonTooltipData& pylonTooltipData, ProjectM.UI.MapTooltipType type)
		System.Int32 local4 = type.value__
		ulong local7 = 0
		  = pylonTooltipData.

		this.CheckStartTime()

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		UnityEngine.AnimationCurve fadeInCurve = this.FadeInCurve
		UnityEngine.CanvasGroup mainAlpha = this.MainAlpha
		System.Single _TimeNow = this._TimeNow

		System.Single single = fadeInCurve.Evaluate(_TimeNow) //(Single time)
		_TimeNow = single

		mainAlpha.alpha = _TimeNow
		LocalizedText titleText = this.TitleText

		UnityEngine.GameObject gameObject2 = titleText.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		LocalizedText charactersText = this.CharactersText

		UnityEngine.GameObject gameObject3 = charactersText.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject3, True) //(GameObject gameObject, Boolean isActive)
		LocalizedText descriptionText = this.DescriptionText

		UnityEngine.GameObject gameObject4 = descriptionText.gameObject
		ulong local30 = 0

		StunShared.UI.UIHelper.SetActive(gameObject4, local30) //(GameObject gameObject, Boolean isActive)
		LocalizedText missionAbortText = this.MissionAbortText

		UnityEngine.GameObject gameObject5 = missionAbortText.gameObject
		ulong local35 = 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local35) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform mostCommonRect = this.MostCommonRect

		UnityEngine.GameObject gameObject6 = mostCommonRect.gameObject
		ulong local40 = 0

		StunShared.UI.UIHelper.SetActive(gameObject6, local40) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform itemsRect = this.ItemsRect

		UnityEngine.GameObject gameObject7 = itemsRect.gameObject
		ulong local45 = 0

		StunShared.UI.UIHelper.SetActive(gameObject7, local45) //(GameObject gameObject, Boolean isActive)
		LocalizedText titleText2 = this.TitleText

		titleText2.Set(local45) //(LocalizationKey localizationKey)
		  = pylonTooltipData.

		System.String pylonTeamString = this.GetPylonTeamString()
		LocalizedText charactersText2 = this.CharactersText

		charactersText2.ForceSet(pylonTeamString) //(String text)

		this.GetPosition()
		UnityEngine.RectTransform arrowUpNode = this.ArrowUpNode
		System.Boolean local56 = entityManager == 1

		[instruction error - managed method being called is null]
		UnityEngine.RectTransform arrowRightNode = this.ArrowRightNode
		System.Boolean local59 = entityManager == 2

		[instruction error - managed method being called is null]
		UnityEngine.RectTransform arrowDownNode = this.ArrowDownNode
		System.Boolean local62 = entityManager == 3

		[instruction error - managed method being called is null]
		UnityEngine.RectTransform arrowLeftNode = this.ArrowLeftNode
		System.Boolean local65 = entityManager == 4

		[instruction error - managed method being called is null]
		ulong local67 = 0

		UnityEngine.RectTransform rect = base.Rect

		rect.pivot = local67
		ulong local70 = 0

		UnityEngine.RectTransform rect2 = base.Rect

		rect2.anchoredPosition = local70

		UnityEngine.RectTransform rect3 = base.Rect

		UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect3) //(RectTransform layoutRoot)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void ShowMission(ProjectM.Terrain.MapZoneData& mapZoneData, UnityEngine.Bounds targetBounds, ProjectM.ManagedDataRegistry managedDataRegistry, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> activeMissions, Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.ServantMissionSettingsSingleton& missionSettings, System.Double serverTime)
		. = 18446744073709551614
		ulong local10 = 0
		ulong local11 = 0
		ProjectM.PrefabGUID servantMissionAsset = mapZoneData.ServantMissionAsset

		System.Boolean boolean = .TryGet<ProjectM.ManagedMissionData>(servantMissionAsset, local10) //(PrefabGUID prefabGUID, T& component)

		if (boolean != False)
		    ProjectM.PrefabGUID servantMissionAsset2 = mapZoneData.ServantMissionAsset

		    System.Boolean boolean2 = .TryGetValue(servantMissionAsset2, local10) //(TKey key, TValue& item)

		    if (boolean2 != False)
		          = mapZoneData.
		          = mapZoneData.
		          = mapZoneData.
		        System.Single single = mapZoneData.Color.b
		        ProjectM.PrefabGUID servantMissionAsset3 = mapZoneData.ServantMissionAsset

		        ProjectM.Terrain.MapZoneId zoneId = .ZoneId
		        System.Byte zoneIndex = zoneId.ZoneIndex
		        ulong local25 = 0

		        this.CheckStartTime()

		        this.SetActiveAndFadeIn()
		        UnityEngine.RectTransform itemsRect = this.ItemsRect

		        UnityEngine.GameObject gameObject = itemsRect.gameObject
		        ulong local32 = 0

		        StunShared.UI.UIHelper.SetActive(gameObject, local32) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.RectTransform mostCommonRect = this.MostCommonRect

		        UnityEngine.GameObject gameObject2 = mostCommonRect.gameObject
		        ulong local37 = 0

		        StunShared.UI.UIHelper.SetActive(gameObject2, local37) //(GameObject gameObject, Boolean isActive)
		        LocalizedText titleText = this.TitleText

		        UnityEngine.GameObject gameObject3 = titleText.gameObject
		        System.Int64 local42 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject3, local42) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.RectTransform charactersRect = this.CharactersRect

		        [instruction error - managed method being called is null]
		        LocalizedText charactersText = this.CharactersText

		        UnityEngine.GameObject gameObject4 = charactersText.gameObject
		        ulong local50 = 0

		        StunShared.UI.UIHelper.SetActive(gameObject4, local50) //(GameObject gameObject, Boolean isActive)
		        LocalizedText titleText2 = this.TitleText
		          = local10.

		        titleText2.Set(local25) //(LocalizationKey localizationKey)

		        System.Boolean boolean3 = ProjectM.MapUtils.TryGetZoneActiveMission(mapZoneData, local25, local11) //(MapZoneData& zone, DynamicBuffer`1 activeServantMissions, ActiveServantMission& result)
		        LocalizedText missionAbortText = this.MissionAbortText

		        if (boolean3 == False)

		            UnityEngine.GameObject gameObject5 = missionAbortText.gameObject
		            ulong local59 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject5, local59) //(GameObject gameObject, Boolean isActive)
		        else

		            UnityEngine.GameObject gameObject6 = missionAbortText.gameObject
		            System.Int64 local63 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject6, local63) //(GameObject gameObject, Boolean isActive)

		            [instruction error - managed method being called is null]
		            ProjectM.UI.LocalizationTimeKeys timeKeys = this.TimeKeys

		            StunLocalization.LocalizedString localizedString = .BuildTimeString()
		            ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		            LocalizedText missionAbortText2 = this.MissionAbortText

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            System.String format = localizedKeyValue.IntValue.Format
		            System.String format2 = localizedKeyValue.FloatValue.Format
		            System.Type _ValueType = localizedKeyValue._ValueType

		            missionAbortText2.SetKeyValue()
		        endif
                
		        LocalizedText descriptionText = this.DescriptionText

		        UnityEngine.GameObject gameObject7 = descriptionText.gameObject
		        local10 += 32

		        System.Boolean isEmpty = local10.IsEmpty
		        System.Boolean local82 = isEmpty == False

		        StunShared.UI.UIHelper.SetActive(gameObject7, local82) //(GameObject gameObject, Boolean isActive)
		        LocalizedText descriptionText2 = this.DescriptionText
		          = local10.

		        descriptionText2.Set()

		        Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()

		        System.Int32 length = .Length
		        System.Boolean local89 = length > 0
		        UnityEngine.RectTransform mostCommonRect2 = this.MostCommonRect

		        UnityEngine.GameObject gameObject8 = mostCommonRect2.gameObject

		        StunShared.UI.UIHelper.SetActive(gameObject8, local89) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.RectTransform itemsRect2 = this.ItemsRect

		        UnityEngine.GameObject gameObject9 = itemsRect2.gameObject

		        StunShared.UI.UIHelper.SetActive(gameObject9, local89) //(GameObject gameObject, Boolean isActive)

		        if (local89 == False)
                    goto INSN_18285C0E3
                endif
		        StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache = this._ItemsCache

		        _ItemsCache.StartUpdate()

		        System.Int32 length2 = .Length

		        if (local10 >= length2)
                    goto INSN_18285C0C7
                endif

		        T item = .Item

		        System.Boolean boolean4 = .TryGetValue()

		        if (boolean4 == False)
                    goto INSN_18285C0B7
                endif

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.DropTableData>()

		        if (boolean5 == False)
                    goto INSN_18285C0B7
                endif

		        System.Boolean boolean6 = .HasComponent<ProjectM.DropTableDataBuffer>()

		        if (boolean6 == False)
                    goto INSN_18285C0B7
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> buffer2 = .GetBuffer<ProjectM.DropTableDataBuffer>()

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean7 = .MoveNext()

		        if (boolean7 == False)
                    goto INSN_18285C03B
                endif

		        T current = .Current

		        ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		        System.Boolean boolean8 = .TryGet<ProjectM.ManagedItemData>()

		        if (boolean8 != False)
                    goto INSN_18285BFAA
                endif

		        if (local110 != 1)
                    goto INSN_18285BE70
                endif

		        ProjectM.ManagedDataRegistry managedDataRegistry2 = .ManagedDataRegistry

		        System.Boolean boolean9 = .TryGet<ProjectM.ManagedDataDropGroup>()

		        if (boolean9 == False)
                    goto INSN_18285BE70
                endif
		        StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache2 = this._ItemsCache
		        ulong local118 = 0

		        System.Boolean element = _ItemsCache2.GetElement(local10, local118) //(T& element, Int32 index)
		          = local10.
		          = local10.
		          = local10.

		        _ItemsCache2.sprite = local10
		          = local10.

		        INSN_18285BFAA:
		        StunShared.UI.UI_Cache`1<MapTooltipItemEntry> _ItemsCache3 = this._ItemsCache
		        ulong local122 = 0

		        System.Boolean element2 = _ItemsCache3.GetElement(local10, local122) //(T& element, Int32 index)
		          = local10.
		          = local10.
		          = local10.

		        _ItemsCache3.sprite = local10
		          = local10.

		        _ItemsCache3.Set()

		        INSN_18285C03B:
		        local10 += 1
		        ulong local127 = 0

		        .Dispose()

		        if (local110 != 0)
                    goto INSN_18285C21D
                endif

		        if (local10 == 0)
                    goto INSN_18285C0B7
                endif
		        System.Int32 -1 = 4294967295

		        INSN_18285C0B7:
		        local10 += 1

		        INSN_18285C0C7:

		        .EndUpdate()

		        INSN_18285C0E3:

		        .GetPosition()

		        .ShowArrow(local10) //(ArrowDirection arrowDirection)

		        UnityEngine.RectTransform rect = .Rect

		        rect.pivot = local10

		        UnityEngine.RectTransform rect2 = .Rect

		        rect2.anchoredPosition = local10

		        UnityEngine.RectTransform rect3 = .Rect

		        UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect3) //(RectTransform layoutRoot)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.String GetPylonTeamString(Unity.Entities.EntityManager entityManager, ProjectM.Team team, Unity.Collections.NativeList`1<Unity.Entities.Entity> owners)
		  = team.

		System.Boolean boolean = .Equals()

		if (boolean != False)
		    System.Int32 _CachedMembersCount = this._CachedMembersCount

		    System.Int32 length = owners.Length

		    if (_CachedMembersCount == length)
		    else
		        System.Text.StringBuilder teamBuilder = this.TeamBuilder

		        System.Text.StringBuilder stringBuilder = teamBuilder.Clear()
		        ulong local14 = 0

		        System.Int32 length2 = owners.Length

		        if (length2 > 0)

		            Unity.Entities.Entity item = owners.Item

		            System.Boolean boolean2 = .HasComponent<ProjectM.Network.UserClient>(item) //(Entity entity)

		            if (boolean2 != False)
		                local14 += 1

		                if (local14 > 0)
		                    System.Text.StringBuilder teamBuilder2 = this.TeamBuilder

		                    System.Text.StringBuilder stringBuilder2 = teamBuilder2.Append(", ") //(String value)
		                endif
                        

		                Unity.Entities.Entity item2 = owners.Item

		                ProjectM.Network.UserClient componentData = .GetComponentData<ProjectM.Network.UserClient>()
		                System.Text.StringBuilder teamBuilder3 = this.TeamBuilder
		                Unity.Collections.FixedString64 filteredCharacterName = componentData.FilteredCharacterName
		                  = componentData.
		                System.Byte byte0014 = componentData.FilteredCharacterName.bytes.offset0016.byte0014
		                System.Byte byte00142 = componentData.FilteredCharacterName.bytes.offset0032.byte0014

		                System.Text.StringBuilder stringBuilder3 = teamBuilder3.Append(componentData) //(Object value)
		            endif
                    
		            local14 += 1

		            System.Int32 length3 = owners.Length
		        endif
                

		        System.Int32 length4 = owners.Length
		        System.Text.StringBuilder teamBuilder4 = this.TeamBuilder
		        this._CachedMembersCount = length4
		          = team.
		        this._CachedPylonTeam = constant33
		        this. = length4

		        System.String string = teamBuilder4.ToString()
		        this._CachedPylonOwnersString = string
		        System.String _CachedPylonOwnersString = this._CachedPylonOwnersString
		    endif
            
		    return _CachedPylonOwnersString
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void GetPosition(UnityEngine.Bounds targetBounds, UnityEngine.Vector2& position, UnityEngine.Vector2& pivot, MapTooltip/ArrowDirection& arrowDirection)
		ulong local5 = 0

		UnityEngine.RectTransform rect = base.Rect

		UnityEngine.Vector2 sizeDelta = rect.sizeDelta
		ulong local10 = 0

		UnityEngine.Camera current = UnityEngine.Camera.current

		UnityEngine.Vector3 min = local10.min
		System.Single single = min.z

		[instruction error - managed method being called is null]
		ulong local16 = 0

		UnityEngine.Vector2 vector2 = UnityEngine.RectTransformUtility.WorldToScreenPoint()
		UnityEngine.RectTransform _ParentRect = this._ParentRect
		ulong local21 = 0

		UnityEngine.Camera current2 = UnityEngine.Camera.current

		System.Boolean boolean = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()

		if ( < local16)
		    ulong local24 = 0

		    UnityEngine.Camera current3 = UnityEngine.Camera.current

		    UnityEngine.Vector3 max = local24.max
		    System.Single single2 = max.z

		    [instruction error - managed method being called is null]

		    UnityEngine.Vector2 vector22 = UnityEngine.RectTransformUtility.WorldToScreenPoint()
		    UnityEngine.RectTransform _ParentRect2 = this._ParentRect
		    ulong local34 = 0

		    UnityEngine.Camera current4 = UnityEngine.Camera.current

		    System.Boolean boolean2 = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void Hide()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		ulong local5 = 0
		this._CurrentId = local5
		this. = local5
		this._CurrentId.PylonTeam = local5
		this. = local5
		this. = local5
		this. = local5
		return



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void ShowArrow(MapTooltip/ArrowDirection arrowDirection)
		System.Int32 local2 = arrowDirection.value__
		UnityEngine.RectTransform arrowUpNode = this.ArrowUpNode
		System.Boolean local4 = arrowDirection == 1

		StunShared.UI.UIHelper.SetActive(arrowUpNode, local4) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform arrowRightNode = this.ArrowRightNode
		System.Boolean local7 = local2 == 2

		StunShared.UI.UIHelper.SetActive(arrowRightNode, local7) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform arrowDownNode = this.ArrowDownNode
		System.Boolean local10 = local2 == 3

		StunShared.UI.UIHelper.SetActive(arrowDownNode, local10) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform arrowLeftNode = this.ArrowLeftNode
		System.Boolean local13 = local2 == 4

		StunShared.UI.UIHelper.SetActive(arrowLeftNode, local13) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void CheckStartTime(MapTooltip/TooltipId newId)

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != False)
		    ProjectM.Team pylonTeam = newId.PylonTeam
		      = newId.
		    MapTooltip/TooltipId _CurrentId = this._CurrentId
		    ProjectM.Team pylonTeam2 = this._CurrentId.PylonTeam
		      = this.

		    System.Boolean boolean = MapTooltip/TooltipId.op_Inequality()

		    if (boolean == False)
                goto INSN_18285AFA4
            endif
		endif
        
		ulong local13 = 0

		System.Single time = UnityEngine.Time.time
		this._StartTime = time

		INSN_18285AFA4:
		ulong local15 = 0

		System.Single time2 = UnityEngine.Time.time
		ProjectM.Team pylonTeam3 = newId.PylonTeam
		this._TimeNow = time2
		this._CurrentId = constant7
		  = newId.
		this._CurrentId.PylonTeam = pylonTeam3
		this. = constant7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void SetActiveAndFadeIn()

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		UnityEngine.AnimationCurve fadeInCurve = this.FadeInCurve
		UnityEngine.CanvasGroup mainAlpha = this.MainAlpha
		System.Single _TimeNow = this._TimeNow

		System.Single single = fadeInCurve.Evaluate(_TimeNow) //(Single time)
		_TimeNow = single

		mainAlpha.alpha = _TimeNow
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MapTooltip
	System.Void .ctor()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		this.TeamBuilder = stringBuilder

		base..ctor()
		return


