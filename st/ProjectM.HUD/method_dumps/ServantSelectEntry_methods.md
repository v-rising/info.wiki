Type: ServantSelectEntry


	Generated Pseudocode:

	Declaring Type: ServantSelectEntry
	System.Void Awake()
		MissionPerkEntry prefab_MissionPerkEntry = this.Prefab_MissionPerkEntry
		UnityEngine.UI.GridLayoutGroup grid_MissionPerk = this.Grid_MissionPerk
		System.Action`2<MissionPerkEntry,MissionPerkEntry/Data> action = new System.Action`2<MissionPerkEntry,MissionPerkEntry/Data>()

		action..ctor(this, {'<Awake>b__23_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data>()
		ulong local6 = 0

		gridSelectionGroup..ctor(prefab_MissionPerkEntry, grid_MissionPerk, action, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.MissionPerkGroup = gridSelectionGroup



	Generated Pseudocode:

	Declaring Type: ServantSelectEntry
	static System.Void RefreshData(ServantSelectEntry entry, ServantSelectEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.GameDataSystem gameDataSystem, ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> parent)
		ulong local7 = 0
		ProjectM.ManagedMissionInjureDataAsset injury = data.Injury
		entry.CurrentData = constant13
		System.Single recuperateTimeLeft = data.RecuperateTimeLeft
		entry.CurrentData = injury
		entry.CurrentData = recuperateTimeLeft
		LocalizedText name = entry.Name

		name.ForceSet(local7) //(String text)
		LocalizedText power = entry.Power

		System.String string = name.ToString("N0") //(String format)

		power.ForceSet(string) //(String text)
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> missionPerkGroup = entry.MissionPerkGroup

		if (missionPerkGroup != 0)

		    missionPerkGroup.Refresh()
		endif
        

		if (string == 0)
            goto INSN_180C3A737
        endif
		UnityEngine.UI.Image background = entry.Background
		UnityEngine.Sprite background_Disabled = entry.Background_Disabled

		background.sprite = background_Disabled
		System.Int64 local30 = 1
		LocalizedText issueText = entry.IssueText

		StunShared.UI.UIHelper.SetActive<LocalizedText>(issueText, local30) //(T behaviour, Boolean isActive)
		LocalizedText issueText2 = entry.IssueText
		entry.IsDisabled = True

		if (string == 4)
            goto INSN_180C3A6EE
        endif

		issueText2.SetColor()

		if (string == 2)
            goto INSN_180C3A6D5
        endif

		if (string == 3)
            goto INSN_180C3A6BC
        endif

		if (string == 5)
            goto INSN_180C3A6A3
        endif

		if (string != 1)
            goto INSN_180C3A788
        endif
		ProjectM.UI.LocalizationTimeKeys timeKeys = entry.TimeKeys
		ulong local42 = 0

		StunLocalization.LocalizedString localizedString = issueText2.BuildTimeString()
		LocalizedText issueText3 = entry.IssueText

		issueText3.SetColor()
		System.Int64 local47 = 6
		LocalizedText issueText4 = entry.IssueText
		System.String[] local49 = new System.String[6]

		System.String string2 = .ToString()
		local49[0] = string2
		local49[1] = "
        "
		ProjectM.ManagedMissionInjureDataAsset injury2 = data.Injury

		System.String string3 = StunLocalization.Localization.Get()
		local49[2] = string3
		local49[3] = " 
         ("
		local49[4] = string3
		local49[5] = ")"

		System.String string4 = System.String.Concat(local49) //(String[] values)

		issueText4.ForceSet(string4) //(String text)

		INSN_180C3A6A3:
		  = string3.
		  = string3.

		INSN_180C3A6BC:
		  = string3.
		  = string3.

		INSN_180C3A6D5:
		  = string3.
		  = string3.

		INSN_180C3A6EE:
		  = string3.

		issueText4.SetColor()
		  = string3.
		  = string3.

		issueText4.Set()

		INSN_180C3A737:
		ulong local63 = 0
		  = string3.

		StunShared.UI.UIHelper.SetActive<LocalizedText>(issueText4, local63) //(T behaviour, Boolean isActive)
		string3. = 0
		  = string3.
		  = string3.

		if ( == string4)
            goto INSN_180C3A7A3
        endif

		if ( == 0)
            goto INSN_180C3A777
        endif
		  = string3.

		INSN_180C3A777:
		  = string3.

		issueText4.sprite = local63

		INSN_180C3A788:
		return

		INSN_180C3A7A3:
		  = string3.
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ServantSelectEntry
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ServantSelectEntry
	System.Void <Awake>b__23_0(MissionPerkEntry entry, MissionPerkEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		MissionPerkEntry.RefreshData()
		return
		throw new System.NullReferenceException()


