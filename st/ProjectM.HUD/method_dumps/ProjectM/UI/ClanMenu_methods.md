Type: ClanMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenu
	System.Boolean AnyInputFieldFocused()
		TMPro.TMP_InputField createOrEditClan_NameInputField = this.CreateOrEditClan_NameInputField

		if (createOrEditClan_NameInputField.m_AllowInput == False)
		    TMPro.TMP_InputField createOrEditClan_MottoInputField = this.CreateOrEditClan_MottoInputField

		    if (createOrEditClan_MottoInputField.m_AllowInput == False)
		        TMPro.TMP_InputField inClan_EditMottoInputField = this.InClan_EditMottoInputField
		        System.Boolean m_AllowInput = inClan_EditMottoInputField.m_AllowInput
		        return m_AllowInput
		    endif
            
		    return True
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.ClanMenu_MemberEntry inClan_MemberEntryPrefab = this.InClan_MemberEntryPrefab
		UnityEngine.UI.GridLayoutGroup inClan_MemberEntryParent = this.InClan_MemberEntryParent
		System.Action`2<ProjectM.UI.ClanMenu_MemberEntry,ProjectM.UI.ClanMenu_MemberEntry/Data> action = new System.Action`2<ProjectM.UI.ClanMenu_MemberEntry,ProjectM.UI.ClanMenu_MemberEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__37_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanMenu_MemberEntry,ProjectM.UI.ClanMenu_MemberEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanMenu_MemberEntry,ProjectM.UI.ClanMenu_MemberEntry/Data>()
		ulong local6 = 0

		gridSelectionGroup..ctor(inClan_MemberEntryPrefab, inClan_MemberEntryParent, action, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.InClan_MemberEntries = gridSelectionGroup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__37_0(ProjectM.UI.ClanMenu_MemberEntry entry, ProjectM.UI.ClanMenu_MemberEntry/Data data)
		System.Boolean isLocalPlayer = data.IsLocalPlayer

		ProjectM.UI.ClanMenu_MemberEntry.RefreshData()
		return


