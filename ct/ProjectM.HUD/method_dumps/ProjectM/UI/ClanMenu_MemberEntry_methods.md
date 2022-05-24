Type: ClanMenu_MemberEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenu_MemberEntry
	static System.Void RefreshData(ProjectM.UI.ClanMenu_MemberEntry entry, ProjectM.UI.ClanMenu_MemberEntry/Data data, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanMenu_MemberEntry,ProjectM.UI.ClanMenu_MemberEntry/Data> parent, System.Boolean showPanel)
		UnityEngine.CanvasGroup canvasGroup = entry.CanvasGroup

		if ("In Wilderness" != 0)
		else
		    System.Single alpha_Offline = entry.Alpha_Offline
		endif
        

		canvasGroup.alpha = alpha_Offline
		System.Boolean isLocalPlayer = data.IsLocalPlayer
		LocalizedText localizedText = entry.You

		StunShared.UI.UIHelper.SetActive<LocalizedText>(localizedText, isLocalPlayer) //(T behaviour, Boolean isActive)
		LocalizedText name = entry.Name
		System.Boolean isLocalPlayer2 = data.IsLocalPlayer

		name.ForceSet()
		LocalizedText name2 = entry.Name

		if (data.IsLocalPlayer == False)
            goto INSN_1829A210E
        endif

		INSN_1829A210E:
		UnityEngine.Color nameColor_NotYou = entry.NameColor_NotYou

		name2.SetColor(nameColor_NotYou) //(Color color)
		LocalizedText location = entry.Location

		if ("In Wilderness" != 0)
            goto INSN_1829A2175
        endif
		StunLocalization.LocalizationKey lKey_Offline = entry.LKey_Offline

		location.Set(lKey_Offline) //(LocalizationKey localizationKey)

		INSN_1829A2175:

		location.ForceSet("In Wilderness") //(String text)
		System.Boolean isLocalPlayer3 = data.IsLocalPlayer

		if (isLocalPlayer3 == False)
            goto INSN_1829A21D5
        endif

		if (isLocalPlayer3 == False)
            goto INSN_1829A21C0
        endif

		if (isLocalPlayer3 != True)
            goto INSN_1829A21F0
        endif
		UnityEngine.UI.Image roleIcon = entry.RoleIcon

		INSN_1829A21C0:
		UnityEngine.UI.Image roleIcon2 = entry.RoleIcon

		INSN_1829A21D5:
		UnityEngine.UI.Image roleIcon3 = entry.RoleIcon
		UnityEngine.Sprite roleIcon_Member = entry.RoleIcon_Member

		roleIcon3.sprite = roleIcon_Member

		INSN_1829A21F0:
		StunShared.UI.Motion2DInOut motion = entry.Motion
		entry.UserEntity = local38

		StunShared.UI.Evaluateable/State state = motion.Evaluate(showPanel) //(Boolean show)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenu_MemberEntry
	System.Void .ctor()

		base..ctor()
		return


