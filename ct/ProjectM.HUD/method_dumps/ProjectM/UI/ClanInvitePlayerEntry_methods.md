Type: ClanInvitePlayerEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitePlayerEntry
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.SimpleStunButton cancelButton = this.CancelButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = cancelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__12_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		UnityEngine.UI.Button panelButton = this.PanelButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = panelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__12_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitePlayerEntry
	System.Void Update()
		StunShared.UI.Motion2DInOut motion = this.Motion

		UnityEngine.GameObject gameObject = motion.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf == False)
		    TMPro.TMP_InputField inputField = this.InputField
		    this.ShowInvitePanel = activeSelf

		    inputField.text = ""
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitePlayerEntry
	static System.Void RefreshData(ProjectM.UI.ClanInvitePlayerEntry entry, ProjectM.UI.ClanInvitePlayerEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanInvitePlayerEntry,ProjectM.UI.ClanInvitePlayerEntry/Data> parent, System.Boolean showPanel)
		ulong local5 = 0
		StunShared.UI.Motion2DInOut motion = entry.Motion
		  = data.
		System.Boolean local8 = 1 != 0

		StunShared.UI.Evaluateable/State state = motion.Evaluate(local8) //(Boolean show)
		ulong local11 = 0

		if (entry.ShowInvitePanel != local11)
		    System.Boolean local12 =  == local11
		endif
        
		UnityEngine.GameObject inviteParent = entry.InviteParent

		StunShared.UI.UIHelper.SetActive(inviteParent, local11) //(GameObject gameObject, Boolean isActive)
		LocalizedText text = entry.Text

		UnityEngine.GameObject gameObject = text.gameObject

		if (entry.ShowInvitePanel == False)
            goto INSN_18299DC7C
        endif
		  = data.

		INSN_18299DC7C:
		System.Boolean local18 = 1 != 0

		StunShared.UI.UIHelper.SetActive(gameObject, local18) //(GameObject gameObject, Boolean isActive)

		if ( != 0)
            goto INSN_18299DCE4
        endif

		if (entry.ShowInvitePanel != False)
            goto INSN_18299DCBF
        endif
		LocalizedText text2 = entry.Text

		text2.Set()

		INSN_18299DCBF:
		return

		INSN_18299DCE4:
		LocalizedText text3 = entry.Text

		text3.Set()
		StunLocalization.LocalizedKeyValue[] local27 = new StunLocalization.LocalizedKeyValue[2]

		System.String string = data.ToString()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local27[0] = constant30
		local27[0] = local33
		local27[0] = local34
		local27[0] = local35

		System.Single value = .Value

		System.String string2 = .ToString("N0") //(String format)

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		ulong local41 = 0
		local27[8] = constant37
		local27[8] = local42
		local27[8] = local43
		local27[8] = local44

		System.Boolean boolean = .Set(local41, local27) //(LocalizationKey key, LocalizedKeyValue[] values)
		LocalizedText text4 = entry.Text

		text4.Set(local41) //(LocalizedString localizedString)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitePlayerEntry
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitePlayerEntry
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__12_0()
		TMPro.TMP_InputField inputField = this.InputField
		this.ShowInvitePanel = False

		inputField.text = ""
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitePlayerEntry
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__12_1()
		this.ShowInvitePanel = True
		return


