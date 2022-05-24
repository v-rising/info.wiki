Type: BuildMenu_StructureSelectionGroup


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	ProjectM.UI.BuildMenu_TopStructureEntry get_SelectedGroup()
		ProjectM.UI.BuildMenu_TopStructureEntry SelectedGroup = this.<SelectedGroup>k__BackingField
		return SelectedGroup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void set_SelectedGroup(ProjectM.UI.BuildMenu_TopStructureEntry value)
		this.<SelectedGroup>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	ProjectM.UI.BuildMenu_StructureEntry get_SelectedStructure()
		ProjectM.UI.BuildMenu_StructureEntry SelectedStructure = this.<SelectedStructure>k__BackingField
		return SelectedStructure



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void set_SelectedStructure(ProjectM.UI.BuildMenu_StructureEntry value)
		this.<SelectedStructure>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	ProjectM.UI.BuildMenu_StructureEntry get_HoveredEntry()
		ProjectM.UI.BuildMenu_StructureEntry HoveredEntry = this.<HoveredEntry>k__BackingField
		return HoveredEntry



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void set_HoveredEntry(ProjectM.UI.BuildMenu_StructureEntry value)
		this.<HoveredEntry>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Boolean get_AnyEntrySelected()
		ProjectM.UI.BuildMenu_StructureEntry SelectedStructure = this.<SelectedStructure>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(SelectedStructure, local3) //(Object x, Object y)

		if (boolean == False)
		else
		    ulong local6 = 0
		    ulong local7 = 0
		endif
        
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Boolean get_AnyEntryHovered()
		ProjectM.UI.BuildMenu_StructureEntry HoveredEntry = this.<HoveredEntry>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(HoveredEntry, local3) //(Object x, Object y)

		if (boolean == False)
		else
		    ulong local6 = 0
		    ulong local7 = 0
		endif
        
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void Awake()

		UnityEngine.UI.HorizontalLayoutGroup component = base.GetComponent<UnityEngine.UI.HorizontalLayoutGroup>()
		this._LayoutGroup = component



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Boolean TryGetSelectedEntry(ProjectM.UI.BuildMenu_StructureEntry& result)
		ProjectM.UI.BuildMenu_StructureEntry SelectedStructure = this.<SelectedStructure>k__BackingField
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(SelectedStructure, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.BuildMenu_StructureEntry SelectedStructure2 = this.<SelectedStructure>k__BackingField
		    result. = SelectedStructure2
		    return True
		endif
        
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Boolean TryGetHoveredEntry(ProjectM.UI.BuildMenu_StructureEntry& result)
		ProjectM.UI.BuildMenu_StructureEntry HoveredEntry = this.<HoveredEntry>k__BackingField
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(HoveredEntry, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.BuildMenu_StructureEntry HoveredEntry2 = this.<HoveredEntry>k__BackingField
		    result. = HoveredEntry2
		    return True
		endif
        
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void ResetState()
		this.<SelectedGroup>k__BackingField = 0
		UnityEngine.UI.HorizontalLayoutGroup _LayoutGroup = this._LayoutGroup
		UnityEngine.RectOffset m_Padding = _LayoutGroup.m_Padding
		ulong local7 = 0

		m_Padding.left = local7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void SetOffset(System.Int32 value)
		UnityEngine.UI.HorizontalLayoutGroup _LayoutGroup = this._LayoutGroup
		UnityEngine.RectOffset m_Padding = _LayoutGroup.m_Padding

		m_Padding.left = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void HandleStructureClicked(ProjectM.UI.BuildMenu_StructureEntry entry)
		this.<SelectedStructure>k__BackingField = entry
		ProjectM.UI.BuildMenu_TopStructureEntry SelectedGroup = this.<SelectedGroup>k__BackingField
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(SelectedGroup, local4) //(Object x, Object y)

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = SelectedGroup.ContainsBlueprint(local4) //(PrefabGUID prefabGuid)

		    if (boolean2 == False)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void HandleGroupClicked(ProjectM.UI.BuildMenu_TopStructureEntry entry)
		ulong local2 = 0
		ProjectM.UI.BuildMenu_TopStructureEntry SelectedGroup = this.<SelectedGroup>k__BackingField

		System.Boolean boolean = UnityEngine.Object.op_Equality(SelectedGroup, entry) //(Object x, Object y)
		ulong local6 = 0
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local6, local8) //(Object x, Object y)

		if (boolean2 == False)
		    UnityEngine.UI.HorizontalLayoutGroup _LayoutGroup = this._LayoutGroup
		    UnityEngine.RectOffset m_Padding = _LayoutGroup.m_Padding
		else
		    UnityEngine.RectTransform DelimiterRectTransform = entry.<DelimiterRectTransform>k__BackingField

		    UnityEngine.Rect rect = .rect

		    [instruction error - managed method being called is null]
		    ProjectM.UI.BuildMenu_StructureEntry groupEntryPrefab = entry.GroupEntryPrefab
		    System.Int32 unlockedChildren = entry.UnlockedChildren

		    UnityEngine.RectTransform component = groupEntryPrefab.GetComponent<UnityEngine.RectTransform>()

		    UnityEngine.Rect rect2 = .rect

		    [instruction error - managed method being called is null]
		    UnityEngine.UI.HorizontalLayoutGroup LayoutGroup = entry.<LayoutGroup>k__BackingField
		    UnityEngine.UI.HorizontalLayoutGroup _LayoutGroup2 = this._LayoutGroup
		    UnityEngine.RectOffset m_Padding2 = _LayoutGroup2.m_Padding
		    System.Int32 unlockedChildren2 = entry.UnlockedChildren
		    unlockedChildren2 += 1
		    System.Single local28 =  * LayoutGroup.m_Spacing
		endif
        

		m_Padding2.left = unlockedChildren
		this.<SelectedGroup>k__BackingField = local6
		this.SelectFirstSubEntryNextRefresh = entry
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void Refresh(System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> items)
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry> entries = this.Entries
		System.Int32 _size = entries._size

		while (_size < )
		    ProjectM.UI.BuildMenu_StructureSelectionGroup/<>c__DisplayClass28_0 enumeratorInstance = new ProjectM.UI.BuildMenu_StructureSelectionGroup/<>c__DisplayClass28_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    ProjectM.UI.BuildMenu_TopStructureEntry entryPrefab = this.EntryPrefab

		    ProjectM.UI.BuildMenu_TopStructureEntry buildMenu_TopStructureEntry = UnityEngine.Object.Instantiate<ProjectM.UI.BuildMenu_TopStructureEntry>(entryPrefab) //(T original)
		    enumeratorInstance.entry = buildMenu_TopStructureEntry
		    ProjectM.UI.BuildMenu_TopStructureEntry entry = enumeratorInstance.entry

		    UnityEngine.Transform transform = entry.transform

		    UnityEngine.Transform transform2 = base.transform
		    ulong local14 = 0

		    transform.SetParent(transform2, local14) //(Transform parent, Boolean worldPositionStays)
		    ProjectM.UI.BuildMenu_TopStructureEntry entry2 = enumeratorInstance.entry
		    System.Action`1<ProjectM.UI.BuildMenu_StructureEntry> action = new System.Action`1<ProjectM.UI.BuildMenu_StructureEntry>()

		    action..ctor(this, {'<Refresh>b__28_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry2.OnStructureClicked = action
		    ProjectM.UI.BuildMenu_TopStructureEntry entry3 = enumeratorInstance.entry
		    System.Action action2 = new System.Action()

		    action2..ctor(enumeratorInstance, {'<Refresh>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry3.OnGroupClicked = action2
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry> entries2 = this.Entries
		    ProjectM.UI.BuildMenu_TopStructureEntry entry4 = enumeratorInstance.entry

		    entries2.Add(entry4) //(T item)
		    _size += 1
		endwhile
        
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry> entries3 = this.Entries
		ulong local23 = 0
		ulong local24 = 0
		System.Int64 local25 = 32

		while (local24 < )
		    ulong local26 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = entries3._items
		     local28 = _items[local25]

		    UnityEngine.GameObject gameObject = local28.gameObject
		    System.Boolean local31 = local23 < 

		    StunShared.UI.UIHelper.SetActive(gameObject, local31) //(GameObject gameObject, Boolean isActive)
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry> entries4 = this.Entries
		    local23 += 1
		    local25 += 8
		    local24 = local23
		endwhile
        
		ProjectM.UI.BuildMenu_TopStructureEntry SelectedGroup = this.<SelectedGroup>k__BackingField
		ulong local37 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(SelectedGroup, local37) //(Object x, Object y)

		if (boolean == False)
            goto INSN_182700B2E
        endif
		ulong local39 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		INSN_182700B2E:
		ProjectM.UI.BuildMenu_TopStructureEntry SelectedGroup2 = this.<SelectedGroup>k__BackingField
		ProjectM.UI.BuildMenu_StructureEntry primary = SelectedGroup2.Primary
		ProjectM.PrefabGUID prefabGuid = primary.PrefabGuid
		ulong local46 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(SelectedGroup, local46) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182700B97
        endif
		ulong local48 = 0

		System.Int64 workingSet2 = System.Environment.WorkingSet

		INSN_182700B97:
		  = workingSet2.
		ulong local50 = 0
		ulong local51 = 0
		ulong local52 = 0
		System.Int32 _size2 = items._size

		if (local51 >= _size2)
            goto INSN_182700CB4
        endif
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry> entries5 = this.Entries
		ulong local55 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Int32 _size3 = items._size
		ulong local58 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = items._items
		T t = _items2[local52]
		System.Int32 local61 = prefabGuid.GuidHash

		entries5.RefreshData()
		  = entries5.
		ulong local64 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_182700CA3
        endif
		  = entries5.
		this.<HoveredEntry>k__BackingField = local64

		INSN_182700CA3:
		local50 += 1
		local25 += 8
		local52 += 72

		INSN_182700CB4:
		ProjectM.UI.BuildMenu_TopStructureEntry selectFirstSubEntryNextRefresh = this.SelectFirstSubEntryNextRefresh
		ulong local68 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(selectFirstSubEntryNextRefresh, local68) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_182700D38
        endif
		ProjectM.UI.BuildMenu_TopStructureEntry selectFirstSubEntryNextRefresh2 = this.SelectFirstSubEntryNextRefresh
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry> subEntries = selectFirstSubEntryNextRefresh2.SubEntries

		if ( > 0)
            goto INSN_182700D0D
        endif
		ulong local72 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182700D0D:
		T[] _items3 = subEntries._items
		T local74 = _items3[0]
		local44. = local74
		this.SelectFirstSubEntryNextRefresh = 0

		INSN_182700D38:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void DeselectEntry()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry> list = new System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry>()

		list..ctor()
		this.Entries = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
	System.Void <Refresh>b__28_0(ProjectM.UI.BuildMenu_StructureEntry entry)
		this.<SelectedStructure>k__BackingField = entry
		ProjectM.UI.BuildMenu_TopStructureEntry SelectedGroup = this.<SelectedGroup>k__BackingField
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(SelectedGroup, local4) //(Object x, Object y)

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = SelectedGroup.ContainsBlueprint(local4) //(PrefabGUID prefabGuid)

		    if (boolean2 == False)
		    endif
            
		    return
		    throw new System.NullReferenceException()


