Type: RefinementstationRecipeEntry


	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.RefinementstationRecipeItem recipeItemPrefab = this.RecipeItemPrefab
		UnityEngine.UI.GridLayoutGroup inputParent = this.InputParent
		System.Action`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> action = new System.Action`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(recipeItemPrefab, inputParent, action, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.InputSelectionGroup = gridSelectionGroup
		ProjectM.UI.RefinementstationRecipeItem recipeItemPrefab2 = this.RecipeItemPrefab
		UnityEngine.UI.GridLayoutGroup outputParent = this.OutputParent
		System.Action`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> action2 = new System.Action`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__18_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data>()

		gridSelectionGroup2..ctor(recipeItemPrefab2, outputParent, action2, local5, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.OutputSelectionGroup = gridSelectionGroup2



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	System.Boolean TryGetHoveredItem(ProjectM.PrefabGUID& hoveredItemGuid)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> inputSelectionGroup = this.InputSelectionGroup
		ulong local3 = 0

		System.Boolean boolean = inputSelectionGroup.TryGetHoveredEntry(local3) //(T& entry)

		if (boolean == False)
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> outputSelectionGroup = this.OutputSelectionGroup

		    System.Boolean boolean2 = outputSelectionGroup.TryGetHoveredEntry(local3) //(T& entry)

		    if (boolean2 == False)
		        ulong local7 = 0

		        [instruction error - managed method being called is null]
		        hoveredItemGuid.GuidHash = boolean2
		        ulong local8 = 0
		        return local8
		    endif
            
		else
		endif
        
		  = local3.
		hoveredItemGuid.GuidHash = local3
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	static System.Void RefreshData(RefinementstationRecipeEntry entry, RefinementstationRecipeEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> parent)
		System.Int32 local4 = controllerType.value__
		ulong local5 = 0

		if (local4 != 0)



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> inputSelectionGroup = this.InputSelectionGroup
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		inputSelectionGroup.HandleInput()
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data> outputSelectionGroup = this.OutputSelectionGroup
		ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		ProjectM.InputFlag inputsPressedInThisContext2 = inputState.InputsPressedInThisContext
		System.Single single3 = inputState.MouseWorldPosition.z
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = inputState.MouseWorldPositionPlayerPlane
		System.Single single4 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		  = inputState.
		  = inputState.

		outputSelectionGroup.HandleInput()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	static System.Boolean IsHilighted(ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data> parent, RefinementstationRecipeEntry entry)
		System.Int32 local3 = controllerType.value__

		if (local3 != 0)



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	System.Void .ctor()
		this.Alpha_NotUnlocked = 50

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	static System.Void .cctor()
		System.Collections.Generic.List`1<ProjectM.UI.RefinementstationRecipeItem/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.RefinementstationRecipeItem/Data>()

		list..ctor()
		RefinementstationRecipeEntry._InputData = list
		System.Collections.Generic.List`1<ProjectM.UI.RefinementstationRecipeItem/Data> list2 = new System.Collections.Generic.List`1<ProjectM.UI.RefinementstationRecipeItem/Data>()

		list2..ctor()
		 += 8
		RefinementstationRecipeEntry._InputData = list2



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__18_0(ProjectM.UI.RefinementstationRecipeItem entry, ProjectM.UI.RefinementstationRecipeItem/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		ProjectM.UI.RefinementstationRecipeItem.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RefinementstationRecipeEntry
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__18_1(ProjectM.UI.RefinementstationRecipeItem entry, ProjectM.UI.RefinementstationRecipeItem/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		ProjectM.UI.RefinementstationRecipeItem.RefreshData()
		return
		throw new System.NullReferenceException()


