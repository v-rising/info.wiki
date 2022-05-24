Type: BuildMenu_TopStructureEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	ProjectM.UI.BuildMenu_StructureEntry get_Hovered()
		ProjectM.UI.BuildMenu_StructureEntry Hovered = this.<Hovered>k__BackingField
		return Hovered



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void set_Hovered(ProjectM.UI.BuildMenu_StructureEntry value)
		this.<Hovered>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	UnityEngine.RectTransform get_DelimiterRectTransform()
		UnityEngine.RectTransform DelimiterRectTransform = this.<DelimiterRectTransform>k__BackingField
		return DelimiterRectTransform



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void set_DelimiterRectTransform(UnityEngine.RectTransform value)
		this.<DelimiterRectTransform>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	UnityEngine.UI.HorizontalLayoutGroup get_LayoutGroup()
		UnityEngine.UI.HorizontalLayoutGroup LayoutGroup = this.<LayoutGroup>k__BackingField
		return LayoutGroup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void set_LayoutGroup(UnityEngine.UI.HorizontalLayoutGroup value)
		this.<LayoutGroup>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void Awake()

		UnityEngine.CanvasGroup component = base.GetComponent<UnityEngine.CanvasGroup>()
		this._CanvasGroup = component
		UnityEngine.GameObject delimiter = this.Delimiter

		UnityEngine.RectTransform component2 = delimiter.GetComponent<UnityEngine.RectTransform>()
		this.<DelimiterRectTransform>k__BackingField = component2

		UnityEngine.UI.HorizontalLayoutGroup component3 = base.GetComponent<UnityEngine.UI.HorizontalLayoutGroup>()
		this.<LayoutGroup>k__BackingField = component3
		ProjectM.UI.BuildMenu_StructureEntry primary = this.Primary
		primary.SelectOnMouseDown = True
		ProjectM.UI.BuildMenu_StructureEntry primary2 = this.Primary
		System.Action action = new System.Action()

		action..ctor(this, {'<Awake>b__24_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		primary2.OnLeftClicked = action
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void UpdateHovered()

		if (constant1 == 0)
		endif
        
		ulong local2 = 0
		ulong local3 = 0
		this.<Hovered>k__BackingField = local3
		ProjectM.UI.BuildMenu_StructureEntry primary = this.Primary

		if ( != local3)
            goto INSN_1827020B8
        endif
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries = this.SubEntries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_18270208E
        endif

		if ( == 0)
            goto INSN_182702050
        endif
		this.<Hovered>k__BackingField = local2

		INSN_18270208E:

		.Dispose()

		if (constant19 != 0)
            goto INSN_1827020E4
        endif

		INSN_1827020B8:
		this.<Hovered>k__BackingField = Dispose
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1827020E4:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void RefreshData(ProjectM.UI.BuildMenu_TopStructureEntry_Data data, ProjectM.PrefabGUID selectedGroup, ProjectM.PrefabGUID selectedStructure)
		System.Int32 local4 = selectedStructure.GuidHash
		System.Int32 local5 = selectedGroup.GuidHash

		this.UpdateHovered()
		ProjectM.UI.BuildMenu_StructureEntry primary = this.Primary
		ProjectM.PrefabGUID prefabGuid = primary.PrefabGuid

		[instruction error - managed method being called is null]

		if (primary != 0)
		else
		    ProjectM.UI.BuildMenu_StructureEntry primary2 = this.Primary
		    ProjectM.PrefabGUID prefabGuid2 = primary2.PrefabGuid
		    local5 = local4

		    [instruction error - managed method being called is null]
		endif
        
		  = data.
		ulong local15 = 0

		if (data.SubData == local15)
            goto INSN_1827015B8
        endif
		  = data.
		System.Boolean local18 = primary2 > 1

		INSN_1827015B8:
		UnityEngine.CanvasGroup _CanvasGroup = this._CanvasGroup
		  = data.

		_CanvasGroup.alpha = 1
		ProjectM.UI.BuildMenu_StructureEntry primary3 = this.Primary
		  = data.
		primary3.PrefabGuid = primary2
		ProjectM.UI.BuildMenu_StructureEntry primary4 = this.Primary
		  = data.
		primary4.TooltipPrefabGuid = primary2
		ProjectM.UI.BuildMenu_StructureEntry primary5 = this.Primary
		  = data.
		primary5.Stacks = primary2
		ProjectM.UI.BuildMenu_StructureEntry primary6 = this.Primary
		UnityEngine.UI.Image icon = primary6.Icon
		  = data.

		icon.set_sprite()
		ProjectM.UI.BuildMenu_StructureEntry primary7 = this.Primary
		primary7.IsDisabled = False
		ProjectM.UI.BuildMenu_StructureEntry primary8 = this.Primary
		ProjectM.UI.SimpleStunButton button = primary8.Button

		button.set_ForceHilight()
		ProjectM.UI.BuildMenu_StructureEntry primary9 = this.Primary
		LocalizedText nameText = primary9.NameText
		  = data.

		nameText.Set()
		ProjectM.UI.BuildMenu_StructureEntry primary10 = this.Primary
		UnityEngine.UI.Image highlighted = primary10.Highlighted
		ulong local49 = 0

		UnityEngine.GameObject gameObject = highlighted.gameObject
		  = data.

		StunShared.UI.UIHelper.SetActive(gameObject, local49) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.BuildMenu_StructureEntry primary11 = this.Primary
		ProjectM.UI.SimpleStunButton button2 = primary11.Button

		button2.navigation = local49
		UnityEngine.GameObject delimiter = this.Delimiter

		StunShared.UI.UIHelper.SetActive()
		UnityEngine.GameObject groupIcon = this.GroupIcon

		StunShared.UI.UIHelper.SetActive(groupIcon, local18) //(GameObject gameObject, Boolean isActive)

		if (local18 != False)
            goto INSN_1827018CE
        endif
		  = data.
		System.Boolean local65 = primary11 > 0

		INSN_1827018CE:
		local18 = local65
		LocalizedText amountText = this.AmountText

		StunShared.UI.UIHelper.SetActive<LocalizedText>(amountText, local18) //(T behaviour, Boolean isActive)
		LocalizedText amountText2 = this.AmountText

		System.String string = .ToString()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		amountText2.SetKeyValue()
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries = this.SubEntries
		  = data.

		if (primary2 != 0)
            goto INSN_1827019E2
        endif
		System.Int64 local79 = 32

		while (local15 < )
		    ulong local80 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = subEntries._items

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.BuildMenu_StructureEntry>()
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries2 = this.SubEntries
		    local15 += 1
		    local79 += 8
		endwhile
        
		goto INSN_182701CF0
        
		System.Int32 _size = subEntries2._size
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_SubStructureEntry_Data> subData = data.SubData
		  = data.

		if (_size < )
		    ProjectM.UI.BuildMenu_TopStructureEntry/<>c__DisplayClass26_0 enumeratorInstance = new ProjectM.UI.BuildMenu_TopStructureEntry/<>c__DisplayClass26_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    ProjectM.UI.BuildMenu_StructureEntry groupEntryPrefab = this.GroupEntryPrefab

		    ProjectM.UI.BuildMenu_StructureEntry buildMenu_StructureEntry = UnityEngine.Object.Instantiate<ProjectM.UI.BuildMenu_StructureEntry>(groupEntryPrefab) //(T original)
		    enumeratorInstance.subEntry = buildMenu_StructureEntry
		    ProjectM.UI.BuildMenu_StructureEntry subEntry = enumeratorInstance.subEntry

		    UnityEngine.Transform transform = subEntry.transform

		    UnityEngine.Transform transform2 = base.transform
		    ulong local97 = 0

		    transform.SetParent(transform2, local97) //(Transform parent, Boolean worldPositionStays)
		    ProjectM.UI.BuildMenu_StructureEntry subEntry2 = enumeratorInstance.subEntry
		    subEntry2.SelectOnMouseDown = True
		    ProjectM.UI.BuildMenu_StructureEntry subEntry3 = enumeratorInstance.subEntry
		    System.Action action = new System.Action()

		    action..ctor(enumeratorInstance, {'<RefreshData>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    subEntry3.OnLeftClicked = action
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries3 = this.SubEntries
		    ProjectM.UI.BuildMenu_StructureEntry subEntry4 = enumeratorInstance.subEntry

		    subEntries3.Add(subEntry4) //(T item)
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_SubStructureEntry_Data> subData2 = data.SubData
		    subEntries3 += 1
		      = data.

		    if (subData2 == 0)
		    endwhile
            
		    goto INSN_182701B82
            
		else
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries4 = this.SubEntries
		    ulong local107 = 0
		    System.Int32 32 = 32

		    if (local107 < )
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_SubStructureEntry_Data> subData3 = data.SubData
		          = data.
		        System.Int32 _size2 = subData3._size
		        System.Boolean local111 = local107 < _size2
		        ulong local112 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = subEntries4._items

		        StunShared.UI.UIHelper.SetActive<ProjectM.UI.BuildMenu_StructureEntry>()
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries5 = this.SubEntries
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_SubStructureEntry_Data> subData4 = data.SubData
		          = data.
		        ulong local117 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = subData4._items
		        T t = _items3[local107]

		        local117.RefreshData(local107, local15) //(BuildMenu_SubStructureEntry_Data& data, PrefabGUID selectedStructure)
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries6 = this.SubEntries
		        local107 += 1
		         += 8
		        local107 += 40

		        if (subEntries6 == 0)
		        endwhile
                
		        goto INSN_182701CE8
                
		    else

		        INSN_182701CF0:
		          = data.

		        if (subEntries4 != 17)
		              = data.

		            if (subEntries4 != 16)
		                  = data.

		                if (subEntries4 == 0)
		                      = data.
		                endif
                        
		                  = data.

		                if (subEntries4 != 0)
                            goto INSN_182701E31
                        endif
		                ulong local133 = 0
		                LocalizedText castleLimitText = this.CastleLimitText

		                StunShared.UI.UIHelper.SetActive<LocalizedText>(castleLimitText, local133) //(T behaviour, Boolean isActive)
		                return

		                INSN_182701E31:
		                System.Int64 local135 = 1
		                LocalizedText castleLimitText2 = this.CastleLimitText

		                StunShared.UI.UIHelper.SetActive<LocalizedText>(castleLimitText2, local135) //(T behaviour, Boolean isActive)
		                LocalizedText castleLimitText3 = this.CastleLimitText

		                System.String string2 = .ToString()

		                StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		                castleLimitText3.SetKeyValue()
		                LocalizedText castleLimitText4 = this.CastleLimitText

		                System.String string3 = .ToString()

		                StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()

		                castleLimitText4.SetKeyValue()
		            endif
                    
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Boolean ContainsBlueprint(ProjectM.PrefabGUID prefabGuid)
		System.Int32 local3 = prefabGuid.GuidHash
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries = this.SubEntries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    [instruction error - managed method being called is null]

		    if (local4 != 0)
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_1827013EF
            endif

		    if (local6 == 0)
                goto INSN_1827013D0
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 65)
                goto INSN_1827013D0
            endif
		    return local5

		    INSN_1827013D0:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1827013EF:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> list = new System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry>()

		list..ctor()
		this.SubEntries = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TopStructureEntry
	System.Void <Awake>b__24_0()

		if (this.UnlockedChildren > 1)
		    System.Action onGroupClicked = this.OnGroupClicked

		    onGroupClicked.Invoke()
		    return
		endif
        
		System.Action`1<ProjectM.UI.BuildMenu_StructureEntry> onStructureClicked = this.OnStructureClicked
		ProjectM.UI.BuildMenu_StructureEntry primary = this.Primary

		onStructureClicked.Invoke(primary) //(T obj)
		return
		throw new System.NullReferenceException()


