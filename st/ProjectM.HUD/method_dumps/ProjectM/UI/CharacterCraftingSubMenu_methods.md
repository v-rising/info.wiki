Type: CharacterCraftingSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		System.Action`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> action = new System.Action`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>()

		gridSelectionGroup..ctor()
		this.RecipesGridSelectionGroup = gridSelectionGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()

		entryGroup..ctor()
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__7_1 = ProjectM.UI.CharacterCraftingSubMenu/<>c.<>9__7_1

		if (<>9__7_1 == 0)
		    ProjectM.UI.CharacterCraftingSubMenu/<>c <>c = ProjectM.UI.CharacterCraftingSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action2 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action2..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__7_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.CharacterCraftingSubMenu/<>c.<>9 = action2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__7_0(WorkstationRecipeGridSelectionEntry entry, WorkstationRecipeGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		System.Single rarityValue = data.RarityValue
		System.Single timeLeft = data.TimeLeft
		  = data.
		System.Boolean isActive = data.IsActive

		WorkstationRecipeGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()


