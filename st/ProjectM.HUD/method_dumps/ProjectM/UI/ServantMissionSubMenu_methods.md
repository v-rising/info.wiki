Type: ServantMissionSubMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	Unity.Entities.Entity get_CurrentMapZoneDataEntity()
		Unity.Entities.Entity CurrentMapZoneDataEntity = this.<CurrentMapZoneDataEntity>k__BackingField
		return CurrentMapZoneDataEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void set_CurrentMapZoneDataEntity(Unity.Entities.Entity value)
		this.<CurrentMapZoneDataEntity>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		UnityEngine.GameObject parent_SelectServant = this.Parent_SelectServant

		UnityEngine.GameObject gameObject = parent_SelectServant.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		MissionPerkEntry prefab_MissionPerkEntry = this.Prefab_MissionPerkEntry
		UnityEngine.UI.GridLayoutGroup grid_MissionPerk = this.Grid_MissionPerk
		System.Action`2<MissionPerkEntry,MissionPerkEntry/Data> action = new System.Action`2<MissionPerkEntry,MissionPerkEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__55_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data>()
		ulong local10 = 0

		gridSelectionGroup..ctor(prefab_MissionPerkEntry, grid_MissionPerk, action, local10, local10, local10) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.MissionPerkGroup = gridSelectionGroup
		MissionServantEntry prefab_MissionServantEntry = this.Prefab_MissionServantEntry
		UnityEngine.UI.GridLayoutGroup grid_MissionServantEntry = this.Grid_MissionServantEntry
		System.Action`2<MissionServantEntry,MissionServantEntry/Data> action2 = new System.Action`2<MissionServantEntry,MissionServantEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__55_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Action`1<MissionServantEntry> action3 = new System.Action`1<MissionServantEntry>()

		action3..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__55_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data>()

		gridSelectionGroup2..ctor(prefab_MissionServantEntry, grid_MissionServantEntry, action2, local18, action3, local10) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.MissionAssignedServantGroup = gridSelectionGroup2
		MissionLootResultEntry prefab_MissionLootResultEntry = this.Prefab_MissionLootResultEntry
		UnityEngine.UI.GridLayoutGroup grid_MissionLootResultEntry = this.Grid_MissionLootResultEntry
		System.Action`2<MissionLootResultEntry,MissionLootResultEntry/Data> action4 = new System.Action`2<MissionLootResultEntry,MissionLootResultEntry/Data>()

		action4..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__55_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<MissionLootResultEntry,MissionLootResultEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<MissionLootResultEntry,MissionLootResultEntry/Data>()

		gridSelectionGroup3..ctor(prefab_MissionLootResultEntry, grid_MissionLootResultEntry, action4, local10, local10, local10) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.MissionLootResultGroup = gridSelectionGroup3
		ServantSelectEntry prefab_AllServantEntry = this.Prefab_AllServantEntry
		UnityEngine.UI.GridLayoutGroup grid_SelectServant = this.Grid_SelectServant
		System.Action`2<ServantSelectEntry,ServantSelectEntry/Data> action5 = new System.Action`2<ServantSelectEntry,ServantSelectEntry/Data>()

		action5..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__55_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data>()

		gridSelectionGroup4..ctor(prefab_AllServantEntry, grid_SelectServant, action5, local29, local10, local10) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.ListOfAllServantsGroup = gridSelectionGroup4
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local10) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__55_5 = ProjectM.UI.ServantMissionSubMenu/<>c.<>9__55_5

		if (<>9__55_5 == 0)
		    ProjectM.UI.ServantMissionSubMenu/<>c <>c = ProjectM.UI.ServantMissionSubMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action6 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action6..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__55_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.ServantMissionSubMenu/<>c.<>9 = action6
		endif
        
		ProjectM.UI.SimpleStunButton cancelButton = this.CancelButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = cancelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__55_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> missionPerkGroup = this.MissionPerkGroup
		  = inputState.
		  = inputState.

		missionPerkGroup.HandleInput(inputState) //(InputState inputState)
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = this.MissionAssignedServantGroup
		  = inputState.
		  = inputState.

		missionAssignedServantGroup.HandleInput(inputState) //(InputState inputState)
		ProjectM.UI.GridSelectionGroup`2<MissionLootResultEntry,MissionLootResultEntry/Data> missionLootResultGroup = this.MissionLootResultGroup
		  = inputState.
		  = inputState.

		missionLootResultGroup.HandleInput(inputState) //(InputState inputState)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Boolean IsHovered()
		UnityEngine.GameObject parent_Main = this.Parent_Main

		System.Boolean activeSelf = parent_Main.activeSelf

		if (activeSelf != False)
		    UnityEngine.GameObject parent_Main2 = this.Parent_Main

		    UnityEngine.RectTransform component = parent_Main2.GetComponent<UnityEngine.RectTransform>()

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		    System.Single single = mousePosition.z

		    System.Boolean boolean = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint()

		    if (boolean != False)
                goto INSN_180C39710
            endif
		endif
        
		UnityEngine.GameObject parent_SelectServant = this.Parent_SelectServant

		System.Boolean activeSelf2 = parent_SelectServant.activeSelf

		if (activeSelf2 == False)
            goto INSN_180C39718
        endif
		UnityEngine.GameObject parent_SelectServant2 = this.Parent_SelectServant

		UnityEngine.RectTransform component2 = parent_SelectServant2.GetComponent<UnityEngine.RectTransform>()

		UnityEngine.Vector3 mousePosition2 = UnityEngine.Input.mousePosition

		System.Boolean boolean2 = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint()

		if (boolean2 == False)
            goto INSN_180C39718
        endif

		INSN_180C39710:
		return True

		INSN_180C39718:
		ulong local22 = 0
		return local22
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void Close()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		this.<CurrentMapZoneDataEntity>k__BackingField = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void Update()
		StunShared.UI.Motion2DInOut motion2DInOut = this.Motion2DInOut
		System.Boolean showPanel = this.ShowPanel

		StunShared.UI.Evaluateable/State state = motion2DInOut.Evaluate(showPanel) //(Boolean show)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__55_0(MissionPerkEntry entry, MissionPerkEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		MissionPerkEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__55_1(MissionServantEntry entry, MissionServantEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = this.MissionAssignedServantGroup
		System.String name = data.Name

		MissionServantEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__55_2(MissionServantEntry entry)
		ProjectM.UI.ServantMissionSubMenu/<>c__DisplayClass55_0 enumeratorInstance = new ProjectM.UI.ServantMissionSubMenu/<>c__DisplayClass55_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.entry = entry
		MissionServantEntry entry = enumeratorInstance.entry
		UnityEngine.UI.Button removeButton = entry.RemoveButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = removeButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(enumeratorInstance, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__55_3(MissionLootResultEntry entry, MissionLootResultEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		  = data.

		MissionLootResultEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__55_4(ServantSelectEntry entry, ServantSelectEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> listOfAllServantsGroup = this.ListOfAllServantsGroup
		ProjectM.ManagedMissionInjureDataAsset injury = data.Injury
		System.Single recuperateTimeLeft = data.RecuperateTimeLeft

		ServantSelectEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__55_6()
		UnityEngine.GameObject parent_SelectServant = this.Parent_SelectServant

		UnityEngine.GameObject gameObject = parent_SelectServant.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> listOfAllServantsGroup = this.ListOfAllServantsGroup

		listOfAllServantsGroup.DeselectEntry()
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = this.MissionAssignedServantGroup

		missionAssignedServantGroup.DeselectEntry()
		return
		throw new System.NullReferenceException()


