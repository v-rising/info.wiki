Type: ActionBarEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnDisable()
		this.IsHovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnBeginDrag(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)
		    System.Action`1<System.Int32> onBeginDragAction = this.OnBeginDragAction

		    if (onBeginDragAction != 0)
		        System.Int32 entryIndex = this.EntryIndex

		        onBeginDragAction.Invoke(entryIndex) //(T obj)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnDrag(UnityEngine.EventSystems.PointerEventData eventData)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnDrop(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)
		    System.Action`1<System.Int32> onDropAction = this.OnDropAction

		    if (onDropAction != 0)
		        System.Int32 entryIndex = this.EntryIndex

		        onDropAction.Invoke(entryIndex) //(T obj)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnEndDrag(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<System.Int32> onEndDragAction = this.OnEndDragAction

		if (onEndDragAction != 0)
		    System.Int32 entryIndex = this.EntryIndex

		    onEndDragAction.Invoke(entryIndex) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)
		UnityEngine.EventSystems.PointerEventData/InputButton button = eventData.<button>k__BackingField

		if (button == 1)
		    System.Action`1<System.Int32> onRightClicked = this.OnRightClicked

		    if (onRightClicked != 0)
		        System.Int32 entryIndex = this.EntryIndex

		        onRightClicked.Invoke(entryIndex) //(T obj)
		    endif
            

		    if (button != 2)
                goto INSN_18255447A
            endif
		    System.Action`1<System.Int32> onMiddleClicked = this.OnMiddleClicked

		    if (onMiddleClicked == 0)
                goto INSN_18255447A
            endif
		    System.Int32 entryIndex2 = this.EntryIndex

		    onMiddleClicked.Invoke(entryIndex2) //(T obj)

		    INSN_18255447A:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<System.Int32> onPointerEnterAction = this.OnPointerEnterAction
		this.IsHovered = True

		if (onPointerEnterAction != 0)
		    System.Int32 entryIndex = this.EntryIndex

		    onPointerEnterAction.Invoke(entryIndex) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this.IsHovered = False
		System.Action onPointerExitAction = this.OnPointerExitAction

		if (onPointerExitAction != 0)

		    onPointerExitAction.Invoke()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void Awake()
		UnityEngine.GameObject brokenParent = this.BrokenParent

		UnityEngine.GameObject gameObject = brokenParent.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image icon = this.Icon

		UnityEngine.GameObject gameObject2 = icon.gameObject
		ulong local10 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local10) //(GameObject gameObject, Boolean isActive)
		LocalizedText countText = this.CountText

		UnityEngine.GameObject gameObject3 = countText.gameObject
		ulong local15 = 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local15) //(GameObject gameObject, Boolean isActive)

		UnityEngine.GameObject gameObject4 = base.gameObject
		ulong local19 = 0

		StunShared.UI.UIHelper.SetActive(gameObject4, local19) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image overlay = this.Overlay

		UnityEngine.Color color = .color
		this._CurrentUIState.OverlayColor = constant9
		UnityEngine.UI.Image iconBackground = this.IconBackground
		UnityEngine.Sprite m_Sprite = iconBackground.m_Sprite
		this._CurrentUIState = m_Sprite
		this._CurrentUIState.EntryIndex = 4294967295
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void Disable()

		if ( != 0)

		    UnityEngine.GameObject gameObject = base.gameObject
		    ulong local4 = 0

		    gameObject.SetActive(local4) //(Boolean value)
		    this._CurrentUIState.GameObjectActive = False
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void SetData(ProjectM.UI.ActionBarEntry/Data& data, System.Int32 entryIndex, ProjectM.InputSystem inputSystem, ProjectM.GameDataSystem gameDataSystem)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		this.EntryIndex = entryIndex
		Unity.Profiling.ProfilerMarker _GetInputMapProfilerMarker = ProjectM.UI.ActionBarEntry._GetInputMapProfilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()
		System.Int32 80 = 80

		if (data.HasData == False)
		    ulong local10 = 0
		    this._CurrentItemType = local10
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.EntryId = local10
		    ulong local12 = 0

		    [instruction error - managed method being called is null]
		    this.SyncedEntity = local10
		else
		    ProjectM.PrefabGUID _CurrentItemType = this._CurrentItemType

		    [instruction error - managed method being called is null]

		    if (constant12 != 0)

		        ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry
		        ulong local18 = 0
		        ProjectM.PrefabGUID type = data.Type

		        ProjectM.ManagedItemData orDefault = .GetOrDefault<ProjectM.ManagedItemData>(type, local18) //(PrefabGUID prefabGUID, T defaultValue)

		        if (data.Equipped == False)
		            System.Boolean local21 = data.ItemType == 2
		        else
		        endif
                
		        UnityEngine.UI.Image icon = this.Icon
		        UnityEngine.Sprite icon2 = orDefault.Icon

		        icon.sprite = icon2
		        UnityEngine.UI.Image icon3 = this.Icon
		        ulong local26 = 0

		        if (1 == 0)
                    goto INSN_18255473C
                endif

		        [instruction error - managed method being called is null]

		        INSN_18255473C:

		        [instruction error - managed method being called is null]

		        icon3.color = local26
		        ProjectM.PrefabGUID type2 = data.Type
		        this.EntryId = type2
		        this.SyncedEntity = constant37
		        ProjectM.PrefabGUID type3 = data.Type
		        this._CurrentItemType = type3
		    else
		    endif
            
		    System.Boolean isBroken = data.IsBroken
		endif
        
		System.Boolean hasData = data.HasData

		if (hasData == False)
            goto INSN_1825547E4
        endif
		System.Boolean local34 = data.Count > local6

		INSN_1825547E4:
		System.Nullable`1<ProjectM.UI.BloodPotionInfo> bloodPotionInfo = data.BloodPotionInfo
		  = data.

		if (data.Equipped == False)
            goto INSN_18255482F
        endif

		INSN_18255482F:
		UnityEngine.Sprite sprite_IconBackground_Default = this.Sprite_IconBackground_Default
		System.Int32 inputChangeVersion = inputSystem.InputChangeVersion
		System.Int32 count = data.Count
		ulong local41 = 0

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>(local5, local41) //(T& data, String type)

		if (boolean != False)
            goto INSN_1825548AD
        endif
		ulong local43 = 0

		[instruction error - managed method being called is null]

		INSN_1825548AD:

		System.Boolean boolean2 = .TryGetValue(local5, local5) //(TKey key, TValue& item)

		if (boolean2 == False)
            goto INSN_18255493A
        endif

		if (local5 == 3)
            goto INSN_1825548F7
        endif

		if (local5 <= 0)
            goto INSN_1825548F7
        endif

		INSN_1825548F7:

		if (local5 != 7)
            goto INSN_18255493A
        endif
		ulong local46 = 0

		[instruction error - managed method being called is null]

		INSN_18255493A:

		this.UpdateState()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant63 != 0)
            goto INSN_1825549A7
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1825549A7:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void UpdateState(ProjectM.UI.ActionBarEntry/UIState& newState, ProjectM.InputSystem inputSystem)
		System.Int32 entryIndex = newState.EntryIndex
		ulong local4 = 0

		if (entryIndex == )
		    System.Int32 inputChangeVersion = this._CurrentUIState.InputChangeVersion

		    if (newState.InputChangeVersion == inputChangeVersion)
                goto INSN_182554AEB
            endif
		endif
        

		inputSystem.GetKeyInputMap()
		LocalizedText hotkey = this.Hotkey

		hotkey.ForceSet()

		INSN_182554AEB:

		System.Boolean boolean = UnityEngine.Color.op_Inequality()

		if (boolean == False)
            goto INSN_182554B3B
        endif
		UnityEngine.UI.Image overlay = this.Overlay

		overlay.set_color()

		INSN_182554B3B:

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_182554B90
        endif
		UnityEngine.UI.Image iconBackground = this.IconBackground

		iconBackground.set_sprite()

		INSN_182554B90:
		System.Boolean brokenParentActive = this._CurrentUIState.BrokenParentActive

		if (newState.BrokenParentActive == brokenParentActive)
            goto INSN_182554BC8
        endif
		UnityEngine.GameObject brokenParent = this.BrokenParent

		UnityEngine.GameObject gameObject = brokenParent.gameObject
		System.Boolean brokenParentActive2 = newState.BrokenParentActive

		gameObject.SetActive(brokenParentActive2) //(Boolean value)

		INSN_182554BC8:
		System.Boolean iconActive = this._CurrentUIState.IconActive

		if (newState.IconActive == iconActive)
            goto INSN_182554C00
        endif
		UnityEngine.UI.Image icon = this.Icon

		UnityEngine.GameObject gameObject2 = icon.gameObject
		System.Boolean iconActive2 = newState.IconActive

		gameObject2.SetActive(iconActive2) //(Boolean value)

		INSN_182554C00:
		System.Int32 count = newState.Count

		if (count == )
            goto INSN_182554C9E
        endif
		LocalizedText countText = this.CountText
		ulong local36 = 0

		System.String string = CachedStrings.Standard(count, local36) //(Int32 value, Boolean cacheIfMissing)

		countText.ForceSet(string) //(String text)
		LocalizedText countText2 = this.CountText
		ulong local40 = 0

		UnityEngine.Color white = UnityEngine.Color.white

		countText2.SetColor(local40) //(Color color)
		LocalizedText countText3 = this.CountText
		System.Int32 14 = 14

		countText3.SetFontSize(14) //(Int32 fontSize)

		INSN_182554C9E:
		UnityEngine.GameObject bloodPotionParent = this.BloodPotionParent
		ulong local47 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(bloodPotionParent, local47) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_182554E5D
        endif
		  = newState.
		UnityEngine.GameObject bloodPotionParent2 = this.BloodPotionParent

		StunShared.UI.UIHelper.SetActive(bloodPotionParent2, local47) //(GameObject gameObject, Boolean isActive)

		if ( == local4)
            goto INSN_182554E5D
        endif

		T value = bloodPotionParent2.Value
		  = .
		System.Single local52 =  / 100
		System.Single local53 =  * 0.75
		local52 = local53

		bloodPotionParent2..ctor(1, local53, local52) //(Single r, Single g, Single b)
		UnityEngine.UI.Image bloodPotionImage = this.BloodPotionImage

		T value2 = bloodPotionParent2.Value
		  = .

		bloodPotionImage.set_sprite()
		LocalizedText bloodPotionText = this.BloodPotionText

		T value3 = bloodPotionImage.Value
		  = .

		System.String string2 = .ToString()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		bloodPotionText.SetKeyValue()
		LocalizedText bloodPotionText2 = this.BloodPotionText

		bloodPotionText2.SetColor()

		INSN_182554E5D:
		System.Boolean countTextActive = this._CurrentUIState.CountTextActive

		if (newState.CountTextActive == countTextActive)
            goto INSN_182554E95
        endif
		LocalizedText countText4 = this.CountText

		UnityEngine.GameObject gameObject3 = countText4.gameObject
		System.Boolean countTextActive2 = newState.CountTextActive

		gameObject3.SetActive(countTextActive2) //(Boolean value)

		INSN_182554E95:
		System.Boolean gameObjectActive = this._CurrentUIState.GameObjectActive

		if (newState.GameObjectActive == gameObjectActive)
            goto INSN_182554EBF
        endif

		UnityEngine.GameObject gameObject4 = base.gameObject
		System.Boolean gameObjectActive2 = newState.GameObjectActive

		gameObject4.SetActive(gameObjectActive2) //(Boolean value)

		INSN_182554EBF:
		this._CurrentUIState = constant71
		System.Single single = newState.OverlayColor.b
		this._CurrentUIState = single
		System.Int32 count2 = newState.Count
		this._CurrentUIState = count2
		System.Boolean has_value = newState.BloodPotionInfo.has_value
		this._CurrentUIState = has_value
		  = newState.
		this._CurrentUIState = count2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	static ProjectM.InputFlag GetInputFlagFromSlot(System.Int32 entryIndex)
		return 1024



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarEntry
	static System.Void .cctor()
		ulong local0 = 0
		ulong local1 = 0
		System.Int32 constant6 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetData", {'constant6' (constant value of type System.UInt16)}, local0, local1) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ProjectM.UI.ActionBarEntry._GetInputMapProfilerMarker = intPtr
		return


