Type: MissionServantEntry


	Generated Pseudocode:

	Declaring Type: MissionServantEntry
	System.Void Awake()
		MissionPerkEntry prefab_MissionPerkEntry = this.Prefab_MissionPerkEntry
		UnityEngine.UI.GridLayoutGroup grid_MissionPerk = this.Grid_MissionPerk
		System.Action`2<MissionPerkEntry,MissionPerkEntry/Data> action = new System.Action`2<MissionPerkEntry,MissionPerkEntry/Data>()

		action..ctor(this, {'<Awake>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data>()
		ulong local6 = 0

		gridSelectionGroup..ctor(prefab_MissionPerkEntry, grid_MissionPerk, action, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.MissionPerkGroup = gridSelectionGroup



	Generated Pseudocode:

	Declaring Type: MissionServantEntry
	static System.Void RefreshData(MissionServantEntry entry, MissionServantEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.GameDataSystem gameDataSystem, ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> parent)
		UnityEngine.GameObject parent_Empty = entry.Parent_Empty
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent_Empty, local8) //(Object x, Object y)

		if (boolean != False)
		    System.Boolean local11 = constant16 == 0
		    UnityEngine.GameObject parent_Empty2 = entry.Parent_Empty

		    StunShared.UI.UIHelper.SetActive(parent_Empty2, local11) //(GameObject gameObject, Boolean isActive)
		endif
        
		UnityEngine.GameObject parent_Assigned = entry.Parent_Assigned
		ulong local16 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent_Assigned, local16) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18082AB7C
        endif
		UnityEngine.GameObject parent_Assigned2 = entry.Parent_Assigned

		StunShared.UI.UIHelper.SetActive()

		INSN_18082AB7C:
		LocalizedText name = entry.Name

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		name.SetKeyValue()
		ulong local29 = 0
		System.String name2 = data.Name
		entry.CurrentData = constant29
		entry.CurrentData.Name = name2
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> missionPerkGroup = entry.MissionPerkGroup

		if (missionPerkGroup == 0)
            goto INSN_18082AC66
        endif
		ulong local33 = 0

		missionPerkGroup.Refresh(local29, local33) //(List`1 entries, Boolean selectOnMouseDown)

		INSN_18082AC66:
		LocalizedText power = entry.Power

		System.String string = missionPerkGroup.ToString("N0") //(String format)

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		power.SetKeyValue()
		System.Int32 entryIndex = entry.EntryIndex
		UnityEngine.UI.Image background = entry.Background

		if ( == 0)
            goto INSN_18082AD12
        endif

		INSN_18082AD12:
		UnityEngine.Sprite background_Normal = entry.Background_Normal

		background.sprite = background_Normal
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MissionServantEntry
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MissionServantEntry
	System.Void <Awake>b__17_0(MissionPerkEntry entry, MissionPerkEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		entry.CurrentData = constant3
		UnityEngine.UI.Image icon = entry.Icon

		icon.set_sprite()
		UnityEngine.UI.Image icon2 = entry.Icon

		if ( != 0)
		else
		    UnityEngine.Material disabled = entry.Disabled
		endif
        

		icon2.material = disabled
		UnityEngine.UI.Image highlight = entry.Highlight

		if (constant14 == 0)
            goto INSN_18082AE57
        endif

		UnityEngine.Color yellow = UnityEngine.Color.yellow

		INSN_18082AE57:

		if ( == 0)
            goto INSN_18082AE70
        endif

		UnityEngine.Color green = UnityEngine.Color.green

		INSN_18082AE70:

		UnityEngine.Color black = UnityEngine.Color.black

		highlight.set_color()
		return
		throw new System.NullReferenceException()


