Type: BloodAltarSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		BloodAltarHuntEntry huntPrefab = this.HuntPrefab
		UnityEngine.UI.GridLayoutGroup huntParent = this.HuntParent
		System.Action`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> action = new System.Action`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__36_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(huntPrefab, huntParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.HuntGridSelectionGroup = gridSelectionGroup
		ResearchEntry unlockPrefab = this.UnlockPrefab
		UnityEngine.UI.GridLayoutGroup unlockPowersParent = this.UnlockPowersParent
		System.Action`2<ResearchEntry,ResearchEntry/Data> action2 = new System.Action`2<ResearchEntry,ResearchEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__36_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data>()

		gridSelectionGroup2..ctor(unlockPrefab, unlockPowersParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.UnlockPowersSelectionGroup = gridSelectionGroup2
		ResearchEntry unlockPrefab2 = this.UnlockPrefab
		UnityEngine.UI.GridLayoutGroup unlockRecipesParent = this.UnlockRecipesParent
		System.Action`2<ResearchEntry,ResearchEntry/Data> action3 = new System.Action`2<ResearchEntry,ResearchEntry/Data>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__36_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data>()

		gridSelectionGroup3..ctor(unlockPrefab2, unlockRecipesParent, action3, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.UnlockRecipesSelectionGroup = gridSelectionGroup3
		ResearchEntry unlockPrefab3 = this.UnlockPrefab
		UnityEngine.UI.GridLayoutGroup unlockBlueprintsParent = this.UnlockBlueprintsParent
		System.Action`2<ResearchEntry,ResearchEntry/Data> action4 = new System.Action`2<ResearchEntry,ResearchEntry/Data>()

		action4..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__36_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data>()

		gridSelectionGroup4..ctor(unlockPrefab3, unlockBlueprintsParent, action4, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.UnlockBlueprintsSelectionGroup = gridSelectionGroup4
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__36_4 = ProjectM.UI.BloodAltarSubMenu/<>c.<>9__36_4

		if (<>9__36_4 == 0)
		    ProjectM.UI.BloodAltarSubMenu/<>c <>c = ProjectM.UI.BloodAltarSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action5 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action5..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__36_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.BloodAltarSubMenu/<>c.<>9 = action5
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Boolean IsHovered()
		ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> local1 = this.HuntGridSelectionGroup

		if (local1 != 0)

		    if ( < 0)
		    endif
            
		    ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> local2 = this.UnlockPowersSelectionGroup

		    if (local2 != 0)

		        if ( < 0)
		        endif
                
		        ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> local3 = this.UnlockBlueprintsSelectionGroup

		        if (local3 == 0)
                    goto INSN_181CB5838
                endif
		    endif
            
		    return True

		    INSN_181CB5838:
		    ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> local4 = this.UnlockRecipesSelectionGroup

		    if (local4 != 0)
                goto INSN_181CB584A
            endif
		    return local4

		    INSN_181CB584A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void SelectedHunt(BloodAltarHuntEntry entry)
		this._SelectedHunt = entry



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Boolean IsSelected(ProjectM.PrefabGUID bloodHuntTarget)
		System.Int32 local2 = bloodHuntTarget.GuidHash
		BloodAltarHuntEntry _SelectedHunt = this._SelectedHunt
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_SelectedHunt, local5) //(Object x, Object y)

		if (boolean == False)
		    BloodAltarHuntEntry _SelectedHunt2 = this._SelectedHunt
		    ProjectM.PrefabGUID entryId = _SelectedHunt2.EntryId

		    [instruction error - managed method being called is null]
		    return _SelectedHunt2
		endif
        
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Boolean HasSelectedHunt(BloodAltarHuntEntry& entry)
		BloodAltarHuntEntry _SelectedHunt = this._SelectedHunt
		entry. = _SelectedHunt
		BloodAltarHuntEntry _SelectedHunt2 = this._SelectedHunt
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedHunt2, local5) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	StunLocalization.LocalizationKey GetButtonText(HuntStatus huntStatus)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo != 0)

		            if (il2cppMethodInfo != 0)

		                if (il2cppMethodInfo == 1)
		                      = huntStatus.
		                    this. = 
		                    return this
		                endif
                        
		                  = huntStatus.
		                this. = 
		                return this
		            endif
                    
		              = huntStatus.
		            this. = 
		            return this
		        endif
                
		          = huntStatus.
		        this. = 
		        return this
		    endif
            
		      = huntStatus.
		    this. = 
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void TrySetGameDataReference(ProjectM.GameDataSystem gameDataSystem)
		this._GameDataSystem = gameDataSystem
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__36_0(BloodAltarHuntEntry entry, BloodAltarHuntEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		StunLocalization.LocalizationKey name = data.Name
		System.Int32 level = data.Level

		BloodAltarHuntEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__36_1(ResearchEntry entry, ResearchEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		  = data.
		StunLocalization.LocalizedKeyValue[] values = data.Desc.Values
		System.Int32 int32 = data.Desc._LocalizationGUID._c
		UnityEngine.Sprite itemSprite = data.ItemSprite
		System.Collections.Generic.List`1<CostData> requirements = data.Requirements
		System.Boolean neverShowQuestionmarkResearch = data.NeverShowQuestionmarkResearch

		ResearchEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__36_2(ResearchEntry entry, ResearchEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		  = data.
		StunLocalization.LocalizedKeyValue[] values = data.Desc.Values
		System.Int32 int32 = data.Desc._LocalizationGUID._c
		UnityEngine.Sprite itemSprite = data.ItemSprite
		System.Collections.Generic.List`1<CostData> requirements = data.Requirements
		System.Boolean neverShowQuestionmarkResearch = data.NeverShowQuestionmarkResearch

		ResearchEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__36_3(ResearchEntry entry, ResearchEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		  = data.
		StunLocalization.LocalizedKeyValue[] values = data.Desc.Values
		System.Int32 int32 = data.Desc._LocalizationGUID._c
		UnityEngine.Sprite itemSprite = data.ItemSprite
		System.Collections.Generic.List`1<CostData> requirements = data.Requirements
		System.Boolean neverShowQuestionmarkResearch = data.NeverShowQuestionmarkResearch

		ResearchEntry.RefreshData()
		return
		throw new System.NullReferenceException()


