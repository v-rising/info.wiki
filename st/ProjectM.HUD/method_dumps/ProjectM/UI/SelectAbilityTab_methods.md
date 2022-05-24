Type: SelectAbilityTab


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab
	System.Void InitializeUI()
		UnityEngine.UI.GridLayoutGroup upperBasicVBloodAbilityParent = this.UpperBasicVBloodAbilityParent
		ProjectM.UI.VBloodAbilityEntry basicVBloodAbilityEntryPrefab = this.BasicVBloodAbilityEntryPrefab

		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> gridSelectionGroup = this.SetupAbilityEntries(basicVBloodAbilityEntryPrefab, upperBasicVBloodAbilityParent) //(VBloodAbilityEntry prefab, GridLayoutGroup parent)
		this.UpperBasicVBloodAbilityEntryGroup = gridSelectionGroup
		UnityEngine.UI.GridLayoutGroup lowerBasicVBloodAbilityParent = this.LowerBasicVBloodAbilityParent
		ProjectM.UI.VBloodAbilityEntry basicVBloodAbilityEntryPrefab2 = this.BasicVBloodAbilityEntryPrefab

		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> gridSelectionGroup2 = this.SetupAbilityEntries(basicVBloodAbilityEntryPrefab2, lowerBasicVBloodAbilityParent) //(VBloodAbilityEntry prefab, GridLayoutGroup parent)
		this.LowerBasicVBloodAbilityEntryGroup = gridSelectionGroup2
		UnityEngine.UI.GridLayoutGroup travelVBloodAbilityParent = this.TravelVBloodAbilityParent
		ProjectM.UI.VBloodAbilityEntry travelVBloodAbilityEntryPrefab = this.TravelVBloodAbilityEntryPrefab

		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> gridSelectionGroup3 = this.SetupAbilityEntries(travelVBloodAbilityEntryPrefab, travelVBloodAbilityParent) //(VBloodAbilityEntry prefab, GridLayoutGroup parent)
		this.TravelVBloodAbilityEntryGroup = gridSelectionGroup3
		UnityEngine.UI.GridLayoutGroup ultimateVBloodAbilityParent = this.UltimateVBloodAbilityParent
		ProjectM.UI.VBloodAbilityEntry ultimateVBloodAbilityEntryPrefab = this.UltimateVBloodAbilityEntryPrefab

		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> gridSelectionGroup4 = this.SetupAbilityEntries(ultimateVBloodAbilityEntryPrefab, ultimateVBloodAbilityParent) //(VBloodAbilityEntry prefab, GridLayoutGroup parent)
		this.UltimateVBloodAbilityEntryGroup = gridSelectionGroup4
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry> selectedVBloodAbilityEntries = this.SelectedVBloodAbilityEntries
		ulong local18 = 0
		System.Int32 32 = 32

		while (local18 < )
		    ProjectM.UI.SelectAbilityTab/<>c__DisplayClass33_0 enumeratorInstance = new ProjectM.UI.SelectAbilityTab/<>c__DisplayClass33_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry> selectedVBloodAbilityEntries2 = this.SelectedVBloodAbilityEntries
		    ulong local22 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = selectedVBloodAbilityEntries2._items
		     local24 = _items[]
		    enumeratorInstance.entry = local24
		    ProjectM.UI.VBloodAbilityEntry entry = enumeratorInstance.entry
		    enumeratorInstance.index = local18
		    entry.SelectOnMouseDown = True
		    ProjectM.UI.VBloodAbilityEntry entry2 = enumeratorInstance.entry
		    System.Action action = new System.Action()

		    action..ctor(enumeratorInstance, {'<InitializeUI>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry2.OnLeftClicked = action

		    if (local18 < 2)
		        ProjectM.UI.VBloodAbilityEntry entry3 = enumeratorInstance.entry
		        System.Action`1<UnityEngine.EventSystems.PointerEventData> action2 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		        action2..ctor(enumeratorInstance, {'<InitializeUI>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        entry3.OnBeginDragAction = action2
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry> selectedVBloodAbilityEntries3 = this.SelectedVBloodAbilityEntries
		    local18 += 1
		     += 8
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab
	ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> SetupAbilityEntries(ProjectM.UI.VBloodAbilityEntry prefab, UnityEngine.UI.GridLayoutGroup parent)
		ProjectM.UI.SelectAbilityTab/<>c__DisplayClass34_0 local3 = new ProjectM.UI.SelectAbilityTab/<>c__DisplayClass34_0()
		ulong local4 = 0

		local3..ctor()
		local3.<>4__this = this
		ulong local5 = 0

		ProjectM.InputSystem local6 = ProjectM.InputHelper.GetInputSystem()
		local3.inputSystem = local6
		System.Action`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> local7 = new System.Action`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data>()

		local7..ctor(local3, {'<SetupAbilityEntries>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> local8 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data>()
		ulong local9 = 0

		local8..ctor(prefab, parent, local7, local11, local9, local9) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		local3.selectionGroup = local8
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.VBloodAbilityEntry,ProjectM.UI.VBloodAbilityEntry/Data> local12 = local3.selectionGroup
		System.Action`1<System.Int32> local13 = new System.Action`1<System.Int32>()

		local13..ctor(local3, {'<SetupAbilityEntries>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab
	System.Void .ctor()
		this.SelectedActiveAbilityIndex = 4294967295

		base..ctor()
		return


