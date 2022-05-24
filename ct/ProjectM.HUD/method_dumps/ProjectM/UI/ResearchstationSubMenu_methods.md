Type: ResearchstationSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<ResearchEntry> list = new System.Collections.Generic.List`1<ResearchEntry>()

		list..ctor()
		this.StoredTreeEntries = list
		System.Collections.Generic.List`1<ResearchGroupEntry> researchCategories = this.ResearchCategories

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.UI.ResearchstationSubMenu/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.ResearchstationSubMenu/<>c__DisplayClass24_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.category = local1
		    ResearchGroupEntry category = enumeratorInstance.category
		    ResearchEntry researchEntryPrefab = category.ResearchEntryPrefab
		    UnityEngine.UI.GridLayoutGroup researchParent = category.ResearchParent
		    System.Action`2<ResearchEntry,ResearchEntry/Data> action = new System.Action`2<ResearchEntry,ResearchEntry/Data>()

		    action..ctor(enumeratorInstance, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data>()

		    gridSelectionGroup..ctor(researchEntryPrefab, researchParent, action, local16, local2, local2) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		    category.ResearchGridSelectionGroup = gridSelectionGroup
		endif
        
		ulong local18 = 0

		.Dispose()

		if (local17 != 0)
            goto INSN_182745CA0
        endif
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()

		entryGroup..ctor()
		entryGroup. = entryGroup
		  = entryGroup.
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__24_0 = ProjectM.UI.ResearchstationSubMenu/<>c.<>9__24_0

		if (<>9__24_0 != 0)
            goto INSN_182745C58
        endif
		ProjectM.UI.ResearchstationSubMenu/<>c <>c = ProjectM.UI.ResearchstationSubMenu/<>c.<>9
		System.Action`2<InputContextEntry,InputContextEntry/Data> action2 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		action2..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__24_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.UI.ResearchstationSubMenu/<>c.<>9 = action2

		INSN_182745C58:
		ProjectM.UI.ResearchstationSubMenu/<>c.<>9 = action2
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182745CA0:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Boolean IsHovered()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ResearchGroupEntry> researchCategories = this.ResearchCategories

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local1.

		    if (constant13 != 0)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_1827453B2
            endif

		    if (local3 == 0)
                goto INSN_182745392
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 75)
                goto INSN_182745392
            endif
		    return local2

		    INSN_182745392:
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1827453B2:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void ToggleCategory(ProjectM.TechCateogry teachCategory, System.Boolean enabled)
		. = 18446744073709551614
		System.Int32 local3 = teachCategory.value__
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ResearchGroupEntry> researchCategories = this.ResearchCategories

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == local3)

		        UnityEngine.GameObject gameObject = local4.gameObject

		        StunShared.UI.UIHelper.SetActive(gameObject, enabled) //(GameObject gameObject, Boolean isActive)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_182745DF1
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_182745DF1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Boolean IsHovered(ProjectM.PrefabGUID researchGuid)
		ProjectM.PrefabGUID _HoveredReserach = this._HoveredReserach

		System.Boolean boolean = ProjectM.PrefabGUID.op_Equality(_HoveredReserach, researchGuid) //(PrefabGUID guid1, PrefabGUID guid2)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void HoveredReserach(ProjectM.PrefabGUID guid)
		this._HoveredReserach = guid
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Boolean IsSelected(ResearchEntry research)
		ResearchEntry _SelectedReserach = this._SelectedReserach

		System.Boolean boolean = UnityEngine.Object.op_Equality(_SelectedReserach, research) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Boolean IsSelected(ProjectM.PrefabGUID research)
		System.Int32 local2 = research.GuidHash
		ResearchEntry _SelectedReserach = this._SelectedReserach
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedReserach, local5) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        
		ResearchEntry _SelectedReserach2 = this._SelectedReserach
		ProjectM.PrefabGUID entryId = _SelectedReserach2.EntryId

		[instruction error - managed method being called is null]
		return _SelectedReserach2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void SelectedResearch(ResearchEntry research)
		this._SelectedReserach = research



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	ResearchEntry GetSelectedResearch()
		ResearchEntry _SelectedReserach = this._SelectedReserach
		return _SelectedReserach



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void UpdateTechTree(ProjectM.UI.ResearchstationMenuMapper researchstationMenuMapper, Unity.Entities.Entity localUser, Unity.Entities.Entity localPlayer, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity researchstationEntity)
		ulong local9 = 0
		ulong local12 = 0
		ulong local13 = 0
		System.Collections.Generic.List`1<ResearchGroupEntry> researchCategories = this.ResearchCategories

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local9.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		    T current = enumerator2.current
		      = enumerator2.
		      = enumerator2.
		      = enumerator2.
		      = enumerator2.
		      = enumerator2.
		      = enumerator2.

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        if (constant47 != 5)

		            if (constant47 == 3)
		            endif
                    
		            local13 += 1
		        else
		            local13 += 1
		        endif
                

		        .Dispose()

		        if (local13 != 0)
                    goto INSN_182746D40
                endif

		        if (local13 == 0)
                    goto INSN_18274626B
                endif
		        System.Int32 -1 = 4294967295

		        INSN_18274626B:

		        if ( != 0)
		            local29 += 1
		        else
		            local13 += 1
		            ulong local32 = 0
		        endif
                

		        .Dispose()

		        if (local13 != 0)
                    goto INSN_182746D5A
                endif

		        if (local13 == 0)
                    goto INSN_182746310
                endif
		        System.Int32 -1 = 4294967295

		        INSN_182746310:

		        ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		        System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		        System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		        System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		        ulong local39 = 0

		        if (local13 != 0)
                    goto INSN_1827467E5
                endif
		        System.Int64 local40 = 1

		        Unity.Entities.DynamicBuffer`1<ProjectM.DiscoverCostBuffer> buffer = .GetBuffer<ProjectM.DiscoverCostBuffer>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator3 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_18274674C
                endif

		        ProjectM.DiscoverCostBuffer current2 = .Current
		        System.Int64 local50 = 1

		        ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry
		        ProjectM.PrefabGUID local53 = current2.PrefabGUID

		        System.Boolean boolean4 = .TryGet<ProjectM.ManagedItemData>(local53, local13) //(PrefabGUID prefabGUID, T& component)

		        if (boolean4 == False)
                    goto INSN_182746410
                endif
		        ProjectM.PrefabGUID local56 = current2.PrefabGUID

		        System.Boolean boolean5 = ProjectM.InventoryUtilities.HasItemInInventory2()
		          = local13.

		        .set_sprite()
		          = local13.
		          = local13.

		        .Set()
		          = local13.

		        System.String string = .ToString()

		        System.String string2 = .ToString()
		        ulong local65 = 0

		        System.String string3 = System.String.Concat(string, "/", string2) //(String str0, String str1, String str2)

		        current2.ForceSet(string3) //(String text)

		        if (local13 == 0)
                    goto INSN_1827466BF
                endif

		        if (local13 <= 0)
                    goto INSN_18274664D
                endif

		        if (boolean5 != False)
                    goto INSN_18274664D
                endif
		          = local13.

		        UnityEngine.Color yellow = UnityEngine.Color.yellow

		        current2.SetColor()
		          = yellow.

		        UnityEngine.Color yellow2 = UnityEngine.Color.yellow

		        INSN_18274664D:
		          = yellow2.

		        UnityEngine.Color green = UnityEngine.Color.green

		        current2.SetColor()
		          = green.

		        UnityEngine.Color green2 = UnityEngine.Color.green

		        INSN_1827466BF:
		          = green2.

		        UnityEngine.Color red = UnityEngine.Color.red

		        current2.SetColor()
		          = red.

		        UnityEngine.Color red2 = UnityEngine.Color.red

		        current2.SetColor()

		        INSN_18274674C:
		        local33 += 1

		        .Dispose()

		        if (local13 != 0)
                    goto INSN_182746DCF
                endif

		        if (local33 == 0)
                    goto INSN_1827467CB
                endif
		        System.Int32 local90 = local33 - 1

		        INSN_1827467CB:
		        throw new System.MissingMethodException()

		        INSN_1827467E5:

		        .interactable = local32

		        UnityEngine.GameObject gameObject = .gameObject

		        StunShared.UI.UIHelper.SetActive(gameObject, local50) //(GameObject gameObject, Boolean isActive)
		        ulong local97 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Equality(local32, local97) //(Object x, Object y)

		        if (boolean6 != False)
                    goto INSN_182746D2D
                endif
		          = boolean6.

		        ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()

		        if (constant156 != 0)
                    goto INSN_182746981
                endif
		        System.Int64 local102 = 1

		        System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()
		        T current3 = enumerator4.current
		          = enumerator4.

		        System.Boolean boolean7 = .MoveNext()

		        if (boolean7 == False)
                    goto INSN_18274693A
                endif

		        if ( != 0)
                    goto INSN_182746910
                endif
		        ulong local108 = 0

		        INSN_18274693A:
		        ulong local110 = 0

		        .Dispose()

		        if (local13 != 0)
                    goto INSN_182746DDA
                endif

		        INSN_182746981:
		        System.Boolean local111 = constant170 == 3

		        if (local108 != local111)
                    goto INSN_1827469B1
                endif

		        if (constant170 != 0xFFFFFFFA)
                    goto INSN_1827469A6
                endif

		        if (constant170 != 4)
                    goto INSN_1827469B1
                endif

		        INSN_1827469A6:
		        System.Boolean local112 = constant170 == 2

		        INSN_1827469B1:
		        System.Int64 local113 = 1

		        local65.interactable = local113

		        if (constant170 == 0)
                    goto INSN_182746A01
                endif

		        if (constant170 == 5)
                    goto INSN_1827469EF
                endif

		        INSN_1827469EF:

		        INSN_182746A01:

		        local65.Set()
		          = local113.

		        System.Boolean isActiveAndEnabled = local65.isActiveAndEnabled

		        if (isActiveAndEnabled != False)
                    goto INSN_182746A69
                endif

		        if (constant170 == 0)
                    goto INSN_182746A69
                endif

		        if (constant170 == 5)
                    goto INSN_182746A69
                endif
		        System.Boolean local119 = constant170 != 4

		        INSN_182746A69:

		        StunShared.UI.UIHelper.SetActive(local108, local110) //(GameObject gameObject, Boolean isActive)
		        System.Int64 local121 = 32

		        while (local110 < )
		            ulong local122 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local110.

		            UnityEngine.GameObject gameObject2 = .gameObject
		            System.Boolean local125 = local99.Length > local110

		            StunShared.UI.UIHelper.SetActive(gameObject2, local125) //(GameObject gameObject, Boolean isActive)

		            if (local99.Length > local110)

		                if (local99.Length <= local110)
		                    ulong local127 = 0

		                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                endif
                        
		                  = .

		                gameObject2.set_sprite()

		                gameObject2.Set()

		                System.String string4 = .ToString()

		                System.String string5 = .ToString()

		                System.String string6 = System.String.Concat(string4, "/", string5) //(String str0, String str1, String str2)

		                gameObject2.ForceSet(string6) //(String text)

		                if (current3 == 0)
                            goto INSN_182746C9F
                        endif

		                if (current3 <= 0)
                            goto INSN_182746C4D
                        endif

		                if ( != 0)
                            goto INSN_182746C4D
                        endif

		                UnityEngine.Color yellow3 = UnityEngine.Color.yellow

		                string4.SetColor()

		                UnityEngine.Color yellow4 = UnityEngine.Color.yellow

		                INSN_182746C4D:

		                UnityEngine.Color green3 = UnityEngine.Color.green

		                string4.SetColor()

		                UnityEngine.Color green4 = UnityEngine.Color.green

		                INSN_182746C9F:

		                UnityEngine.Color red3 = UnityEngine.Color.red

		                string4.SetColor()

		                UnityEngine.Color red4 = UnityEngine.Color.red

		                string4.SetColor()
		            endif
                    
		            local110 += 1
		            local121 += 8
		            local110 += 40
		        endwhile
                
		        return

		        INSN_182746D40:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182746D5A:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182746DCF:

		        INSN_182746DDA:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void SetSelectedResearch(ResearchEntry entry, Unity.Entities.Entity localUser, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.EntityManager entityManager)
		ulong local6 = 0

		if ("/" != 0)

		    if ("/" != 5)
		        System.Boolean local9 = "/" != 4
		    else
		        ulong local10 = 0
		    endif
            
		    UnityEngine.GameObject parent_Cost = this.Parent_Cost

		    StunShared.UI.UIHelper.SetActive(parent_Cost, local6) //(GameObject gameObject, Boolean isActive)
		    System.Collections.Generic.List`1<ProjectM.UI.WorkstationRequirementEntry> list_ResearchCost = this.List_ResearchCost
		    System.Int64 local14 = 32

		    if (local10 < )
		        ulong local15 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = list_ResearchCost._items
		         local17 = _items[local14]

		        UnityEngine.GameObject gameObject = local17.gameObject
		        System.Boolean local20 =  > local10

		        StunShared.UI.UIHelper.SetActive(gameObject, local20) //(GameObject gameObject, Boolean isActive)

		        if ( > local10)

		            if ( <= local10)
		                ulong local22 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            endif
                    
		              = .

		            gameObject.sprite = local6
		              = .

		            gameObject.Set()
		              = .

		            System.String string = .ToString()

		            System.String string2 = .ToString()

		            System.String string3 = System.String.Concat(string, "/", string2) //(String str0, String str1, String str2)

		            string.ForceSet(string3) //(String text)

		            if (local6 == 0)
                        goto INSN_1827457C1
                    endif

		            if (local6 <= 0)
                        goto INSN_182745780
                    endif

		            if ( != 0)
                        goto INSN_182745780
                    endif
		              = .

		            UnityEngine.Color yellow = UnityEngine.Color.yellow

		            string.SetColor()
		              = .

		            UnityEngine.Color yellow2 = UnityEngine.Color.yellow

		            INSN_182745780:
		              = .

		            UnityEngine.Color green = UnityEngine.Color.green

		            string.SetColor()
		              = .

		            UnityEngine.Color green2 = UnityEngine.Color.green

		            INSN_1827457C1:
		              = .

		            UnityEngine.Color red = UnityEngine.Color.red

		            string.SetColor()
		              = .

		            UnityEngine.Color red2 = UnityEngine.Color.red

		            local17.SetColor()
		        endif
                
		        local10 += 1
		        local14 += 8
		        local10 += 40
		          = gameObject.

		        if (gameObject == 0)
		        endwhile
                
		        goto INSN_182745842
                
		    else
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Boolean FetchRewardData(ProjectM.PrefabGUID entryId, Unity.Entities.Entity localUser, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.EntityManager entityManager, ResearchEntry/Data& data)
		System.Int32 local7 = entryId.GuidHash
		ulong local8 = 0
		System.Int32 120 = 120

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry

		System.Boolean boolean = gameDataSystem.TryGet<ProjectM.ManagedBlueprintData>()

		if (boolean != False)

		    System.Boolean boolean2 = gameDataSystem.TryGetValue()

		    if (boolean2 != False)
		          = local7.
		        gameDataSystem. = local7
		          = local7.
		        local7 += 32

		        System.Boolean boolean3 = gameDataSystem.TryGetValue()
		        gameDataSystem. = constant21
		          = boolean3.
		        gameDataSystem.m_StatePtr = 
		    else

		        ProjectM.ManagedDataRegistry managedDataRegistry2 = gameDataSystem.ManagedDataRegistry

		        System.Boolean boolean4 = gameDataSystem.TryGet<ProjectM.ManagedAbilityGroupData>()

		        if (boolean4 == False)

		            Unity.Entities.Entity item = gameDataSystem.Item

		            Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = gameDataSystem.GetBuffer<ProjectM.RecipeOutputBuffer>()

		            System.Int32 length = gameDataSystem.Length

		            if (length <= 0)
                        goto INSN_182745112
                    endif

		            ProjectM.ManagedDataRegistry managedDataRegistry3 = gameDataSystem.ManagedDataRegistry
		            ulong local25 = 0

		            ProjectM.RecipeOutputBuffer item2 = gameDataSystem.Item
		            ProjectM.PrefabGUID local27 = item2.Guid

		            System.Boolean boolean5 = gameDataSystem.TryGet<ProjectM.ManagedItemData>()

		            if (boolean5 == False)
                        goto INSN_182745112
                    endif
		            ulong local29 = 0

		            ProjectM.RecipeOutputBuffer item3 = gameDataSystem.Item
		            ProjectM.PrefabGUID local31 = item3.Guid

		            System.Boolean boolean6 = gameDataSystem.TryGetValue()

		            if (boolean6 == False)
                        goto INSN_182745112
                    endif
		              = local31.
		            gameDataSystem. = local31
		              = local31.

		            System.Boolean boolean7 = gameDataSystem.TryGetValue()
		            gameDataSystem. = constant38
		              = boolean7.
		            gameDataSystem.m_StatePtr = 
		        else
		              = local7.
		            gameDataSystem. = local7
		              = boolean4.
		        endif
                
		        gameDataSystem. = local8
		        . = 1
		        gameDataSystem. = local8
		        . = 4294967295
		        . = 6
		        System.Int64 local37 = 1
		        return local37
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void ForceRefreshLayout()
		UnityEngine.UI.VerticalLayoutGroup verticalLayoutGroup = this.VerticalLayoutGroup

		UnityEngine.RectTransform component = verticalLayoutGroup.GetComponent<UnityEngine.RectTransform>()

		UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(component) //(RectTransform layoutRoot)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>>()

		dictionary..ctor()
		this._CachedResearchCosts = dictionary

		base..ctor()
		return


