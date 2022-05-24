Type: BuildMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Boolean get_Hovered()
		System.Boolean Hovered = this.<Hovered>k__BackingField
		return Hovered



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void set_Hovered(System.Boolean value)
		this.<Hovered>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.BuildMenu_CategoryEntry buildingCategoryPrefab = this.BuildingCategoryPrefab
		UnityEngine.UI.GridLayoutGroup buildingCategoryParent = this.BuildingCategoryParent
		System.Action`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data> action = new System.Action`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__81_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(buildingCategoryPrefab, buildingCategoryParent, action, local7, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.BuildingCategorySelectionGroup = gridSelectionGroup
		ProjectM.UI.BuildMenu_TagEntry buildingTagPrefab = this.BuildingTagPrefab
		UnityEngine.UI.GridLayoutGroup buildingTagParent = this.BuildingTagParent
		System.Action`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> action2 = new System.Action`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data>()

		action2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__81_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data>()

		gridSelectionGroup2..ctor(buildingTagPrefab, buildingTagParent, action2, local13, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.BuildingTagSelectionGroup = gridSelectionGroup2
		ProjectM.UI.InputContextsCollection controllerInputContexts = this.ControllerInputContexts
		InputContextEntry inputContextEntryPrefab = controllerInputContexts.InputContextEntryPrefab
		UnityEngine.RectTransform contextsParent = controllerInputContexts.ContextsParent
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data>()
		System.Int32 -1 = 4294967295

		entryGroup..ctor(inputContextEntryPrefab, contextsParent, -1, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts.EntryGroup = entryGroup
		ProjectM.UI.InputContextsCollection controllerInputContexts2 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup2 = controllerInputContexts2.EntryGroup
		System.Action`2<InputContextEntry,InputContextEntry/Data> <>9__81_2 = ProjectM.UI.BuildMenu/<>c.<>9__81_2

		if (<>9__81_2 == 0)
		    ProjectM.UI.BuildMenu/<>c <>c = ProjectM.UI.BuildMenu/<>c.<>9
		    System.Action`2<InputContextEntry,InputContextEntry/Data> action3 = new System.Action`2<InputContextEntry,InputContextEntry/Data>()

		    action3..ctor(<>c, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__81_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.BuildMenu/<>c.<>9 = action3
		endif
        
		ProjectM.UI.InputContextsCollection controllerInputContexts3 = this.ControllerInputContexts
		ErrorContextEntry errorContextEntryPrefab = controllerInputContexts3.ErrorContextEntryPrefab
		UnityEngine.RectTransform errorContextsParent = controllerInputContexts3.ErrorContextsParent
		StunShared.UI.EntryGroup`2<ErrorContextEntry,ErrorContextEntry/Data> entryGroup3 = new StunShared.UI.EntryGroup`2<ErrorContextEntry,ErrorContextEntry/Data>()
		System.Int64 local28 = 0xFFFFFFFF

		entryGroup3..ctor(errorContextEntryPrefab, errorContextsParent, local28, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		controllerInputContexts3.EntryErrorGroup = entryGroup3
		ProjectM.UI.InputContextsCollection controllerInputContexts4 = this.ControllerInputContexts
		StunShared.UI.EntryGroup`2<ErrorContextEntry,ErrorContextEntry/Data> entryErrorGroup = controllerInputContexts4.EntryErrorGroup
		System.Action`2<ErrorContextEntry,ErrorContextEntry/Data> <>9__81_3 = ProjectM.UI.BuildMenu/<>c.<>9__81_3

		if (<>9__81_3 != 0)
            goto INSN_181CCB241
        endif
		ProjectM.UI.BuildMenu/<>c <>c2 = ProjectM.UI.BuildMenu/<>c.<>9
		System.Action`2<ErrorContextEntry,ErrorContextEntry/Data> action4 = new System.Action`2<ErrorContextEntry,ErrorContextEntry/Data>()

		action4..ctor(<>c2, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__81_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UI.BuildMenu/<>c.<>9 = action4

		INSN_181CCB241:
		ProjectM.UI.BuildMenu/<>c.<>9 = action4
		System.Action onDisabled = this.OnDisabled
		System.Action action5 = new System.Action()

		action5..ctor(this, {'OnHudDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Remove(onDisabled, action5) //(Delegate source, Delegate value)

		if (delegate == 0)
            goto INSN_181CCB2AE
        endif

		if (delegate == 0)
            goto INSN_181CCB340
        endif

		INSN_181CCB2AE:
		this.OnDisabled = delegate
		System.Action onDisabled2 = this.OnDisabled
		System.Action action6 = new System.Action()

		action6..ctor(this, {'OnHudDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate2 = System.Delegate.Combine(onDisabled2, action6) //(Delegate a, Delegate b)

		if (delegate2 == 0)
            goto INSN_181CCB309
        endif

		if (delegate2 == 0)
            goto INSN_181CCB337
        endif

		INSN_181CCB309:
		this.OnDisabled = delegate2
		throw new System.NullReferenceException()

		INSN_181CCB340:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void OnEnable()
		StunShared.UI.Motion2DBinding motion2DBinding = this.Motion2DBinding
		ulong local3 = 0

		motion2DBinding.Evaluate(local3, True) //(Single t, Boolean invokeEventCallbacks)
		this._AnimationTime = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void OnHudDisabled()
		this.<Hovered>k__BackingField = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void OnAddToEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		this._BuildMenuEntity = entity
		this._EntityManager = entityManager
		ulong local3 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.UI.BuildMenuState>(entity, local3) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void SetInventoryItemBuildMode(System.Boolean newValue)
		Unity.Entities.Entity _BuildMenuEntity = this._BuildMenuEntity

		System.Boolean boolean = .Exists(_BuildMenuEntity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity _BuildMenuEntity2 = this._BuildMenuEntity

		    ProjectM.UI.BuildMenuState componentData = .GetComponentData<ProjectM.UI.BuildMenuState>(_BuildMenuEntity2) //(Entity entity)

		    .SetComponentData<ProjectM.UI.BuildMenuState>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		this.<Hovered>k__BackingField = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this.<Hovered>k__BackingField = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void Update()
		ulong local2 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		System.Single local4 = deltaTime * this.AnimationSpeed
		this._AnimationTime = local4

		System.Single single = UnityEngine.Mathf.Clamp01(local4) //(Single value)
		StunShared.UI.Motion2DBinding motion2DBinding = this.Motion2DBinding
		this._AnimationTime = single

		motion2DBinding.Evaluate(single, True) //(Single t, Boolean invokeEventCallbacks)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void .ctor()
		System.Collections.Generic.List`1<StunLocalization.LocalizationKey> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationKey>()

		list..ctor()
		this.UsedErrorTexts = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__81_0(ProjectM.UI.BuildMenu_CategoryEntry entry, ProjectM.UI.BuildMenu_CategoryEntry/Data data)
		UnityEngine.Sprite icon = data.Icon

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__81_1(ProjectM.UI.BuildMenu_TagEntry entry, ProjectM.UI.BuildMenu_TagEntry/Data data)
		UnityEngine.Sprite icon = data.Icon

		[instruction error - managed method being called is null]
		return


